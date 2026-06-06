# Authen Django

## Projet

`Authen Django` est une application Django d'authentification conçue pour apprendre et démontrer une architecture simple, complète et professionnelle. Le projet couvre l'ensemble du flux utilisateur : inscription, connexion, déconnexion, pages protégées et interface responsive.

## Fonctionnalités principales

- Inscription personnalisée avec confirmation de mot de passe
- Connexion et déconnexion utilisateur
- Pages protégées accessibles uniquement aux utilisateurs authentifiés
- Redirection automatique vers la page de login depuis la racine `/`
- Interface moderne avec styles professionnels
- Gestion simple et maintenable des templates et des routes

## Structure du projet

- `authProject/` — configuration du projet Django
  - `settings.py` — paramètres du projet, apps installées, statiques et authentification
  - `urls.py` — routes globales et redirection racine
- `authApp/` — application d'authentification
  - `views.py` — logique de login, register, logout, home et accès protégé
  - `forms.py` — formulaire d'enregistrement personnalisé avec validation
  - `urls.py` — routes de l'application
  - `templates/` — pages HTML de l'interface
- `static/styles/styles.css` — styles CSS globaux pour une expérience utilisateur soignée
- `db.sqlite3` — base de données SQLite intégrée pour le développement
- `manage.py` — utilitaire Django

## Prérequis

- Python 3.11+ recommandé
- Django installé dans un environnement virtuel

## Installation

```bash
cd c:\Users\exhorte\Documents\project-train\django\courses\course7-authentification
python -m venv .venv
.venv\Scripts\activate
pip install django
python manage.py migrate
python manage.py runserver
```

Ensuite, ouvrez le navigateur à : `http://127.0.0.1:8000/`

## Utilisation

- `http://127.0.0.1:8000/account/login/` — page de connexion
- `http://127.0.0.1:8000/account/register/` — page d'inscription
- `http://127.0.0.1:8000/account/protected/` — page protégée par connexion
- `http://127.0.0.1:8000/` — redirige vers la page de login

## Personnalisation

- Modifier le style dans `static/styles/styles.css`
- Ajouter de nouveaux champs ou améliorer la validation dans `authApp/forms.py`
- Ajouter de nouvelles pages dans `authApp/templates/`
- Ajouter des routes de gestion utilisateur dans `authApp/urls.py`

## Bonnes pratiques

- Ne pas pousser `db.sqlite3` dans un dépôt de production
- Passer `DEBUG = False` avant déploiement
- Utiliser des variables d'environnement pour la clé secrète et les paramètres sensibles

## Déploiement GitHub

Ce projet est prêt à être versionné et déployé sur GitHub. Le dépôt distant recommandé est : `https://github.com/exhorte/authen-django.git`

## Améliorations possibles

- Ajout d'une réinitialisation de mot de passe
- Intégration des vues d'authentification Django natives (`django.contrib.auth.views`)
- Ajout de tests unitaires et fonctionnels
- Migration vers une base de données PostgreSQL ou MySQL pour production
