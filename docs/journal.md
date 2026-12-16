# Journal de bord du binôme

<!--
Mode d'emploi (à garder en tête du fichier) :
- Une entrée par séance (et par session de travail importante hors séance), la plus récente en bas.
- 3 à 5 lignes : qui a piloté, ce qui a été fait, ce qui a bloqué ou ce qui a été appris,
  la prochaine étape. Pas de roman : c'est un outil de pilotage, pas un rapport.
- Titre d'entrée au format exact « ## S<n> — AAAA-MM-JJ — <sujet> » (date réelle) :
  le pré-contrôle de rendu (make check-m10) compte les entrées datées.
- Liez les PR, issues et ADR (#12, docs/adr/0003-...). Les problèmes non résolus restent
  visibles : c'est précisément ce qui aide l'enseignant à vous débloquer.
- L'entrée d'exemple ci-dessous (date AAAA-MM-JJ) n'est pas comptée ; supprimez-la
  quand vous aurez écrit la vôtre.
-->

**Binôme :** @azizlejmi12 (Aziz Lejmi), @montassar2002 (Montassar Gharbi)
**Repo :** https://github.com/montassar2002/mlops-cours-2026
**Dataset :** german-credit (fil rouge)
**Extensions :** [À compléter à la S8 : @pseudo-1 → ext/<nom> · @pseudo-2 → ext/<nom>]


<!-- Vos entrées commencent ici. Modèle :

## S1 — AAAA-MM-JJ — Lab 0 : setup

- **Pilote / copilote :**
- **Fait :**
- **Bloqué / appris :**
- **Prochaine étape :**

-->

## S1 — 2026-10-29 — Lab 0 : setup (poste Windows/WSL2)

- **Pilote / copilote :** @montassar2002 / @azizlejmi12 (je rejoue sur mon propre cluster)
- **Fait :** WSL2 + Docker Desktop, cluster kind, SeaweedFS, MLflow, smoke tests MLflow et DVC ; `make check-m0` 19/19.
- **Bloqué / appris :** horloge WSL2 décalée (`x509: certificate has expired`), `make pf` s'arrête chez moi (tunnels lancés à la main), scripts `.sh` sans droit d'exécution.
- **Prochaine étape :** Lab 1, remettre mon cluster à niveau (`dvc repro`, `grid_search`, `promote`).

## S2 — 2026-10-30 — Lab 1 : remise à niveau de mon cluster

- **Pilote / copilote :** @montassar2002 / @azizlejmi12 (je rejoue)
- **Fait :** `dvc repro` + `dvc push`, `grid_search` (22 runs), `promote` (@champion), Feast ; `make check-m1` 18/18.
- **Bloqué / appris :** le chargement du `@champion` bloquait, MLflow renvoie des URL présignées `http://s3.storage:8333` inconnues depuis WSL (correctif : `127.0.0.1 s3.storage` dans `/etc/hosts`). `dvc.lock` laissé modifié, non commité (consigne du lab).
- **Prochaine étape :** Lab 2, Kubeflow Pipelines.

## S3 — 2026-11-01 — Lab 2 : Kubeflow Pipelines

- **Pilote / copilote :** @montassar2002 / @azizlejmi12 (je rejoue)
- **Fait :** KFP 2.17.2 installé, image `scoring-pipeline:1.0.0` poussée dans le registry local, pipeline exécuté sur mon cluster ; `make check-m2` 14/18.
- **Bloqué / appris :** téléchargements d'images très lents et `kind load docker-image` en échec, contournés avec `docker save --platform linux/amd64` + `kind load image-archive` ; mémoire WSL portée à 10 Go.
- **Prochaine étape :** test du cache, Airflow (étape 7), rapport (étape 9).

## S4 — 2026-11-23 — Lab 3 : gate de validation (étapes 1 à 4)

- **Pilote / copilote :** @azizlejmi12 / @montassar2002
- **Fait :** contrat Great Expectations généré depuis dataset.yaml (67 expectations, dossier gx/), image scoring-pipeline 1.1.0, gate avec 1 Gi de mémoire ; pipeline de test sur données corrompues : validate-data en échec et prepare-features jamais lancé (vérifié sur mon cluster Kubeflow). PR #7 fusionnée. Relu les PR #6 (tests, validate_model) et #8 (drift).
- **Bloqué / appris :** SonarCloud fait échouer le Quality Gate de la PR #8 (cote de sécurité C, parcours de chemin : les chemins CSV passés en argument sont lus sans validation, alerte affichée ligne 162) : signalé à mon binôme, correction ou justification à suivre. Sur un échec, Kubeflow ne publie pas le rapport HTML du gate, le diagnostic se lit dans les logs du poste.
- **Prochaine étape :** relire la correction de la PR #8, puis les composants KFP detect_drift et validate_model (binôme) ; faire le run normal du pipeline sur mon cluster.

## S5 — 2026-11-28 — Lab 3 : remise à niveau de mon cluster (20/20)

- **Pilote / copilote :** @montassar2002 / @azizlejmi12 (je rejoue sur mon cluster)
- **Fait :** relu et approuvé les PR #6, #8 (drift) et #10 (pipeline final à 3 gates) de mon binôme ; image scoring-pipeline 1.2.0 construite (make pipeline-image), trois runs Kubeflow (scoring-pipeline SUCCEEDED, scoring-bad-data-test FAILED comme voulu, scoring-drift-demo SUCCEEDED) ; make check-m3 : 20/20.
- **Bloqué / appris :** mon premier lancement des runs s'est arrêté (Ctrl+Z a suspendu le script) et le premier pod est resté en ContainerStatusUnknown : l'image 1.2.0 n'était pas encore dans mon registry local. Relancé en arrière-plan après make pipeline-image. Ma relecture de la PR #8 a fait corriger une alerte SonarCloud (chemins CSV lus sans validation).
- **Prochaine étape :** relire la PR #11 (Lab 4, packaging) puis remettre mon cluster à niveau (images naive, optimized, bentoml).

## S8 — 2026-12-16 — Lab 5 : serving avec KServe

- **Pilote / copilote :** @azizlejmi12 / @montassar2002 (il rejoue sur son cluster)
- **Fait :** InferenceService `scoring-model` (Knative + Kourier), autoscaling jusqu'à 5 pods avec scale-to-zero, tests Locust à 100/500/1000 utilisateurs (431, 793 et 668 req/s ; P99 de 110, 680 et 2300 ms ; 0 à 0,01 % d'erreurs), canary 90/10 de l'image 2.0.0 (175/25 sur 200 requêtes) puis promotion à 100 % ; `make check-m5` 14/14. PR #13 relue et approuvée par mon binôme, qui a rejoué le lab (14/14).
- **Bloqué / appris :** `make kserve` s'arrêtait sur le webhook des configs LLM (contrôleurs LLM mis à 0, metrics-server installé à la main) ; Locust `--processes` avec `--csv` plante, test à 500 utilisateurs refait sans `--processes` ; le CPU des pods ne dépasse pas 3,3 cœurs sur 5, donc la saturation vers 800 req/s vient sans doute de Locust et du PC (hypothèse non vérifiée). PR #13 fusionnée sans avoir ouvert l'onglet Checks : le Quality Gate SonarCloud est rouge sur `main` (fiabilité D et sécurité D sur le nouveau code) et je n'ai pas accès au projet Sonar.
- **Prochaine étape :** lire les problèmes Sonar avec mon binôme et corriger ou justifier (PR `fix`), ADR sur le canary, puis Lab 6.
