# Rapport — Lab 6 : CI/CD/CT de bout en bout

Binôme : Montassar Gharbi et Aziz Lejmi · Fork : `montassar2002/mlops-cours-2026` ·
Dataset : `german-credit` · Image en prod à la fin du lab :
`ghcr.io/montassar2002/mlops-cours-2026/scoring-api:2.1.11` · `@champion` : v12

## 1. Architecture

```text
 Développeur ──push──> GitHub (main) ──déclenche──> GitHub Actions
                                                      │ test, build, smoke test
                                                      ├──push image──> GHCR (scoring-api:2.1.N)
                                                      └──push commit (bot)──> Git : overlay staging (newTag)

 Argo CD ──tire (poll 3 min)──> Git (overlays staging et prod) ──applique──> KServe (staging, prod)
 KServe ──tire l'image──> GHCR

 Evidently (trigger_ct detect) ──push POST /drift + jeton──> Webhook CT (port 8095)
 Webhook CT ──push le run──> KFP (pipeline ct-pipeline)
 KFP ──tire les données (runs:/…)──> MLflow ; KFP ──push le modèle + alias──> MLflow Registry
 Webhook CT ──tire l'état du run──> KFP ──> si PROMUE : export ONNX, push commit sur Git
 Webhook CT ──tire l'état de la CI──> GitHub Actions, puis vérifie staging, canary 10 %, promotion 100 %
 (chaque décision en prod = un commit sur k8s/overlays/prod, appliqué ensuite par Argo CD)
```

Qui pousse : le développeur et le webhook poussent dans Git, la CI pousse l'image et le commit
de staging, Evidently pousse l'événement de dérive au webhook, KFP pousse le modèle dans MLflow.
Qui tire : Argo CD tire Git, KServe tire GHCR, KFP tire les données de MLflow, le webhook
interroge KFP et GitHub Actions.

## 2. Temps du cycle

Démo de l'étape 9, le 21/12/2026 (horodatages : `git log --format='%ci %an | %s'`, nom du
run KFP `ct-evidently-drift-20261221-212754`, `curl localhost:8095/runs`).

| Étape | Début | Fin | Durée |
|---|---|---|---|
| Dérive détectée → run KFP lancé | 21:27 | 21:27:54 | moins d'1 min |
| Pipeline CT (ingest → gate) + export | 21:27:54 | 21:32:03 | 4 min 10 |
| Commit du modèle → image publiée (CI) | 21:32:03 | 21:34:16 | 2 min 13 |
| Image publiée → staging servi (Argo CD) | 21:34:16 | 21:37:19 | 3 min |
| Canary 10 % → promotion 100 % | 21:37:19 | 21:40:39 | 3 min 20 |
| **Cycle complet** | 21:27:54 | 21:40:39 | **12 min 45** |

Étape dominante : le pipeline CT (environ 4 min, démarrage de 7 pods KFP) suivi de la
synchronisation de staging (Argo CD interroge Git toutes les 3 minutes, et la révision KServe
démarre depuis zéro). Pour raccourcir : un webhook GitHub vers Argo CD au lieu du poll, des
images déjà présentes sur les nœuds, un cache KFP sur les étapes de données, un canary avec
`minReplicas` supérieur à 0.

## 3. Gates et décisions

- Contrat de données (`validate-data`) : un premier essai avec une dérive de facteur 2
  (`simulate --factor 2`) a été bloqué : 2 vérifications échouées sur 67
  (`expect_column_values_to_be_between` sur `duration` et `age`). Le run `ebb52bfe…` est
  `FAILED` : aucun entraînement, aucun déploiement. Le contrat a joué son rôle de garde-fou.
  Le cycle a été refait avec un facteur de 1.5, qui respecte les bornes.
- Gate de promotion (KFP, `promotion-gate`), run `70642004…` :

| Modèle | roc_auc | coût métier | Décision |
|---|---|---|---|
| challenger v12 | 0.8094 | 108 | promu (`promotion: passed`) |
| champion v11 | 0.8094 | 108 | `previous_champion` de la v12 |

  Les métriques sont identiques parce que v11 et v12 sont entraînés sur des données de même
  nature (dérive de facteur 1.5) : l'égalité ne dégrade ni la métrique ni le coût, donc la
  gate promeut. Lors du premier cycle (run `16c68f17…`), la v11 avait remplacé la v10.
- Canary : 10 % du trafic vers la nouvelle révision (commit `gitops(prod): canary 10% 2.1.11`
  à 21:37:19), analyse naïve (50 prédictions sur la nouvelle révision, aucune erreur
  tolérée), puis promotion à 100 % (commit `gitops(prod): promote 100% 2.1.11` à 21:40:39).
  Lors de l'étape 8 faite à la main, la répartition mesurée sur 200 requêtes était de 177
  réponses en `2.0.0` et 23 en `2.1.10`, puis 200 sur 200 en `2.1.10` après promotion.

## 4. Points d'attention

- Sécurité du webhook : jeton `CT_WEBHOOK_TOKEN` (Bearer) dans `.env`, fichier ignoré par Git ;
  un POST sans jeton reçoit `jeton absent ou invalide`. Le webhook écoute en local
  (`127.0.0.1:8095`) : il ne faut pas l'exposer sur Internet sans TLS ni limitation de débit.
- Gate humaine ou automatique : en mode automatique, le webhook pousse directement sur `main`
  après la gate. `CT_AUTO_RELEASE=0` arrête le cycle au Registry et laisse un humain décider.
  Un délai minimal entre deux ré-entraînements limite les déclenchements répétés.
- Retour arrière : `gitops canary 0 --push` (trafic) et `gitops rollback --push` (trafic et
  alias `@champion`). Rien n'a été annulé pendant ce lab : la promotion a été décidée.
- Secrets : jeton du webhook dans `.env` (non versionné), `GITHUB_TOKEN` fourni par GitHub
  Actions ; aucun secret dans Git (contrôle par `git ls-files`). Le dépôt et le package GHCR
  ont été rendus publics pour qu'Argo CD et le cluster tirent sans identifiants.
- Organisation du binôme : les PR #16 à #18 ont été fusionnées avant relecture (partenaire
  en déplacement) ; Aziz les relit a posteriori, comme noté dans `docs/journal.md`.

## 5. Différences avec la prod

- Secrets managés (External Secrets, Vault) au lieu de `.env`, et un dépôt privé avec un jeton
  de lecture limité pour Argo CD et un `imagePullSecret`.
- Un bot dans le cluster avec un jeton à droits minimaux, plutôt que le poste d'un développeur
  qui pousse directement sur `main` ; des PR relues, des environnements séparés, de l'audit.
- Une analyse du canary basée sur de vraies métriques (erreurs, latence, distribution des
  scores) comparées à la révision précédente, ce que fera le Lab 7.
- Des données réellement récentes et étiquetées pour le ré-entraînement (ici, une dérive
  simulée par multiplication de variables), des métriques métier suivies en continu, de la
  reprise après sinistre et une haute disponibilité (un seul cluster local ici).

## 6. Captures d'écran

![Argo CD : Applications Synced et Healthy](captures/argocd-synced.png)

![Run CT réussi dans KFP](captures/kfp-run-ct.png)

![Onglet Actions : run CI vert](captures/actions-ci.png)

![Canary : kubectl get isvc -n scoring](captures/canary-isvc.png)
