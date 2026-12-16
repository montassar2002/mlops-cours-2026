# ADR-0002 — Déployer une nouvelle version en canary 90/10, promue à la main

- **Statut :** proposé
- **Date :** 2026-12-16
- **Auteur(s) :** @azizlejmi12
- **Relu par :** @montassar2002
- **Périmètre :** socle (Lab 5)
- **Liens :** PR #13 (Lab 5), PR de cet ADR à indiquer

## Contexte

Le Lab 5 sert `scoring-model` avec KServe (Knative + Kourier). Il faut pouvoir publier une nouvelle version de l'image (2.0.0) sans couper le service et pouvoir revenir en arrière vite. Contraintes : un cluster local à 10 Go de RAM, pas encore de CI/CD ni de supervision par métriques (Labs 6 et 7), un modèle de crédit où un mauvais déploiement a un coût métier.

## Options envisagées

| Option | Avantages | Inconvénients |
|---|---|---|
| (a) Remplacement direct (100 % sur la nouvelle version) | Le plus simple | Aucun essai à petite échelle, retour arrière = nouveau déploiement |
| (b) Canary 90/10 (`canaryTrafficPercent: 10`), puis promotion manuelle à 100 % | Essai sur 10 % du trafic, retour arrière en une commande (`canaryTrafficPercent: 0`), géré par KServe sans outil de plus | Décision de promotion prise à la main, sans critère automatique |
| (c) Canary progressif automatisé (par paliers, selon des métriques) | Promotion et rollback sans intervention | Demande Prometheus et Argo CD (Labs 6 et 7), pas encore disponibles |

## Décision

Nous utilisons l'option (b) : l'image `scoring-api:2.0.0` reçoit 10 % du trafic (`serving/scoring-isvc-canary.yaml`), puis 100 % après vérification (`kubectl patch` sur `canaryTrafficPercent`). Mesures : sur 200 requêtes à `/metadata`, 175 réponses en 1.0.0 et 25 en 2.0.0 (12,5 % pour l'attendu de 10 % ; l'écart type d'un tirage à 10 % est d'environ 4 requêtes, donc 25 est à environ 1,2 écart type) ; après la promotion, 100 requêtes sur 100 répondent en 2.0.0. La v2 ne change que la route `/version` et la lecture de la version de l'image : le modèle (v10) et le seuil (0.3182) restent identiques, ce qui rend la promotion sans risque pour les décisions de crédit.

## Conséquences

- **Positives :** déploiement sans interruption, retour arrière immédiat, rien à installer en plus de KServe.
- **Négatives / dette acceptée :** la promotion est manuelle et le critère est faible (répartition observée et réponses correctes, sans comparer taux d'erreur ni latence entre les deux versions). Le manifest dans Git dit toujours 10 % alors que le cluster est à 100 % : l'état réel et Git divergent. Pour un vrai changement de modèle, on rouvrira cette décision et on fixera des seuils de promotion (erreurs, P95, coût métier) avec les Labs 6 et 7.
- **Vérification :** `make check-m5` (image 2.0.0 dans le registry et dans une révision, `/version` répond 2.x) et des appels répétés à `/metadata` pour contrôler la répartition.
