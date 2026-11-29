# Rapport — Lab 4 : packaging du modèle

Binôme : Montassar Gharbi et Aziz Lejmi · Dataset : german-credit (`name` de dataset.yaml) · Modèle : `scoring-model` v10

## 1. Comparatif des tailles

| Image | Taille | CVE HIGH + CRITICAL |
|---|---|---|
| `scoring-api:naive` | 2,21 Go | 197 (194 HIGH, 3 CRITICAL) |
| `scoring-api:optimized` | 429 Mo | 54 (54 HIGH, 0 CRITICAL) |
| `scoring-api:bentoml` | 1,41 Go | 97 (97 HIGH, 0 CRITICAL) |

L'image optimisée est environ 5 fois plus petite que la baseline et 3 fois plus petite que celle de BentoML. Elle compte 87 paquets Debian, contre 469 pour la baseline et 180 pour BentoML.

## 2. Comparatif des latences

Mesures de `reports/benchmark.md` : 1000 appels par backend après 10 appels de chauffe, sur la machine de développement (WSL2).

| Backend | P50 (ms) | P95 (ms) | P99 (ms) |
|---|---|---|---|
| sklearn_pipeline | 5,075 | 9,989 | 17,563 |
| onnx_python | 0,097 | 0,256 | 0,513 |
| onnx_batch_100 | 0,453 | 1,115 | 2,692 |

En prédiction unitaire, ONNX Runtime est 52 fois plus rapide que le pipeline scikit-learn (P50). Un lot de 100 lignes coûte 0,453 ms, soit environ 0,005 ms par ligne.

## 3. Interprétation

- **Pourquoi l'image optimisée est-elle plus petite ?** (1) La base est `python:3.12-slim` et non `python:3.12` : 87 paquets Debian au lieu de 469, sans compilateurs ni outils inutiles. (2) Le build est multi-stage : les dépendances sont installées dans un stage `builder` et seul le dossier `/deps` est copié dans l'image finale, sans cache pip. (3) Le nettoyage des paquets (`--no-compile`, suppression des dossiers `tests` et `__pycache__`) a fait passer `/deps` de 264 Mo à 183 Mo, et l'image de 535 Mo à 429 Mo. (4) L'image n'embarque ni MLflow, ni scikit-learn, ni skl2onnx : elle ne fait qu'exécuter le graphe ONNX avec FastAPI, ONNX Runtime, NumPy et pandas. (5) Une liste blanche `.dockerignore` envoie un contexte de 758 octets et empêche toute fuite (`.git`, `data/`, `.env`), alors que `COPY . /app` de la baseline copie tout le dépôt, `.env` compris, et fait tourner le serveur en root. L'image BentoML (1,41 Go) embarque BentoML, scikit-learn et SciPy.
- **Pourquoi ONNX est-il plus rapide que scikit-learn ?** En prédiction unitaire, le temps de scikit-learn est dominé par un surcoût fixe en Python : validation du DataFrame, sélection des colonnes par leur nom, un appel Python par transformateur du pipeline (imputation, standardisation, encodage). ONNX Runtime exécute un graphe déjà compilé et optimisé, avec des tableaux NumPy sans DataFrame. Les prédictions restent équivalentes : écart maximal de 8,7·10⁻⁸ sur les probabilités du jeu de test et 100 % de décisions identiques au seuil.
- **Que montrent les scans Trivy et ModelScan ?** Trivy : moins de paquets signifie moins de vulnérabilités. L'image slim compte 54 CVE HIGH et aucune CRITICAL, contre 197 (dont 3 CRITICAL) pour la baseline. ModelScan : le modèle ONNX est déclaré « No issues found », mais le fichier est en réalité ignoré (« skipped ») : ModelScan ne lit pas ONNX, qui est sûr par construction (graphe protobuf sans code). Sur un pickle piégé, il détecte bien `os.system` (CRITICAL, opérateur `system` du module `posix`), ce qui montre le danger du pickle. Le modèle du Registry MLflow est au format skops : seul le type `numpy.dtype` y est demandé, un type inoffensif déjà autorisé au Lab 1. Limite constatée : ModelScan 0.8.8 est incompatible avec NumPy 2.5 pour les fichiers `.npy` (erreur `numpy.lib.format._check_version`) : ces fichiers n'ont pas pu être analysés.

## 4. Choix recommandé

Pour ce cas d'usage (scoring de crédit, prédictions unitaires), on retient l'image **`scoring-api:optimized`** (FastAPI + ONNX Runtime) : elle est la plus petite (429 Mo), la plus rapide (P50 de 0,097 ms contre 5,075 ms), la moins vulnérable (54 CVE HIGH, aucune CRITICAL) et la plus sûre : utilisateur non-root (UID 10001), `HEALTHCHECK`, modèle sans code exécutable (ONNX), schéma d'entrée généré depuis `dataset.yaml` avec erreur 422 sur requête invalide. Le modèle est figé dans l'image : un tag désigne toujours le même modèle, et les labels la relient à `scoring-model` v10 du Registry MLflow, ce qui simplifie le rollback. La variante BentoML est plus rapide à mettre en place, mais elle est 3 fois plus lourde, exécute le pipeline scikit-learn (pickle écrit avec joblib) et renvoie 400 au lieu de 422 sur une requête invalide. Contrepartie du choix ONNX : il faut convertir le modèle et vérifier l'équivalence (`verify_onnx.py`) à chaque nouveau modèle.

## 5. Pistes d'amélioration

- Quantization INT8 du modèle ONNX pour réduire encore la latence et la taille (à valider sur les métriques).
- Image distroless ou minimale, pour supprimer le reste des paquets Debian et les CVE associées.
- Retirer `pandas` (75 Mo) de l'image si le code de serving n'en a plus besoin.
- Reconstruire régulièrement sur une base à jour, et ajouter un gate Trivy en CI qui échoue sur toute CVE CRITICAL.
- Signer l'image (cosign) et produire un SBOM ; référencer l'image de base par son digest.
- Précharger le modèle via un Init Container pour accélérer le démarrage des pods lors de l'autoscaling.
