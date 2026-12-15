# Rapport — Lab 5 : serving avec KServe

Binôme : Aziz (partenaire à ajouter) · Dataset : `german-credit` · Modèle : `scoring-model` v10 ·
Seuil de décision servi : 0.3182

## 1. Résumé

Le modèle `scoring-model` (champion, version 10) est servi par une InferenceService KServe en mode
Knative, derrière la passerelle Kourier (NodePort 30080, routage par en-tête `Host`). L'image est
l'API FastAPI + ONNX Runtime du Lab 4 (`localhost:5001/scoring-api`). L'autoscaler de Knative (KPA)
pilote le nombre de pods sur le débit (200 requêtes/s par pod visées), de 1 à 5 pods (de 0 à 5 à
l'étape 5). À la fin du lab, la version 2.0.0 de l'image (route `/version` ajoutée, même modèle
et même seuil) sert 100 % du trafic, révision `scoring-model-predictor-00003`, après un canary 90/10.

## 2. Benchmark de latence

Sortie de `uv run python serving/locust_report.py` (requêtes `/predict` seulement, un seul
processus Locust, les trois runs ayant tourné sur la révision 00002, avant le canary) :

| Run | Requêtes | RPS | P50 (ms) | P95 (ms) | P99 (ms) | Erreurs (%) |
|---|---|---|---|---|---|---|
| run_100 | 52959 | 431.0 | 12 | 49 | 110 | 0.00 |
| run_500 | 149672 | 792.9 | 290 | 510 | 680 | 0.00 |
| run_1000 | 126722 | 668.5 | 890 | 1500 | 2300 | 0.01 |

Point de saturation : le débit maximal mesuré est d'environ 800 requêtes/s, atteint avec 500
utilisateurs. À 1000 utilisateurs le débit baisse (668 req/s) alors que le P99 est multiplié par
3,4 (680 ms → 2300 ms) et que 12 erreurs 502 apparaissent (0,01 %). Au-delà de 500 utilisateurs,
ajouter de la charge ne fait donc qu'allonger les files d'attente. Locust a signalé un CPU
supérieur à 90 % pendant les runs 500 et 1000 : une partie de la dégradation vient peut-être du
générateur de charge et du PC, qui héberge aussi tout le cluster. Les valeurs sont donc un ordre
de grandeur, pas la capacité maximale du service.

## 3. Scale-up observé

Mesures des runs 500 et 1000 : nouvelles exécutions de 2 min avec un enregistreur (nombre de pods
et CPU toutes les 5 s, fichiers `reports/m5/scale_500.log` et `scale_1000.log`), faites avec la
configuration du canary (min 1 pod, révision 00003). Le run 100 n'a été observé qu'au tableau de
bord de `monitor.sh`. Le CPU est la somme des conteneurs `kserve-container` divisée par le nombre
de pods, pendant la charge.

| Run | Pods (max observé) | CPU moyen par pod | Temps pour atteindre ce nombre de pods |
|---|---|---|---|
| run_100 | 3 voulus (4 listés, dont 1 en arrêt) | non mesuré | non mesuré |
| run_500 | 5 (maximum) | environ 400 m (pic 490 m) | environ 20 s (4 pods en moins de 10 s) |
| run_1000 | 5 (maximum) | environ 370 m (pic 660 m) | environ 20 s |

Les pods ne touchent jamais leur limite de 1 CPU : 3,3 cœurs au pire sur 5 disponibles. Après la
fin des tests, le retour à 1 pod prend environ 1 min 40 (fenêtre de 60 s + délai de 30 s).
Le log du run 500 contient trois lignes dans le désordre (probable saut d'horloge de WSL).
Scale-to-zero : délai observé avant 0 pod : non mesuré (le canary impose 1 pod minimum) · démarrage
à froid (`curl -w`) : 5,90 s, contre 0,005 s pour l'appel suivant (service chaud).

## 4. Analyse canary

- Répartition observée sur 200 requêtes : 175 × 1.0.0 / 25 × 2.0.0 (12,5 % pour la v2).
- Le split est cohérent avec 90/10 : l'attendu est 20 requêtes en v2, avec un écart type de
  l'ordre de 4 pour un tirage à 10 % ; 25 est à environ 1,2 écart type de l'attendu.
- Décision : promotion à 100 % (`canaryTrafficPercent: 100`), après vérification que 100 requêtes
  sur 100 répondent en 2.0.0. Justification : la v2 ne change que la route `/version` et la
  lecture de la version de l'image ; le modèle (v10) et le seuil (0.3182) sont identiques.
  Limite : la décision est manuelle, nous n'avons comparé ni taux d'erreur ni latence entre les deux
  versions, et le manifest dans Git indique toujours 10 % alors que le cluster est à 100 %.

## 5. Points d'amélioration

- Mesurer la vraie capacité du service avec un générateur de charge séparé (Locust distribué ou autre
  machine) : le CPU des pods reste à 40 % de leur limite, donc augmenter `maxReplicas` n'est pas
  la première piste.
- Tester la métrique `concurrency` à la place du débit, et ajuster `scaleTarget` selon la capacité
  mesurée d'un pod.
- Essayer plusieurs workers par pod et le regroupement des demandes (batching), puisque le coût
  est dans HTTP, JSON et Python plutôt que dans l'inférence ONNX.
- Automatiser le canary (promotion décidée par des métriques, GitOps) : prévu aux Labs 6 et 7.

## 6. (Optionnel) Comparatif des serveurs et bonus batch

Non réalisé : l'étape 8 est optionnelle, et l'image Triton (environ 6 Go) est trop lourde pour une
machine de 10 Go de RAM.
