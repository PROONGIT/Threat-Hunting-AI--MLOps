# Threat-Hunting-AI--MLOps
"Threat-Hunting-AI", IA de détection des anomalies en temps réel à partir des logs du Système d'Informations. 

MLOps - J'ai réalisé et déployé "Threat-Hunting-AI", un IA qui détecte en temps réel les anomalies dans les logs. "Threat-Hunting-AI" utilise deux modèles non supervisés de Machine Learning "Isolation Forest" et "One-Class-SVM" pour identifier les anomalies à partir des logs du Système d'Information. Les output (prédictions) de l'IA sont enregistrés en temps réels avec des id, avec une technologie permettant de consulter les prédictions à partir de leurs id. L'ingestion des données, leur prétraitement, l'entraînement des modèles, la détection des anomalies sont automatisés via service Docker. "Threat-Hunting-AI" peut être déployé sur Windows tout comme Linux. 

---

# Threat-Hunting-AI
Détection d'anomalies avec le Machine Learning - Déploiement du modèle ML

NB. Supprimer le sous-dossier "/logs
/__pycache__" ainsi que les fichiers ".env", "data/logs_dataset.csv", "data/logs_preprocessed.csv", "figures/anomaly_scores_histograms", "models/isolation_forest.joblib" et "models/one_class_svm.joblib" avant d'exécuter le projet car ces fichiers seront automatiquement générés comme étapes de l'implémentation.

````text
├📂data
  ├─logs_dataset.csv
  ├─logs_preprocessed.csv
├📂figures
  ├─anomaly_scores_histograms.png
├📂logs
  ├📂__pycache__
    ├─__init__.cpython-314.pyc
    ├─constant.cpython-314.pyc
    ├─preprocessing.cpython-314.pyc
    ├─training.cpython-314.pyc
  ├─__init__.py
  ├─constant.py
  ├─logs_generator.py
  ├─preprocessing.py
  ├─training.py
├📂models
  ├─isolation_forest.joblib
  ├─one_class_svm.joblib
├📂src
  ├📂__pycache__
    ├─__init__.cpython-314.pyc
    ├─main.cpython-314.pyc
  ├─__init__.py
  ├─logs_simulator.py
  ├─main.py
├─.env
├─.env.example
├─.gitignore
├─Dockerfile
├─README.md
├─docker-compose.yml
├─poetry.lock
├─pyproject.toml
````

---

## Création de l'environnement

### 1. Ajouter poetry aux variables d'environnement 
Rechercher "Modifier les variables d'environnement" dans le menu démarrer de Windowws et ajouter le chemin complet de poetry "%USERPROFILE%\AppData\Roaming\Python\Scripts". (Double-clic sur Path dans "Variables utilisateurs" puis "Nouveau", coller le chemin de poetry.exe et valider puis OK).

### 2. Générer poetry.lock
```bash
poetry init 
```
Renseigner l'auteur ("votre_nom"), valider tout le reste par défaut/yes.

### 3. Installer les librairies

```bash
poetry add pandas numpy matplotlib scikit-learn faker
poetry env info
```

## Générer le dataset de logs "logs_dataset.csv"

Créer les fichiers "constant.py" et "logs_generator.py" dans le dossier "logs". 
Exécuter la commande
````bash
poetry run python logs\logs_generator.py
````
OU 
````bash
poetry run python -m logs.logs_generator
````
Le fichier "logs_dataset.csv" est généré et peut être aperçu (avec Data Wrangler par exemple).

## Prétaitement des données (Features Engineering)
Créer le fichier "preprocessing.py" dans le dossier "logs". 
Exécuter la commande 
````bash
poetry run python3 logs/preprocessing.py
````
OU
````bash
poetry run python -m logs.preprocessing
````
Un fichier "logs_preprocessed.csv" est généré dans le dossier "logs".

## Entrainement et évaluation des modèles
Créer les fichiers "__init__.py" et "training.py" dans le dossier "logs".
Exécuter la commande
````bash
poetry run python3 logs/training.py
````
OU
````bash
poetry run python -m logs.training
````
Les fichiers des modèles sont générés dans "/models" et la figure des histogrammes des scores d'anomalies dans "/figures".

## Créer un API FastAPI

### 1. Installer FastAPI, uvicorn, celery et redis
````bash
poetry add fastapi uvicorn celery redis
````
### 2. Créer les fichiers "__init__.py" et "src/main.py"
Lancer uvicorn
````bash
poetry run uvicorn src.main:app --reload
````
Ouvrir "http://127.0.0.1:8000/" et "http://127.0.0.1:8000/docs" dans le navigateur (uvicorn tourne sur le port 8000 selon le code).
Configurer celery
````bash
poetry run celery -A src.main.celery_app worker --loglevel=info
````
## Simuler la détection d'anomalies en temps réel par les modèles ML
### 1. Installer requests
````bash
poetry add requests
````
### 2. Créer le fichier "src/logs_simulator.py"
Lancer la simulation
````bash
poetry run python src/logs_simulator.py
````
## Déployer la détection d'anomalies avec Docker
Mise de celery, traefik, redis, dozzle, fastapi sous service Docker.
Traefik assure le reverse-proxy pour gérer les routes et simplifier l’accès aux services.
Dozzle permet le suivi des logs en direct.
### 1. Créer le fichier "docker-compose.yml"
Renseigner si applicable image, container_name, networks, commands, labels, environment, build, context, restart, working_dir, volumes, depends_on, ports, dockerfile pour les différents services.
NB. Mentionner la version de l'image d'un service permet de maintenir stable la production afin de procéder aux mises à jour de versions avec suivi de façon plannifiée. Vérifier la disponibilité des images des services via Docker hub.
### 2. Créer le fichier "Dockerfile"
Important de spécifier une version de Python correspondant à celle dans votre environnement poetry dans pyproject.toml.
Veiller à copier tous les dossiers et fichiers du projet relatifs au bon fonctionnement des services Docker.
### 3. Lancer le Docker`
Démarrer le Docker
````bash
docker compose -f docker-compose.yml up --build
````
Arrêter le Docker
````bash
docker compose -f docker-compose.yml down
````
Cette précédente commande arrête les conteneurs et les détruit.

Lancer la simulation
````bash
poetry run python src/logs_simulator.py
````

Accéder au Swagger UI de FastAPI via "http://api.localhost/docs", "http://api.localhost"
Accéder à Dozzle via "http://dozzle.localhost/"
Dans Dozzle, cliquer sur un service affiche ses logs en temps réel.

Possible de voir les logs d'un service spécifique dans le terminal avec la commande
````bash
docker compose logs -f celery
````
---

## Short Video

---

https://github.com/user-attachments/assets/127e060e-b349-4547-a336-10369322135e

---
