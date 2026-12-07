# Rapport · Projet TP dirigé LocaPro

**Étudiant :** <login>

Pour chaque étape : la mesure obtenue (reprise de `results/mesures.json`), la limite constatée, et pourquoi passer à la base suivante. Deux ou trois phrases suffisent ; c'est le raisonnement qui est évalué.

## Les sept étapes

| Étape | Base       | Mesure obtenue                                                                                                                                                                                                                                                                                                                                                                     | Limite constatée                                                                                                                                                                                                                                          | Pourquoi passer à la suivante                                                                                                             |
|-------|------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------|
| 1     | PostgreSQL | { "locations confirmées (10 unités, 50 clients)": 10, "table large : colonnes d'attributs": 18, "table large : cases vides (%)": 82.1, "recherche à 3 critères, table large (ms)": 6.511, "recherche à 3 critères, EAV (ms)": 13.702, "jointures en EAV pour 3 critères": 3 }                                                                                                      | La limite constatée est que la table large ne permet pas de gérer des attributs variés pour les équipements. On se retrouve avec beaucoup de cases vides : 82.1%. De plus, la recherche avec les attributs est lente.                                     | On passe à MongoDB car elle permet de gérer des attributs sans avoir à créer de nouvelles colonnes.                                       |
| 2     | MongoDB    | { "location naïve : locations confirmées pour 10 unités": 50, "location atomique : locations confirmées pour 10 unités": 10, "lecture d'une fiche, 1 client, p95 (ms)": 2.099, "lecture d'une fiche, 16 clients, p95 (ms)": 5.371, "lecture d'une fiche, 16 clients, débit (par s)": 4224 }                                                                                        | La limite constatée est que MongoDB relis les données à chaque requête même si elles ne changent pas, ce qui ralentit les performances.                                                                                                                   | On passe à Redis car elle permet de gérer les données en mémoire de manière rapide.                                                       |
| 3     | Redis      | { "fiche depuis MongoDB, 16 clients, p95 (ms)": 6.056, "fiche depuis le cache, 16 clients, p95 (ms)": 3.684, "fiche depuis MongoDB, 16 clients, débit (par s)": 3715, "fiche depuis le cache, 16 clients, débit (par s)": 5400, "durée d'affichage d'un tarif périmé (s), cache de 10 s": 10.0, "octets par événement dans Redis": 38, "un an d'historique en mémoire (Go)": 413 } | La limite constatée est de Redis est le coût de conserver un historique des données en mémoire, avec le risque que les données soient périmées.                                                                                                           | On passe à Cassandra car elle permet de stocker les données de manière distribuée et durable.                                             |
| 4     | Cassandra  | { "débit d'écriture (événements par seconde)": 1585, "20 dernières pages d'un client (ms)": 5.658, "requête hors clé avec ALLOW FILTERING (ms)": 132.483, "lecture ONE, 2 nœuds en service": "répond (4.407 ms)", "lecture QUORUM, 2 nœuds en service": "répond (5.466 ms)", "lecture ALL, 2 nœuds en service": "ÉCHEC (Unavailable)" }                                            | La limite constatée de Cassandra est sa difficulté à explorer des relations qui n'étaient pas prévues. Elle refuse la requête avec l'équipement 7 et prend 132,483 ms.                                                                                    | On passe à Neo4j car elle permet de modéliser les relations entre les données par des graphique.                                          |
| 5     | Neo4j      | { "2 sauts, Cypher (ms)": 19.803, "2 sauts, SQL (ms)": 85.05, "3 sauts, Cypher (ms)": 70.9, "3 sauts, SQL (ms)": 2850.015, "« ponceuse pour la terrasse » : équipements pour la terrasse parmi 50 trouvés par le nom": 21, "équipements pour la terrasse introuvables par le nom": 337 }                                                                                           | La limite constatée de Neo4j est qu'elle ne permet pas de comprendre les intentions. Pour la recherche "ponceuse pour la terrasse", elle ne trouve que 21 équipements sur 50 et 337 équipement pour la terrasse qui ne contiennent pas le mot "ponceuse". | On passe à pgvector car elle permet de gérer les vecteurs d'attributs dans PostgreSQL. Ce qui permet de faire des recherches sémantiques. |
| 6     | pgvector   |                                                                                                                                                                                                                                                                                                                                                                                    |                                                                                                                                                                                                                                                           |                                                                                                                                           |
| 7     | Assemblage |                                                                                                                                                                                                                                                                                                                                                                                    |                                                                                                                                                                                                                                                           |                                                                                                                                           |

**Conditions de mesure** (machine, mémoire donnée à Docker, nombre de clients simultanés, autres programmes ouverts) :

## Questions de l'étape 4

- Avec N = 3, quels couples (R, W) garantissent de relire la dernière écriture ? 
Avec N = 3, les couples (R, W) qui garantissent de relire la dernière écriture sont ceux qui ont R + W > 3, soit les couples (1, 3), (2, 2), (2, 3), (3, 1), (3, 2), et (3, 3).
- Pourquoi `QUORUM` survit-il à la panne d'un nœud, et pas `ALL` ?
`QUORUM` survit à la panne d'un nœud car il nécessite que seulement deux des trois nœuds soient disponibles contrairement à `ALL` qui nécessite que tous les nœuds soient disponibles.

## Questions de l'étape 7

- Pourquoi PostgreSQL passe-t-il en premier, et pourquoi l'événement est-il écrit dans la même transaction que la réservation ?
- Pendant la panne du graphe, que voit le client avec la location directe, et avec la location fiable ? Combien de désaccords restent dans chaque cas ?
- Qu'est-ce qui rend chaque effet de `propager()` rejouable ? Que se passerait-il sans cela ?
- Que garantit la boîte d'envoi, et que ne garantit-elle pas ? Pourquoi ne pas faire une seule transaction sur les quatre bases ?

## Architecture finale

Une ligne par donnée de LocaPro.

| Donnée | Base | Copies | Niveau de garantie | Mesure qui justifie ce choix |
| --- | --- | --- | --- | --- |
| Réservations et parc | | | | |
| Catalogue des équipements | | | | |
| Panier | | | | |
| Cache des fiches, équipements les plus loués | | | | |
| Historique de navigation | | | | |
| Recommandations | | | | |
| Recherche (mots et sens) | | | | |

**Ce qui casserait d'abord avec cent fois plus d'utilisateurs, et pourquoi :**
