# ADR-0001 — Exécuter les composants KFP dans une image « projet »

- **Statut :** proposé
- **Date :** 2026-11-04
- **Auteur(s) :** @azizlejmi12
- **Relu par :** @montassar2002
- **Périmètre :** socle (Lab 2)
- **Liens :** PR à indiquer

## Contexte

Le Lab 2 transforme les stages de `dvc.yaml` en composants Kubeflow Pipelines. Un composant « léger » ne reçoit que le code de sa fonction : tout le reste (bibliothèques, `dataset.yaml`, `src/`) doit exister dans son conteneur. Contraintes : exécuter exactement le même code que `dvc repro`, un poste à 10 Go de RAM, une connexion lente (un `pip install` à chaque pod serait pénalisant).

## Options envisagées

| Option | Avantages | Inconvénients |
|---|---|---|
| (a) Composants autonomes (`python:3.12-slim`) | Aucune image à construire | Code recopié dans chaque composant, `pip install` à chaque démarrage de pod, deux versions du code qui divergent |
| (b) Image « projet » `localhost:5001/scoring-pipeline` | Même code que DVC, dépendances figées, démarrage rapide | Il faut reconstruire l'image et changer de tag à chaque modification du code |
| (c) Rester sur DVC seul | Plus simple | Pas d'orchestration sur Kubernetes |

## Décision

Nous utilisons l'option (b) : l'image `localhost:5001/scoring-pipeline:1.0.0` (`pipelines/Dockerfile`) embarque `src/`, `dataset.yaml` et `params.yaml`, et tous les composants s'exécutent dedans. Preuve que le code est bien le même : le pipeline lancé sur mon cluster et le test local redonnent `roc_auc = 0.8094`, `business_cost = 108` et un seuil de 0.3182, comme `dvc repro` (visible dans l'onglet Input/Output de `evaluate-model` et dans MLflow).

## Conséquences

- **Positives :** une seule version du code (DVC, Kubeflow, plus tard Airflow et la CI) ; les composants démarrent vite car rien n'est installé au lancement.
- **Négatives / dette acceptée :** tout changement de code exige un nouveau tag (1.0.1) reporté dans `PIPELINE_IMAGE`, sinon le cache de Kubeflow sert d'anciens résultats et les nœuds gardent l'ancienne image. Sur Docker Desktop, `kind load docker-image` échoue : l'image passe par `docker push` vers le registry local.
- **Vérification :** `make check-m2` (image présente dans le registry, 6 composants sur l'image du projet) et comparaison du `roc_auc` entre un run Kubeflow et `dvc repro`. 
