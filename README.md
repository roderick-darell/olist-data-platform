# Olist Data Platform

> Projet en construction. Avancement détaillé dans [docs/ROADMAP.md](docs/ROADMAP.md).

Plateforme de données e-commerce construite de bout en bout, de l'ingestion des données brutes jusqu'aux décisions business dans Power BI.

## Le problème

Une boutique en ligne génère chaque jour des commandes, des paiements, des livraisons et des avis clients. Pour piloter l'activité, il faut que ces données arrivent automatiquement, propres et fiables, dans un outil d'analyse.

Ce projet reproduit cette chaîne à partir du jeu de données public **Olist Brazilian E-Commerce** (environ 100 000 commandes, 2016 à 2018) :

1. **Chargement historique** des données 2016 à 2017 (cas d'une migration vers une nouvelle plateforme).
2. **Boutique simulée** : les commandes de 2018 sont rejouées jour après jour par une API qui imite le back-office du site, et le pipeline les ingère quotidiennement de façon incrémentale.
3. **Analyse** dans Power BI pour dégager des tendances et formuler des recommandations.

Olist est un jeu de données historique : le flux quotidien est **simulé** à partir de données réelles, il ne s'agit pas de ventes en direct.

## Architecture

*(schéma à venir)*

Sources (CSV Olist, API simulée) → Ingestion Python → Data lake Bronze (Parquet / MinIO) → Entrepôt PostgreSQL (raw, staging, marts) transformé par dbt → Power BI. Le tout orchestré par Airflow et lancé avec Docker Compose.

## Stack

| Rôle | Outil |
| --- | --- |
| Ingestion, simulateur | Python, pandas, FastAPI |
| Stockage brut | Parquet, MinIO |
| Entrepôt | PostgreSQL |
| Transformation, tests | dbt |
| Orchestration | Apache Airflow |
| Infrastructure | Docker Compose |
| Visualisation | Power BI |
| CI | GitHub Actions |

## Lancer le projet

*(instructions à venir)*

## Résultats business

*(à venir, phase 10)*

## Structure du dépôt

```
docs/        documentation : feuille de route, journal, dictionnaire, décisions
```

*(complétée au fur et à mesure)*

## Auteur

Roderick Tchinde, Master Informatique, Université de Lille.
[GitHub](https://github.com/roderick-darell) · [Portfolio](https://roderick-darell.github.io)
