# Rapport Lab 7 : Monitoring en production

Auteur : Montassar Gharbi, ITBS 3e année GL. Date : 27 décembre 2026.

## 1. Architecture déployée

| Composant | Rôle |
|---|---|
| API de scoring (KServe, ns `scoring`) | expose `/predict` et `/metrics` (prometheus-client 0.24.1) et écrit un log JSON par prédiction |
| PodMonitor `scoring-api` | Prometheus scrape chaque révision Knative (label `revision` conservé) |
| kube-prometheus-stack (Prometheus, Alertmanager, Grafana) | métriques, alertes, dashboards |
| Grafana Alloy puis Loki | collecte et stockage des logs de prédiction (rétention 72 h) |
| CronJob `scoring-drift` (Evidently, PSI) | compare les données récentes (lues dans Loki) à la référence DVC `train.csv`, toutes les 15 min |
| Pushgateway | reçoit les métriques de drift du job |
| MinIO / SeaweedFS (bucket `monitoring`) | rapports HTML de drift |
| Webhook CT (Lab 6) | reçoit l'événement de drift et lance le pipeline KFP |

Flux : API -> /metrics -> Prometheus -> Grafana et Alertmanager (webhook). API -> logs JSON -> Alloy -> Loki -> CronJob de drift -> Pushgateway -> Prometheus. Si le drift est fort, `calc_drift.py` appelle le webhook de ré-entraînement.

## 2. Instrumentation et dashboard

Métriques : `ml_predictions_total`, `ml_inference_latency_seconds`, `ml_prediction_score`, `ml_predictions_by_group_total` (age, personal_status, foreign_worker), `http_requests_total`, `ml_model_info`. Le dashboard `scoring-overview` est chargé par un ConfigMap (label `grafana_dashboard=1`).

En charge normale : environ 19,6 requêtes/s, 100 % de succès, P95 d'environ 7 ms, version 2.1.13, modèle 12, seuil 0,3182.

![Dashboard en charge normale](captures/m7-dashboard-normal.png)

Pendant le drift (age x0,6 et credit_amount x2,5) :

![Dashboard pendant le drift](captures/m7-dashboard-drift.png)

## 3. Alertes

Six règles dans le PrometheusRule `scoring-alerts` (détail et runbooks : `monitoring/scoring-alerts.yaml` et `monitoring/runbooks.md`) :

| Alerte | Objet |
|---|---|
| ScoringHighLatency | latence P95 au-dessus du SLO |
| ScoringErrorBudgetBurn | consommation trop rapide du budget d'erreurs |
| ScoringDataDrift | part de variables en dérive (label `ct_trigger`) |
| ScoringPositiveRateShift | décalage du taux de décisions positives |
| ScoringNoReplicaAvailable | plus aucune réplique disponible |
| ScoringDriftJobStale | le job de drift ne tourne plus |

Routage : AlertmanagerConfig `scoring-slack` vers un webhook, dont l'URL est dans le Secret Kubernetes `slack-webhook` (jamais dans Git). Test : l'alerte `ScoringTestSlack` a bien été reçue (`[FIRING] ScoringTestSlack`, canal `#ml-alerts`).


## 4. Démo de drift (horodatages, heure locale)

| Moment | Observation |
|---|---|
| Avant (trafic normal, 13:09) | 0 variable sur 20 en dérive, PSI max 0,147 (credit_amount) |
| Pendant (trafic drift lancé vers 14:48) | job manuel : age PSI 4,133 (dérive), credit_amount PSI 1,415 (dérive), 2 variables sur 20 (part 0,10) |
| Réaction (vers 15:00) | `calc_drift.py` appelle le webhook : HTTP 202, run KFP `f6e353ca-d5ff-41cf-ab1c-eb7fc855d535` |
| Après | run SUCCEEDED, mais la gate de promotion a REFUSÉ le modèle v13 |

Gate : règle `business_cost <= coût du champion`. Challenger v13 : roc_auc 0,8094, coût 108. Champion v12 : roc_auc 0,8026, coût 105. Le coût est plus élevé, donc refus. Le champion v12 reste en production. C'est le comportement voulu : un ré-entraînement déclenché par le drift ne remplace pas le champion s'il n'est pas meilleur sur le critère métier.

Limite : l'événement n'avait pas de `data_uri`, le pipeline a donc ré-entraîné sur les données d'origine et non sur les données dérivées.


## 5. Analyse du canary

Nouvelle image 2.1.14 (même modèle v12), analysée par `monitoring/canary_analysis.py` (6 garde-fous : observabilité, volume, erreurs, latence, PSI des scores, taux de décisions).

| Palier | Résultat |
|---|---|
| 10 % | 6 PASS. Volumes 3341 (stable) et 396 (canary), PSI 0,031, décisions 58,8 % et 58,6 %. Décision : CONTINUE vers 50 % |
| 50 % | 6 PASS. Volumes 1307 et 1205, PSI 0,024, décisions 59,3 % et 57,8 %. Décision : PROMOTE (commit `gitops(prod): promote 100% 2.1.14`) |
| Canary défectueux (image 2.0.0 sans /metrics) | FAIL observabilité (up=0), les autres garde-fous en WAIT. Décision : ROLLBACK, code retour 1, commit `gitops(prod): rollback 0% 2.0.0`, retour à 100 % sur la révision stable |

Après le test, la prod a été remise à 2.1.14 à 100 % (modèle v12). Rapports : `reports/m7/canary-analysis.md` (dernier palier) et `reports/m7/canary-rollback.md`.

## 6. Améliorations à prévoir

- Alertes de burn rate sur plusieurs fenêtres (rapide 5 min et lente 1 h) pour limiter les faux positifs.
- Ré-entraînement automatique : Alertmanager appelle directement le webhook (`webhookConfigs`), et le pipeline reçoit les données dérivées (`data_uri`).
- Labels réels (retard de plusieurs semaines) pour suivre la vraie performance et non seulement le drift.
- Dashboards par équipe (exploitation, data science, métier) et suivi des groupes protégés (age, foreign_worker).
- Logs de prédiction : données personnelles, donc rétention courte (72 h), accès limité et anonymisation à prévoir.
- Automatiser l'analyse du canary dans la CI (le code retour 1 s'y prête déjà).

## Note sur la vérification automatique

`make check-m7` donne 14/15. Le contrôle « Dashboard scoring-overview chargé par Grafana » exécute `test -f /tmp/dashboards/scoring-overview.json` dans le pod Grafana. L'image Grafana 13.2.3 ne contient ni `test` ni `ls` (`executable file not found in $PATH`), donc ce contrôle échoue alors que le dashboard est bien chargé : la ConfigMap `scoring-dashboards` (label `grafana_dashboard=1`) existe et le dashboard s'affiche dans Grafana (voir les captures de la section 2).
Le contrôle « Fichiers du lab » cherchait `monitoring/values-monitoring.yaml` alors que le fichier est dans `infra/monitoring/` : j'ai ajouté un lien symbolique.
