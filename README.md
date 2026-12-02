# NSB — site de création d'entreprise et de domiciliation (stage)

> Site web en PHP permettant à des porteurs de projet de créer leur entreprise en ligne et de découvrir les offres de domiciliation et de location de l'entreprise NSB.

![PHP](https://img.shields.io/badge/PHP-7-777BB4?logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-4-7952B3?logo=bootstrap&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-jQuery-F7DF1E?logo=javascript&logoColor=black)

## Contexte

Projet réalisé lors d'un **stage de BTS SIO** (avril 2019) pour la société NSB. [À COMPLÉTER : durée du stage, rôle exact et part du travail réalisée en équipe]

## Fonctionnalités

- Pages vitrines : accueil, domiciliation, location, partenaires, création d'entreprise, contact.
- **Inscription / connexion** avec mot de passe haché (bcrypt via `password_hash`), profil utilisateur, déconnexion.
- Envoi de mails (PHPMailer) pour la validation du compte et le contact.
- **Parcours de création d'entreprise** (formulaires) et téléchargement de formulaires et modèles de statuts (SASU, SARL, EURL, SCI…).
- Base de données de référence : pays, activités, secteurs d'activité, régimes fiscaux, sociétés, associés, dossiers, utilisateurs.
- Documentation de conception : diagramme d'acteurs/flux, cas d'utilisation, modèle de données (Workbench) dans le dossier `READ ME/`.

## Stack technique

PHP (pages `VUES/` + fonctions d'accès aux données), MySQL, HTML/CSS, Bootstrap 4, jQuery, PHPMailer ; environnement WampServer / Apache.

## Architecture

```
index.php            point d'entrée
VUES/                pages et menus (Header, Footer, Profil, Inscription, Menu_01/…)
Script/              FonctionBdd.php, config.php, scripts JS
BDD/                 scripts SQL (schéma, activités par domaine)
READ ME/             diagrammes (flux, cas d'utilisation, MCD)
```

## Installation et lancement (déduits du code)

1. Installer WampServer (Apache + PHP + MySQL).
2. Importer `BDD/NSBBDD.sql` dans MySQL.
3. Renseigner l'accès à la base dans `Script/FonctionBdd.php` [À COMPLÉTER : emplacement exact de la connexion].
4. Copier le projet dans le dossier web et ouvrir `http://localhost/`.

## Captures d'écran

[À COMPLÉTER : capture de l'accueil et du formulaire de création]

## Ce que ce projet m'a appris

- Concevoir un site en entreprise à partir de diagrammes (acteurs/flux, cas d'utilisation, MCD).
- Le PHP « à la main », la gestion de sessions et d'inscriptions, l'envoi de mails.
- La modélisation d'une base relationnelle de plusieurs tables.

## Pistes d'amélioration

- Requêtes préparées (PDO) partout, protection CSRF, validation des champs.
- Architecture MVC / framework (Laravel, utilisé ensuite en entreprise), gestion d'environnement.
- Retirer du dépôt les bibliothèques copiées (Bootstrap, jQuery, deux versions de PHPMailer) au profit d'un gestionnaire de dépendances, et les documents Word volumineux.
- Vérifier que le dépôt ne contient pas de documents appartenant à l'entreprise avant de le laisser public. [À COMPLÉTER : autorisation de publication]
