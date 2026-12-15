# Mini-projet DevOps – Annuaire de Contacts

## 1. Présentation du projet

Ce mini-projet a pour objectif d'automatiser le cycle de vie d'une application web en utilisant les pratiques DevOps : Build, Test, Package et Deploy.

L'application **Annuaire de Contacts** est développée en Python avec le framework Flask. Elle permet de gérer une liste de contacts contenant les informations suivantes :
- Nom
- Prénom
- Téléphone
- Email

Les données sont stockées dans un fichier CSV (`contacts.csv`).

## 2. Informations du projet

- **Université :** Université Oran 1 – Ahmed Ben Bella
- **Faculté :** FSEA – Département Informatique
- **Formation :** Master 1 Sécurité Informatique
- **Matière :** DevOps
- **Année universitaire :** 2026-2027
- **Étudiant(e) :** [GUESMI WIDAD]

## 3. Technologies utilisées

- Python
- Flask
- Pytest
- Docker
- Git et GitHub
- GitHub Actions
- GitHub Container Registry (GHCR)

## 4. Structure du projet

```text
annuaire-contacts-csv/
│
├── app.py
├── contacts.csv
├── requirements.txt
├── test_app.py
├── Dockerfile
├── .gitignore
├── data/
│   └── contacts.csv
│
└── .github/
    └── workflows/
        └── ci-cd.yml
```

## 5. Containerisation avec Docker

Un Dockerfile a été créé afin de construire une image Docker permettant d'exécuter l'application Flask sur le port 5000.

### Construction de l'image

```bash
docker build -t annuaire-contacts .
```

### Exécution du conteneur avec un volume

```bash
docker run -d -p 5000:5000 --name annuaire-container -v "${PWD}/data/contacts.csv:/app/contacts.csv" annuaire-contacts
```

L'application est accessible à l'adresse :

http://localhost:5000

Le montage du fichier CSV permet de conserver les données en dehors du conteneur.

## 6. Pipeline CI/CD avec GitHub Actions

Le pipeline est défini dans le fichier :

`.github/workflows/ci-cd.yml`

Il se déclenche automatiquement lors d'un push sur la branche principale `main`.

Le pipeline comporte trois étapes séquentielles :

### Étape 1 : Build

- Récupération du code source.
- Connexion à GitHub Container Registry.
- Construction de l'image Docker.
- Publication de l'image sur GHCR.

### Étape 2 : Test

- Installation des dépendances Python.
- Exécution automatique des tests avec Pytest.
- Vérification du bon fonctionnement de l'application.

### Étape 3 : Deploy

- Récupération de l'image Docker depuis GHCR.
- Création d'un conteneur sur le runner GitHub Actions.
- Montage d'un volume pour le fichier `contacts.csv`.
- Vérification automatique du démarrage de l'application sur le port 5000.

## 7. Registre de conteneurs

L'image Docker est publiée sur GitHub Container Registry.

**Image :**

`ghcr.io/chaimaa37/annuaire-contacts:latest`

**Lien du registre :**

https://github.com/users/chaimaa37/packages

## 8. Résultats obtenus

Le pipeline GitHub Actions a été exécuté avec succès.

Les trois étapes ont été validées :

- Build : Success
- Test : Success
- Deploy : Success

L'image Docker a également été publiée sur GitHub Container Registry.

### Captures d'écran

**Capture 1 : Succès des trois étapes du pipeline**

![GitHub Actions Pipeline](captures/pipeline.png)

**Capture 2 : Image Docker publiée sur GHCR**

![GitHub Container Registry](captures/registry.png)

## 9. Difficultés rencontrées et solutions apportées

### Problème 1 : Montage du volume Docker

Lors du premier essai, le montage de tout le dossier `/app` a masqué les fichiers de l'application dans le conteneur.

**Solution :** Monter uniquement le fichier `contacts.csv` dans le conteneur.

### Problème 2 : Configuration de Git

Le dépôt local utilisait initialement la branche `master`.

**Solution :** Renommer la branche principale en `main` pour correspondre à la configuration GitHub Actions.

### Problème 3 : Automatisation CI/CD

La configuration du pipeline nécessitait plusieurs étapes et une connexion au registre de conteneurs.

**Solution :** Utiliser GitHub Actions et le token `GITHUB_TOKEN` avec les permissions nécessaires pour publier l'image sur GHCR.

## 10. Conclusion

Ce mini-projet nous a permis de mettre en pratique les principes fondamentaux de DevOps à travers la containerisation avec Docker et l'automatisation avec GitHub Actions.

Les trois étapes du pipeline (Build, Test et Deploy) ont été exécutées avec succès, et l'image Docker a été publiée sur GitHub Container Registry.

**Lien du dépôt GitHub :**

https://github.com/chaimaa37/annuaire-contacts-csv