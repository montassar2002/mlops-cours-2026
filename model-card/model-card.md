# Model Card — `scoring-model` v12 (scoring de crédit, jeu german-credit)

Binôme : Montassar Gharbi et Aziz Lejmi · Dataset : german-credit (`name` de dataset.yaml) · Date : 29/12/2026 ·
Statut : prototype pédagogique (cours MLOps, ITBS), jamais utilisé pour de vraies décisions de crédit.

Format inspiré de Mitchell et al. (2019), complété par la sécurité de la chaîne et le cadre réglementaire.

## 1. Détails du modèle

- **Nom / version** : `scoring-model` version 12, alias `@champion` dans le Registry MLflow, run `5281d90ebfd14cc6a3511f51c15eada3`.
- **Type** : Pipeline scikit-learn : prétraitement défini par `dataset.yaml` (variables catégorielles encodées en one-hot) puis `LogisticRegression` (hyper-paramètres : {'C': 0.1, 'class_weight': 'balanced', 'max_iter': 1000, 'penalty': 'deprecated', 'solver': 'lbfgs'}).
- **Sortie et décision** : le modèle prédit P(bad), la probabilité que le demandeur soit un mauvais payeur. La demande est REFUSÉE si P >= 0.3182. Ce seuil (et non 0,5) minimise le coût métier de `dataset.yaml` (un mauvais payeur accepté coûte 5, un bon payeur refusé coûte 1) ; il est enregistré dans le run MLflow.
- **Artefacts** : modèle skops dans le Registry, export ONNX (`packaging/model/model.onnx`) servi par l'API ; image Docker `scoring-api` (production : image du Lab 6/7) et image durcie `scoring-api:1.0.0-distroless` (Lab 8).
- **Traçabilité** : données et pipeline versionnés avec DVC (`dvc.lock`), runs et Registry dans MLflow, code et manifests dans Git (déploiement GitOps par Argo CD), métriques de production dans Prometheus.
- **Auteurs / contact / licence / citation des données** : Montassar Gharbi et Aziz Lejmi (dépôt `montassar2002/mlops-cours-2026`). Code du cours ; données : German Credit (Statlog, UCI), citer Hofmann, H. (1994), UCI Machine Learning Repository, licence CC BY 4.0.

## 2. Usage prévu

- **Usage primaire** : démonstration pédagogique d'une chaîne MLOps complète (entraînement, déploiement, monitoring, audit) sur un scoring de crédit à la consommation.
- **Utilisateurs visés** : étudiants et enseignants du cours MLOps ; jamais un conseiller ou un client final.
- **Usages interdits (hors périmètre)** :
  1. Décider automatiquement d'un refus ou d'un accord de crédit réel (RGPD art. 22 : intervention humaine obligatoire).
  2. Fixer un taux d'intérêt, un plafond ou des conditions de prêt à partir du score.
  3. Appliquer le modèle à une autre population (autre pays, autre époque, autre produit) : les données sont anciennes et allemandes.
  4. Utiliser les attributs sensibles (âge, statut personnel, nationalité) pour cibler, exclure ou segmenter un groupe.
  5. Réutiliser le modèle pour l'assurance, le logement, l'emploi ou la location.

## 3. Facteurs

- **Attributs sensibles** (section `sensitive` de dataset.yaml) : `age`, `personal_status`, `foreign_worker`.
- **Le modèle les utilise-t-il directement ?** Oui : les trois attributs sont des variables d'entrée du modèle champion (importance SHAP globale : `age` rang 17/20, `personal_status` rang 6/20, `foreign_worker` rang 16/20).
- **Proxies** (test AUC : peut-on deviner le groupe sans la colonne ?) :
  - `age` : AUC 0.77 ; variables révélatrices : housing (0.69), personal_status (0.67), employment (0.63).
  - `personal_status` : AUC 0.71 ; variables révélatrices : age (0.64), housing (0.61), employment (0.61).
  - `foreign_worker` : AUC 0.78 ; variables révélatrices : duration (0.77), property_magnitude (0.67), purpose (0.67).
- **Facteurs d'environnement** : modèle entraîné sur des données historiques d'un seul pays ; dérive possible (suivie en production au Lab 7) ; qualité de l'encodage de `personal_status` douteuse (la documentation du jeu corrigé South German Credit signale des erreurs de codage : le sexe ne peut pas en être déduit).

## 4. Métriques

### Performance globale (jeu de test, seuil 0.3182)

| Métrique | Valeur |
|---|---|
| ROC AUC | 0.803 |
| Rappel (mauvais payeurs refusés) | 0.87 |
| Précision | 0.44 |
| F1 | 0.59 |
| Accuracy | 0.64 |
| Taux de refus | 58% |
| Coût métier | 105 |

Le modèle refuse volontairement beaucoup de demandes : un mauvais payeur accepté coûte bien plus cher qu'un bon payeur refusé.

### Performance par groupe

#### age

| Groupe | n | Défaut réel | Refus [IC 95 %] | TPR | FPR | Coût/demande |
|---|---|---|---|---|---|---|
| <25 | 39 | 49% | 69% [55% ; 83%] | 89% | 50% | 0.51 |
| >=25 | 161 | 25% | 56% [47% ; 63%] | 85% | 46% | 0.53 |

#### personal_status

| Groupe | n | Défaut réel | Refus [IC 95 %] | TPR | FPR | Coût/demande |
|---|---|---|---|---|---|---|
| female div/dep/mar | 61 | 33% | 70% [57% ; 80%] | 95% | 59% | 0.48 |
| male div/sep | 9 | 33% | 67% [33% ; 100%] | 100% | 50% | 0.33 |
| male mar/wid | 12 | 25% | 58% [25% ; 88%] | 67% | 56% | 0.83 |
| male single | 118 | 29% | 52% [42% ; 60%] | 82% | 39% | 0.53 |

#### foreign_worker

| Groupe | n | Défaut réel | Refus [IC 95 %] | TPR | FPR | Coût/demande |
|---|---|---|---|---|---|---|
| no | 6 | 17% | 33% [0% ; 84%] | 100% | 20% | 0.17 |
| yes | 194 | 30% | 59% [51% ; 66%] | 86% | 47% | 0.54 |

### Indicateurs d'équité

| Attribut | Écart de parité (refus) | Ratio d'acceptation (4/5) | Écart equalized odds | Groupe le plus refusé |
|---|---|---|---|---|
| `age` | 0.133 | 0.698 (< 0,8) | 0.042 | <25 |
| `personal_status` | 0.188 | 0.611 (< 0,8) | 0.333 | female div/dep/mar |
| `foreign_worker` | 0.259 | 0.611 (< 0,8) | 0.274 | yes |

## 5. Données d'évaluation

- **Taille** : 200 demandes (jeu de test). **Tirage** : découpage train/test stratifié et reproductible (`random_state` de dataset.yaml), versionné par DVC.
- **Effectifs par groupe** : `age` : <25 = 39, >=25 = 161 ; `personal_status` : female div/dep/mar = 61, male div/sep = 9, male mar/wid = 12, male single = 118 ; `foreign_worker` : no = 6, yes = 194.
- **Limites statistiques** : groupes de moins de 30 demandes (`personal_status` : male div/sep, male mar/wid; `foreign_worker` : no) : leurs taux sont inexploitables (intervalles de confiance très larges) ; l'absence d'écart mesuré n'est pas une preuve d'absence de discrimination.

## 6. Données d'entraînement

- **Source** : Statlog German Credit (UCI), demandes de crédit à la consommation en Allemagne. **Taille** : 800 demandes d'entraînement, 20 variables.
- **Période** : données anciennes (jeu publié en 1994, collectées bien avant) : comportements, taux et produits de crédit ont changé.
- **Licence** : CC BY 4.0 (indiquée dans `dataset.yaml`).
- **Représentativité** : une seule banque et un seul pays, classes déséquilibrées (environ 30 % de mauvais payeurs), groupes très petits pour certains attributs sensibles.
- **Qualité des attributs sensibles** : l'encodage de `personal_status` est contesté (voir section 3) ; `foreign_worker` est quasi constant (97 % de `yes`).

## 7. Analyse quantitative

**Disparités observées (au seuil de décision)** :
- `age` : groupe le plus refusé « <25 », ratio d'acceptation 0.70, écart equalized odds 0.042.
- `personal_status` : groupe le plus refusé « female div/dep/mar », ratio d'acceptation 0.61, écart equalized odds 0.333 ; groupes trop petits pour conclure.
- `foreign_worker` : groupe le plus refusé « yes », ratio d'acceptation 0.61, écart equalized odds 0.274 ; groupes trop petits pour conclure.
- Pour l'âge, les moins de 25 ans sont plus refusés, ce que le risque réel (taux de défaut plus élevé) explique en partie ; l'écart sur les bons payeurs refusés à tort (FPR) reste faible.

**Atténuations comparées** (évaluées sur le jeu de test ; `attribut` = utilisé en production) :

Attribut `age` :

| Stratégie | Coût | Δ coût | Écart de parité | Ratio d'acceptation | Écart EO | Attribut en production |
|---|---|---|---|---|---|---|
| Champion | 105 | +0.0% | 0.133 | 0.70 | 0.042 | oui |
| Sans la colonne | 111 | +5.7% | 0.154 | 0.60 | 0.094 | non |
| ThresholdOptimizer (objectif accuracy) | 248 | +136.2% | 0.040 | 0.96 | 0.037 | oui |
| ThresholdOptimizer (objectif coût) | 120 | +14.3% | 0.013 | 0.97 | 0.117 | oui |
| ExponentiatedGradient (objectif coût) | 116 | +10.5% | 0.065 | 0.83 | 0.118 | non |

Attribut `personal_status` :

| Stratégie | Coût | Δ coût | Écart de parité | Ratio d'acceptation | Écart EO | Attribut en production |
|---|---|---|---|---|---|---|
| Champion | 105 | +0.0% | 0.188 | 0.61 | 0.333 | oui |
| Sans la colonne | 119 | +13.3% | 0.172 | 0.49 | 0.389 | non |
| ThresholdOptimizer (objectif accuracy) | 154 | +46.7% | 0.199 | 0.74 | 0.529 | oui |
| ThresholdOptimizer (objectif coût) | 100 | -4.8% | 0.194 | 0.53 | 0.333 | oui |
| ExponentiatedGradient (objectif coût) | 118 | +12.4% | 0.140 | 0.64 | 0.333 | non |

Attribut `foreign_worker` :

| Stratégie | Coût | Δ coût | Écart de parité | Ratio d'acceptation | Écart EO | Attribut en production |
|---|---|---|---|---|---|---|
| Champion | 105 | +0.0% | 0.259 | 0.61 | 0.274 | oui |
| Sans la colonne | 107 | +1.9% | 0.129 | 0.74 | 0.119 | non |
| ThresholdOptimizer (objectif accuracy) | 178 | +69.5% | 0.034 | 0.96 | 0.559 | oui |
| ThresholdOptimizer (objectif coût) | 103 | -1.9% | 0.077 | 0.85 | 0.136 | oui |
| ExponentiatedGradient (objectif coût) | 110 | +4.8% | 0.144 | 0.71 | 0.141 | non |

**Lecture** : retirer la colonne ne suffit pas (des proxies la trahissent) ; ThresholdOptimizer avec son objectif par défaut fait exploser le coût ; réglé sur le coût, il corrige l'écart mais applique un seuil différent selon le groupe (traitement différencié explicite) ; ExponentiatedGradient n'utilise pas l'attribut en production mais ses décisions sont randomisées et ses garanties fragiles sur de petits groupes. Il n'existe pas d'atténuation gratuite.

**Décision** : aucune atténuation n'est déployée dans ce prototype. Recommandation : ré-entraînement sous contrainte (in-processing) validé sur davantage de données, avec accord juridique sur le choix de la contrainte.

**Explicabilité (SHAP)** : `checking_status` est la variable la plus influente. `personal_status` est la 6e sur 20 : un attribut sensible pèse sur la décision. Sur le cas limite expliqué (demande 807, accordée de justesse), changer un seul attribut sensible (`age -> <25`, `personal_status` ou `foreign_worker`) suffit à faire refuser la demande : traitement différencié direct à justifier ou à corriger. Détails : `reports/explanations_local.md`.

## 8. Considérations éthiques

- **Biais historiques** : les données reflètent des décisions et un contexte social des années passées ; le modèle peut reproduire des discriminations (âge, genre supposé, nationalité).
- **Discrimination directe et indirecte** : les attributs sensibles sont des entrées directes du modèle, et des proxies (logement, emploi, durée) permettent de les retrouver même sans la colonne.
- **Coût social des erreurs** : un bon payeur refusé à tort perd l'accès au crédit (FPR de 39 % à 59 % selon les groupes) ; un mauvais payeur accepté peut s'endetter. Le coût métier ne mesure que le coût pour la banque.
- **Transparence** : le demandeur a droit à une explication compréhensible de la décision (RGPD art. 22 et 15 ; CJUE C-634/21 SCHUFA et C-203/22) ; les explications SHAP en sont le brouillon, pas la forme finale.

## 9. Mises en garde et recommandations

- Ne pas utiliser ce modèle sur de vraies demandes ; les groupes petits (`personal_status`, `foreign_worker`) rendent l'équité non démontrable.
- Avant tout usage réel : AIPD (RGPD art. 35), analyse d'impact sur les droits fondamentaux (AI Act art. 27), supervision humaine effective, voie de recours, données récentes et représentatives, audit d'équité récurrent et alerte en production.
- Revalider le modèle à chaque nouveau champion (seuil, équité, explications) ; surveiller la dérive des données (Lab 7).

## 10. Sécurité de la chaîne

- **Image** : scan Trivy de l'image de base (`reports/trivy_critical.txt`) : 63 CVE HIGH/CRITICAL ; image durcie distroless (Python 3.12, utilisateur non-root 65532, sans shell, `reports/trivy_distroless.txt`) : 20 CVE HIGH, aucune CRITICAL, restantes en majorité sans correctif publié.
- **Modèle** : ModelScan détecte le pickle piégé (code retour 1, `posix.system`) ; ONNX non exécutable (code 3, non lu) ; le modèle skops du Registry ne demande que le type `numpy.dtype` (`get_untrusted_types`). Règle : ONNX en production, jamais de pickle de source non maîtrisée.
- **Accès** : ServiceAccount minimal `scoring-sa` sans jeton monté (`k8s/rbac-scoring.yaml`, déployé via Git).
- **Secrets** : identifiants S3 synchronisés par External Secrets Operator, aucune valeur dans Git (`k8s/mlflow-creds-source.yaml`).

## 11. Cadre réglementaire

- **AI Act (règlement (UE) 2024/1689)** : un scoring de crédit de personnes physiques est un système à **haut risque** (annexe III, point 5 b). En usage pédagogique, aucune obligation ; déployé pour de vraies décisions, il serait soumis aux exigences des articles 9 à 15 (gestion des risques, données, documentation, journaux, transparence, contrôle humain, exactitude et cybersécurité). Échéance applicable : 2 décembre 2027 après le report du « Digital Omnibus » (à vérifier à la source).
- **RGPD** : article 22 (décision automatisée, intervention humaine, contestation), articles 13 à 15 (information et explication), article 35 (AIPD). Directive (UE) 2023/2225 sur le crédit aux consommateurs (droit à une intervention humaine).
- **Détail et preuves** : `reports/compliance-ai-act.md`.

