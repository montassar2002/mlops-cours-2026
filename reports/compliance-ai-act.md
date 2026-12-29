# Rapport de conformité AI Act / RGPD — modèle `scoring-model` v12

Binôme : Montassar Gharbi et Aziz Lejmi · Date : 29 décembre 2026 · Statut : prototype pédagogique (cours MLOps, ITBS).
Ce rapport n'est pas un avis juridique ; les dates sont vérifiées à la date indiquée et doivent l'être à nouveau avant tout usage réel.

## 1. Classification du risque

- **Usage pédagogique actuel** : aucun système n'est mis sur le marché et aucune décision réelle n'est prise ; aucune obligation de l'AI Act ne s'applique aujourd'hui.
- **Usage réel hypothétique** : un système destiné à évaluer la solvabilité des personnes physiques ou à établir leur score de crédit (sauf détection de fraude) est un système **à haut risque** : annexe III, point 5 b), du règlement (UE) 2024/1689.
- **Calendrier (vérifié le 29/12/2026)** : le « Digital Omnibus on AI », règlement (UE) 2026/1744, publié au Journal officiel le 24 juillet 2026 et entré en vigueur le 27 juillet 2026, a reporté les obligations des systèmes à haut risque de l'annexe III au **2 décembre 2027** (2 août 2028 pour l'annexe I). Les interdictions (art. 5) s'appliquent depuis le 2 février 2025.
- **Rôles** : en cas de mise en service, la banque serait « déployeur » (obligations des art. 26 et 27) et l'équipe qui développe le modèle « fournisseur » (art. 16).
- **Le RGPD s'applique déjà** (art. 22 depuis 2018), indépendamment du report de l'AI Act, ainsi que la directive (UE) 2023/2225 sur le crédit aux consommateurs (applicable à partir du 20 novembre 2026, droit à une intervention humaine en cas d'évaluation automatisée de la solvabilité).

## 2. Checklist AI Act

| Obligation (articles) | Comment on la remplit ici | Preuve |
|---|---|---|
| Gestion des risques (art. 9) | Risques identifiés : discrimination (âge, statut personnel, nationalité), dérive, usage hors périmètre ; atténuations comparées | `reports/fairness_baseline.*`, `reports/fairness_mitigated.*`, Model Card §7-9 |
| Données et gouvernance des données (art. 10) | Données versionnées (DVC), qualité et représentativité analysées, groupes trop petits signalés, doute sur l'encodage de `personal_status` | `dvc.lock`, Model Card §5-6, `reports/fairness_baseline.txt` |
| Documentation technique (art. 11) | Model Card en 11 sections, traçabilité MLflow/DVC/Git | `model-card/model-card.md` |
| Journalisation (art. 12) | Journaux de prédiction JSON (Loki, rétention 72 h), métriques Prometheus, historique Git des déploiements | Lab 7 : `packaging/app/serve.py`, `monitoring/` |
| Transparence et information (art. 13, 86) | Explications SHAP globales et locales rédigées en clair, test contrefactuel | `reports/shap_*.png`, `reports/explanations_local.md` |
| Contrôle humain (art. 14) | Non implémenté : l'API renvoie un score, aucune revue humaine | voir Écarts |
| Exactitude, robustesse, cybersécurité (art. 15) | ROC AUC et coût métier mesurés ; scan Trivy, image distroless non-root, ModelScan, RBAC minimal, secrets gérés par ESO | `reports/trivy_*.txt`, `reports/modelscan_*`, `k8s/rbac-scoring.yaml`, `k8s/mlflow-creds-source.yaml` |
| Système de gestion de la qualité, surveillance après commercialisation (art. 17, 72) | Monitoring en production, alertes de dérive, canary analysé par les métriques | Lab 7 : `monitoring/`, `reports/m7/` |

## 3. Preuves produites

- **Sécurité** : `reports/trivy_full.txt`, `reports/trivy_critical.txt` (63 CVE HIGH/CRITICAL), `reports/trivy_distroless.txt` (20 CVE HIGH, aucune CRITICAL), `packaging/Dockerfile.distroless`, `reports/modelscan_pickle.*`, `reports/modelscan_onnx.txt`.
- **Équité** : `reports/fairness_baseline.{txt,json}` (trois attributs sensibles au seuil du modèle, v12, seuil 0,318), `reports/fairness_mitigated.{txt,json}` (cinq stratégies comparées par attribut, avec test de proxy).
- **Explicabilité** : `reports/shap_summary_bar.png`, `reports/shap_beeswarm.png`, `reports/shap_waterfall_*.png`, `reports/explanations_local.md`.
- **Documentation** : `model-card/model-card.md`.
- **Kubernetes** : `k8s/rbac-scoring.yaml` (ServiceAccount `scoring-sa` sans jeton monté, appliqué en production via Git), `k8s/mlflow-creds-source.yaml` (ExternalSecret, aucune valeur secrète).

## 4. Écarts

Ce qu'on ne peut pas prouver automatiquement ni avec ce prototype :

- **Supervision humaine** (AI Act art. 14, RGPD art. 22) : aucune revue humaine du refus ni procédure de contestation.
- **Équité démontrée** : les ratios d'acceptation de l'âge (0,70), du statut personnel (0,61) et de la nationalité (0,61) sont sous 0,8 ; les groupes de `personal_status` et `foreign_worker` ont moins de 30 individus, donc aucune conclusion statistique n'est possible. Aucune atténuation n'est déployée.
- **Traitement différencié** : sur le cas limite expliqué (demande 807), changer un seul attribut sensible suffit à faire basculer la décision.
- **Qualité des données** : jeu ancien (publié en 1994), encodage de `personal_status` contesté.
- **Organisation** : pas de comité d'éthique, pas d'analyse d'impact, pas de conservation de la documentation pendant 10 ans, pas d'enregistrement dans la base de données européenne.
- **Données personnelles** : les journaux de prédiction sont des données personnelles (rétention de 72 h seulement, sans anonymisation).

## 5. Recommandations

Pour passer à un usage réel en haut risque :

1. Réaliser une AIPD (analyse d'impact relative à la protection des données, RGPD art. 35) et l'analyse d'impact sur les droits fondamentaux (AI Act art. 27, obligatoire pour les déployeurs d'un scoring de crédit).
2. Mettre en place une intervention humaine effective sur chaque refus, avec explication au demandeur et voie de contestation (RGPD art. 22, directive 2023/2225).
3. Ré-entraîner sous contrainte d'équité (in-processing) sur des données récentes et suffisamment grandes par groupe, puis re-mesurer ; faire valider le choix de la contrainte par un juriste.
4. Intégrer l'audit d'équité à la CI comme gate (échec si le ratio d'acceptation passe sous 0,8 pour un groupe d'au moins 30 demandes) et suivre l'équité en production (Prometheus).
5. Signer l'image (Cosign), exiger un SBOM, appliquer la Pod Security Admission `restricted`.
6. Enregistrer le système dans la base de l'UE, conserver la documentation 10 ans, planifier un audit annuel.

## Sources

- Règlement (UE) 2024/1689 (AI Act), annexe III point 5 b), art. 6, 9 à 15, 17, 26, 27, 72, 86 : https://eur-lex.europa.eu/eli/reg/2024/1689/oj
- Règlement (UE) 2026/1744 (Digital Omnibus on AI), publié au JO le 24 juillet 2026 : https://www.cuatrecasas.com/en/global/intellectual-property/art/digital-omnibus-ai-has-been-published
- Entrée en vigueur le 27 juillet 2026 et nouveaux délais : https://www.whitecase.com/insight-alert/eu-ai-omnibus-enters-force-amending-ai-act
- Synthèse des nouvelles échéances (2 décembre 2027 pour l'annexe III) : https://cdp.cooley.com/digital-ai-omnibus-delays-key-deadlines-introduces-new-rules/
- RGPD, règlement (UE) 2016/679, art. 15, 22 et 35 : https://eur-lex.europa.eu/eli/reg/2016/679/oj
- CJUE, 7 décembre 2023, C-634/21 (SCHUFA) et 27 février 2025, C-203/22 (explication de la logique sous-jacente)
- Directive (UE) 2023/2225 sur les contrats de crédit aux consommateurs : https://eur-lex.europa.eu/eli/dir/2023/2225/oj
