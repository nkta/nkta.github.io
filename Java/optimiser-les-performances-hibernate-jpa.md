# Optimiser les performances d'Hibernate et JPA : du cache L1 au problème N+1

Hibernate accélère le développement Java, mais ses mécanismes par défaut — pensés avant tout pour garantir la cohérence transactionnelle — peuvent vite saturer la mémoire et multiplier les allers-retours réseau en production. Voici les leviers essentiels pour garder la main sur le SQL généré et auditer efficacement les ressources de votre application.

---

## 1. Alléger la mémoire et le réseau en lecture

Par défaut, chaque entité chargée par Hibernate est placée dans le **cache de premier niveau (L1)** accompagnée d'un **snapshot** (une copie de ses valeurs initiales). Au moment du `commit()`, le mécanisme de *dirty checking* parcourt tous les champs de chaque entité en mémoire pour détecter d'éventuelles modifications.

Sur des écrans de consultation, ce travail mobilise inutilement de la RAM et du CPU. Deux réflexes permettent de l'éviter :

* **Activer `@Transactional(readOnly = true)` :** indique à Hibernate que la session ne modifiera rien. Il désactive le *flush* automatique et évite de créer des snapshots en mémoire.
* **Utiliser des projections DTO (`record` Java) :** idéal lorsqu'une table comporte des dizaines de colonnes mais que l'écran n'en affiche que deux ou trois.

```java
public record ProduitResume(String nom, BigDecimal prix) {}

public interface ProduitRepository extends JpaRepository<Produit, Long> {
    @Query("SELECT new com.exemple.dto.ProduitResume(p.nom, p.prix) FROM Produit p WHERE p.prix > :min")
    List<ProduitResume> findChers(@Param("min") BigDecimal min);
}
```

Seules les colonnes demandées traversent le réseau, et aucun objet n'entre dans le cache L1. En contrepartie, un `record` étant immuable et détaché du contexte de persistance, toute mise à jour ultérieure nécessitera soit de recharger l'entité complète (`findById` + setter), soit d'exécuter une requête `UPDATE` JPQL directe.

---

## 2. Regrouper les écritures avec le JDBC Batching

Insérer ou modifier des milliers de lignes une par une génère autant d'allers-retours réseau vers la base de données. Le *JDBC batching* permet de regrouper ces instructions par paquets.

```properties
spring.jpa.properties.hibernate.jdbc.batch_size=50
spring.jpa.properties.hibernate.order_inserts=true
spring.jpa.properties.hibernate.order_updates=true
```

Trois règles conditionnent l'efficacité réelle de ce regroupement :

* **Le tri préalable (`order_inserts`) :** un lot JDBC ne peut contenir que des requêtes identiques sur une **même table**. Sans tri, alterner l'insertion d'une `Commande` et de ses `LigneCommande` casse le lot à chaque changement de table.
* **Le choix de l'identifiant (`SEQUENCE` obligatoire) :** `GenerationType.IDENTITY` force Hibernate à exécuter chaque `INSERT` immédiatement pour récupérer la clé primaire générée, ce qui désactive le batching (y compris sur Oracle 12c+). Il faut privilégier `GenerationType.SEQUENCE` avec une `allocationSize` alignée sur l'incrément de la séquence en base.
* **Le comportement du pilote JDBC :** PostgreSQL et MySQL demandent un paramètre d'URL (`reWriteBatchedInserts=true` ou `rewriteBatchedStatements=true`) pour fusionner les requêtes. Sur **Oracle**, le pilote `ojdbc` gère nativement le transport par tableaux (*array binding*) sans aucune option supplémentaire.

---

## 3. Auditer le SQL réel : Hibernate Metrics et P6Spy

Lorsqu'on optimise des écritures, l'option classique `spring.jpa.show-sql=true` est trompeuse : elle trace la préparation interne des requêtes côté Hibernate (un appel `addBatch()` par entité), **avant** leur regroupement par le pilote JDBC. Pour mesurer l'impact réel sur le réseau, il faut combiner deux outils complémentaires.

### Les statistiques de session Hibernate (`generate_statistics`)

En activant ponctuellement les métriques dans `application.properties`, Hibernate affiche un bilan chiffré à la fermeture de chaque session :

```properties
spring.jpa.properties.hibernate.generate_statistics=true
```

Pour un import de **50 commandes** contenant **2 lignes chacune** (soit 150 entités au total avec `batch_size=50` et `order_inserts=true`), la console affiche :

```text
Session Metrics {
    184200 nanoseconds spent acquiring 1 JDBC connections;
    912400 nanoseconds spent preparing 150 JDBC statements;
    0 nanoseconds spent executing 0 JDBC statements;
    28450100 nanoseconds spent executing 3 JDBC batches;
    31200500 nanoseconds spent executing 1 flushes (flushing a total of 150 entities and 0 collections);
}
```

* **Ce qu'il faut lire :** les `150 JDBC statements` préparés ont bien été regroupés en **`3 JDBC batches`** (`0` requête exécutée unitairement).
* **Bonnes pratiques :** désactivez cette option en production, car le suivi des compteurs en nanosecondes ajoute un léger surcoût CPU.

### Le proxy JDBC P6Spy

Alors que les métriques Hibernate donnent une **vue globale**, **P6Spy** se place comme un proxy entre Hibernate et le pilote JDBC (Oracle, PostgreSQL, MySQL...) pour intercepter et logger chaque échange physique avec la base.

En Spring Boot, il suffit d'ajouter le starter `com.github.gavlyukovskiy:p6spy-spring-boot-starter`. P6Spy distingue dans ses logs les requêtes unitaires (`statement`) des véritables lots expédiés via `executeBatch()` (`batch`) :

```text
# 3 lignes "batch" = 3 allers-retours réseau réels vers la base
14:15:01 | 8 ms  | batch | connection 1 | insert into commande (ref, id) values (?, ?)
14:15:01 | 11 ms | batch | connection 1 | insert into ligne_commande (article, id) values (?, ?)
14:15:01 | 10 ms | batch | connection 1 | insert into ligne_commande (article, id) values (?, ?)
```

P6Spy révèle immédiatement quelles tables composent les lots (ici 1 lot de 50 sur `commande`, puis 2 lots de 50 sur `ligne_commande`) et le temps réseau exact de chaque exécution.

---

## 4. Éliminer le problème N+1 sans sacrifier la pagination

En mode `FetchType.LAZY`, Hibernate remplace les relations par des proxys vides. Parcourir une liste de 20 produits et lire `produit.getCategorie().getNom()` déclenche **1 requête** initiale suivie de **20 `SELECT` supplémentaires**.

La stratégie de résolution dépend du type de relation :

* **Sur une relation `@ManyToOne` :** utilisez `JOIN FETCH` (ou `LEFT JOIN FETCH` pour conserver les entités dont la relation est `NULL`) afin de tout charger en une seule jointure SQL.
* **Le piège sur `@OneToMany` paginé :** ne combinez **jamais** `JOIN FETCH` avec un `Pageable`. Pour ne pas couper une collection au milieu d'une page, Hibernate supprime le `LIMIT` SQL (avertissement `HHH90003004`), charge toute la table en RAM et pagine en mémoire.
* **La solution avec `@BatchSize` :** conservez le mode `LAZY` et configurez globalement `hibernate.default_batch_fetch_size=32` (une puissance de 2 pour optimiser le cache de plans d'exécution SQL). Hibernate chargera les collections de toute la page en une seule clause `WHERE parent_id IN (?, ?, ...)`.
* **Filtrer sur une collection paginée :** pour ne récupérer que les commandes contenant un article cher tout en gardant un vrai `LIMIT` SQL, privilégiez une sous-requête **`EXISTS`** plutôt qu'un `JOIN` avec `DISTINCT` afin d'éviter la multiplication des lignes et le coût d'un tri en base.

---

## Checklist de diagnostic rapide

Face à une lenteur Hibernate, vérifiez systématiquement ces quatre points :
1. **Le volume de colonnes rapatriées** : privilégier les projections DTO en lecture seule.
2. **Le compteur de lots dans `Session Metrics`** : s'assurer que `JDBC batches` remplace les `JDBC statements` unitaires lors des imports.
3. **La catégorie `batch` dans P6Spy** : vérifier qu'aucune entité en `IDENTITY` ou oubli de `order_inserts` ne fragmente les envois réseau.
4. **L'absence de requêtes N+1** : activer `default_batch_fetch_size` et éviter `JOIN FETCH` sur les collections paginées.