# Rapport comparatif — Kubeflow Pipelines vs Airflow (Lab 2)

**Binôme :** Montassar Gharbi (binôme en cours de rattrapage, pas encore au Lab 2) · **Date :** 03/11/2026 · **Machine :** Intel Core i7-1165G7, 16 Go de RAM (10 Go alloués à WSL2), Windows 11 + WSL2 Ubuntu 22.04 + Docker Desktop · **Dataset :** german-credit

## 1. Contexte

Nous avons orchestré un pipeline de scoring de crédit en 6 steps (ingest, validate, prepare, train, evaluate, register) sur le jeu german-credit (1 000 lignes), d'abord avec Kubeflow Pipelines, puis avec Airflow. Les steps tournent dans un cluster kind local (1 control-plane, 2 workers), un step par pod, avec la même image `scoring-pipeline:1.0.0`. Les deux orchestrateurs partagent le code de `src/`, le serveur MLflow du cluster (tags `launched_by=kfp` ou `airflow`) et la règle de promotion `@champion` lue dans `dataset.yaml`.

## 2. Résultats quantitatifs

| Mesure | KFP | Airflow |
|---|---|---|
| Installation de zéro | non chronométrée : commencée le 24/10, avec dépannage de MySQL et metadata-grpc et téléchargements lents | environ 19 min, surtout du téléchargement d'images (`make airflow`) |
| Temps jusqu'au premier run réussi | premier run vert le 31/10 à 21h27, travail réparti sur plusieurs sessions | environ 10 min de travail (estimé) |
| Durée d'un run complet | 5 min 48 s (1er run, avec téléchargement de l'image) | 1 min 16 s |
| Relance avec les mêmes paramètres | 2 min 12 s (3 steps servis par le cache) | 1 min 16 s (pas de cache) |
| Hot-reload d'un step | environ 3 min (recompiler, uploader, lancer ; estimé) | environ 2 min (scan du dossier, lancer ; estimé) |
| Lignes de code propres à l'orchestrateur | 282 | 70 |
| Mémoire consommée par l'outil | environ 3,3 Go (cluster kind avec KFP, MLflow et S3) | environ 1,8 Go (7 conteneurs) |

## 3. Analyse qualitative

### Developer experience

KFP offre des artefacts typés (Dataset, Model, Metrics) et un lineage en un clic dans l'UI, mais demande beaucoup plus de code (282 lignes contre 70) et une installation lourde (14 pods). Le DAG Airflow est court, mais Airflow ne transporte aucun fichier : il a fallu écrire à la main, dans `pipelines/stage.py`, la copie vers un dossier S3 par run, et n'utiliser XCom que pour de petites valeurs.

### Scaling

Les deux outils lancent un pod par step, avec des limites de ressources par step (`set_memory_limit` côté KFP, `container_resources` côté Airflow). Le cache de KFP évite de refaire les étapes de données quand rien ne change, ce qui compte surtout pour des données volumineuses. Airflow n'a pas de cache natif, mais gère mieux les plannings et les nombreuses dépendances entre tâches.

### Debugging

Dans les deux cas, le stdout d'un step se lit dans l'onglet Logs. KFP ajoute les entrées et sorties de chaque step, utiles pour retrouver l'origine d'un artefact. Les pannes d'infrastructure de KFP (MySQL, metadata-grpc) étaient plus difficiles à diagnostiquer que celles d'Airflow.

## 4. Recommandation

Nous choisirions KFP pour un pipeline de ML dont les étapes de données sont coûteuses et rarement modifiées, avec un besoin de lineage et d'artefacts typés, à condition d'avoir un cluster Kubernetes et au moins 6 Go de RAM. Nous choisirions Airflow pour orchestrer des tâches variées (ETL, notifications, entraînements planifiés) avec un planning, une équipe qui le connaît déjà, et en acceptant de gérer soi-même le transport des fichiers via S3.

## 5. Limites de la comparaison

Ce lab ne dit pas comment les deux outils se comportent sur un vrai cluster (GKE, EKS) ni sous charge : un seul dataset de 1 000 lignes, une seule machine, un seul run par mesure. Nous n'avons pas testé le KubernetesExecutor d'Airflow, seulement des pods lancés par le KubernetesPodOperator. Les durées du premier run KFP incluent le téléchargement de l'image, et nos temps d'installation sont faussés par une connexion lente. Le hot-reload est estimé, pas chronométré, et nous n'avons pas testé le parallélisme de plusieurs entraînements.
