# Feuille de route et avancement

Fichier de suivi à mettre à jour à chaque séance : cocher les tâches faites (`- [x]`), changer le statut de la phase, noter la date de fin.
Statuts possibles : `À faire` · `En cours` · `Terminée`.

Une phase n'est terminée que quand le livrable est commité et que je sais répondre aux questions d'oral sans notes.

**Guides de formation détaillés** (chaque action, chaque commande, chaque ligne de code) : dossier [`docs/formation/`](formation/). Un guide est ajouté à chaque nouvelle phase.

| Phase | Guide |
| --- | --- |
| 0 | [phase-0-environnement.md](formation/phase-0-environnement.md) |
| 1 | [phase-1-exploration.md](formation/phase-1-exploration.md) |
| 2 à 11 | livrés au fur et à mesure |

---

## Vue d'ensemble

| Phase | Sujet | Semaines prévues | Statut | Terminée le |
| --- | --- | --- | --- | --- |
| 0 | Environnement | S1 | Terminée | 08/12/2026 |
| 1 | Données et besoins métier | S1 à S2 | À faire | |
| 2 | Ingestion batch vers Bronze | S2 à S3 | À faire | |
| 3 | PostgreSQL et schéma en étoile | S3 à S4 | À faire | |
| 4 | Transformations dbt | S5 à S6 | À faire | |
| 5 | Orchestration Airflow (batch) | S6 à S7 | À faire | |
| 6 | Boutique vivante, ingestion quotidienne | S8 à S9 | À faire | |
| 7 | Qualité, monitoring, alertes | S9 à S10 | À faire | |
| 8 | Streaming quasi temps réel (bonus) | après S12 | À faire | |
| 9 | Power BI | S10 à S11 | À faire | |
| 10 | Analyse et décisions | S11 à S12 | À faire | |
| 11 | CI/CD, README, LinkedIn | S12 | À faire | |

Jalons : **pipeline batch complet** fin S7 · **boutique vivante** fin S10 · **projet publiable** fin S12.

---

## Phase 0 : environnement

**Objectif :** un poste de travail prêt et un dépôt GitHub initialisé.

- [x] Activer la virtualisation (BIOS) et WSL2
- [x] Docker Desktop installé et `docker run hello-world` OK
- [x] Git, Python 3.12, VS Code, Power BI Desktop installés
- [x] DBeaver installé
- [x] Extensions VS Code : Python, Jupyter
- [x] Clé SSH configurée, `ssh -T git@github.com` OK
- [x] Dépôt `olist-data-platform` cloné
- [x] Environnement virtuel `.venv` créé dans le dépôt, pandas / pyarrow / jupyter installés
- [x] Fichiers de base ajoutés (README, .gitignore, requirements.txt, docs/)
- [x] Dataset Olist téléchargé dans `data/source/` (9 CSV)
- [ ] Premier commit poussé

**Livrable :** dépôt initialisé avec README, .gitignore, requirements.txt.
**Oral :** pourquoi un environnement virtuel ? Pourquoi ne pas commiter les données ? Image vs conteneur Docker ?

---

## Phase 1 : données et besoins métier

**Objectif :** comprendre les 9 fichiers et définir les questions business.

- [ ] Notebook d'exploration : lignes, colonnes, types, valeurs manquantes, doublons, plages de dates
- [ ] Schéma des relations entre les 9 tables
- [ ] Pièges identifiés (`customer_id` vs `customer_unique_id`, géolocalisation multiple, dates manquantes, catégories en portugais)
- [ ] `docs/data_dictionary.md` rempli
- [ ] `docs/business_questions.md` rempli (10 à 15 questions + KPI)
- [ ] Post LinkedIn n°1 rédigé et relu

**Livrable :** `notebooks/01_exploration.ipynb`, dictionnaire de données, questions métier, schéma des relations.
**Oral :** granularité de chaque table ? `customer_id` vs `customer_unique_id` ? Anomalies trouvées ?

---

## Phase 2 : ingestion batch vers Bronze

**Objectif :** copie brute, horodatée et rejouable des données historiques.

- [ ] `ingestion/extract_batch.py` : lecture des CSV et contrat de schéma
- [ ] Colonnes techniques `_ingested_at`, `_source_file`
- [ ] Écriture Parquet partitionnée `data/bronze/<table>/ingestion_date=AAAA-MM-JJ/`
- [ ] Découpage : commandes jusqu'au 31/12/2017 seulement (2018 gardé pour la simulation)
- [ ] Logs (lignes lues, écrites, durée, erreurs)
- [ ] Idempotence vérifiée (relance sans doublon)
- [ ] Tests `pytest`

**Livrable :** script d'ingestion, Parquet partitionnés, logs, tests.
**Oral :** Parquet vs CSV ? Idempotence ? Partitionnement ?

---

## Phase 3 : PostgreSQL et schéma en étoile

**Objectif :** un entrepôt de données qui sert de source unique.

- [ ] `docker-compose.yml` avec PostgreSQL et un volume
- [ ] Schémas `raw`, `staging`, `marts`
- [ ] `ingestion/load_raw.py` : chargement des Parquet dans `raw`
- [ ] Schéma en étoile conçu (faits + dimensions) et exporté en image
- [ ] 15 requêtes SQL d'exploration (jointures, agrégations, fenêtres, CTE)
- [ ] Post LinkedIn n°2 rédigé et relu

**Livrable :** Docker Compose, scripts de chargement, `docs/star_schema.png`, `sql/exploration_queries.sql`.
**Oral :** fait, dimension, granularité ? Pourquoi une étoile pour la BI ? Conteneur vs image ?

---

## Phase 4 : transformations dbt

- [ ] Projet dbt initialisé, sources déclarées
- [ ] Modèles `staging`
- [ ] Modèles `intermediate`
- [ ] Modèles `marts` (faits et dimensions)
- [ ] Tests génériques (`unique`, `not_null`, `relationships`, `accepted_values`)
- [ ] Tests personnalisés (prix négatif, livraison avant achat)
- [ ] Documentation et graphe de lignage générés
- [ ] Post LinkedIn n°3 rédigé et relu

**Livrable :** projet dbt, tests verts, capture du lignage.
**Oral :** `ref()` ? Vue, table, incrémental ? Comment tester la qualité ?

---

## Phase 5 : orchestration Airflow (batch)

- [ ] Airflow ajouté au Docker Compose
- [ ] DAG `olist_batch_initial` : ingestion, chargement, `dbt build`, notification
- [ ] Gestion des échecs (`retries`, comportement si dbt échoue)
- [ ] Capture d'un run vert

**Livrable :** DAG fonctionnel. **Jalon : pipeline batch complet.**
**Oral :** DAG ? Tâche en échec ? Pourquoi Airflow ne fait pas les calculs lourds ?

---

## Phase 6 : boutique vivante, ingestion quotidienne

- [ ] Simulateur FastAPI avec horloge simulée (2018)
- [ ] Statuts qui évoluent (`created`, `approved`, `shipped`, `delivered`) et avis en retard
- [ ] MinIO ajouté (Bronze en stockage objet)
- [ ] DAG `olist_daily` avec watermark
- [ ] Modèles dbt incrémentaux (`unique_key`, upsert)
- [ ] `dbt snapshot` sur les commandes (historique des statuts)
- [ ] Backfill testé
- [ ] Démo : 30 jours simulés sans doublon
- [ ] Post LinkedIn n°4 rédigé et relu

**Livrable :** simulateur, DAG quotidien, modèles incrémentaux. **Jalon : boutique vivante.**
**Oral :** watermark ? Donnée en retard ? Complet vs incrémental ?

---

## Phase 7 : qualité, monitoring, alertes

- [ ] Tests de fraîcheur (`dbt source freshness`)
- [ ] Tests de volume et d'anomalie
- [ ] Table `audit.pipeline_runs`
- [ ] Alerte en cas d'échec (e-mail ou webhook)
- [ ] Erreurs injectées et détectées

**Livrable :** tests, table d'audit, alerte déclenchée.
**Oral :** données fiables ? Changement de schéma source ? Test bloquant vs avertissement ?

---

## Phase 8 (bonus) : streaming quasi temps réel

- [ ] Redpanda ajouté
- [ ] Producteur (simulateur qui publie les événements)
- [ ] Consommateur vers `live.order_events`
- [ ] Vue « ventes de l'heure » dans Power BI
- [ ] Comparaison batch vs streaming rédigée

**Oral :** topic, offset ? At-least-once ? Pourquoi pas tout en streaming ?

---

## Phase 9 : Power BI

- [ ] Connexion au schéma `marts`
- [ ] Modèle sémantique (étoile, table de dates, colonnes techniques masquées)
- [ ] Mesures DAX (CA, panier moyen, croissance, cumul annuel, retards, note, récurrence)
- [ ] Page Vue direction
- [ ] Page Ventes et produits
- [ ] Page Clients
- [ ] Page Livraison et satisfaction
- [ ] Page Santé du pipeline

**Livrable :** `.pbix`, captures, export PDF.
**Oral :** colonne calculée vs mesure ? `CALCULATE` ? Import vs DirectQuery ?

---

## Phase 10 : analyse et décisions

- [ ] Tendances et saisonnalité
- [ ] Cohortes et rétention
- [ ] Segmentation RFM
- [ ] Impact du retard de livraison sur la note
- [ ] Pareto vendeurs et catégories
- [ ] (option) Prévision simple du CA
- [ ] Mémo de recommandations (1 à 2 pages)
- [ ] Post LinkedIn n°5 rédigé et relu

**Livrable :** `docs/business_insights.md`, mémo.
**Oral :** insight principal ? Corrélation ou causalité ? Recommandation au directeur logistique ?

---

## Phase 11 : CI/CD, README, LinkedIn

- [ ] GitHub Actions : `ruff`, `pytest`, `dbt build`
- [ ] README complet (problème, architecture, stack, lancement, captures, résultats, limites)
- [ ] Vidéo de démo de 2 minutes
- [ ] Post LinkedIn n°6 rédigé, relu, publié

**Livrable :** dépôt public propre, CI verte, vidéo.
**Oral :** présenter le projet en 2 minutes ? Ce que je ferais autrement ? Passage au cloud ?
