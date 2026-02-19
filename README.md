<p align="center">
  <img src="./assets/img/pixelocean.png" width="100%" />
</p>

<h1 align="center">
  Pixel Océan — Agence Web
</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Statut-En%20cours%20de%20développement-orange" />
  <img src="https://img.shields.io/badge/Version-1.0-blue" />
  <img src="https://img.shields.io/badge/Astro-5.14.1-FF5F00?logo=astro" />
  <img src="https://img.shields.io/badge/JavaScript-ES6-yellow?logo=javascript" />
</p>

## Présentation du projet
Ce projet a pour objectif de réaliser notre agence web nomée **"Pixel Océan"**.


### Objectifs
- Concevoir et développer un **site vitrine professionnel** pour présenter notre agence.
- Mettre en pratique les compétences acquises en **développement web** et **gestion de projet**.
- Appliquer une **organisation structurée avec GitLab** (issues, branches, merge requests, Kanban).

### Finalité
La finalité du projet est de **déployer le site vitrine de notre Agence Web Pixel Océan**, afin de présenter notre identité, nos services et notre savoir-faire.


## Présentation de l’agence

**Pixel Ocean** est une agence de communication spécialisée dans le développement web.
Notre force : allier créativité visuelle et expertise technique pour concevoir des sites et applications performants, esthétiques et pérennes.
Nous nous positionnons comme un partenaire stratégique et technique pour accompagner nos clients dans leur transformation digitale.

## Présentation de l'équipe

Projet réalisé par **Pixel Océan**  
Licence Professionnelle Métiers de l’Informatique – Applications Web

- Sylvain ARD  
- Gabriel MARICHAL  
- Eliaz TALMITTE  
- Thomas CROUAN  

## Objectifs Fonctionnels

- Présentation des services offerts  
- Galerie de projets réalisés  
- Section équipe avec présentation des membres  
- Formulaire de contact  
- Navigation fluide et responsive  
- Animations interactives  

## Structure du Projet

```text
pixelocean-agence/
├── public/              # Assets statiques
│   └── favicon.svg     # Icône du site
├── src/
│   ├── animations/     # Scripts d'animation JavaScript
│   │   ├── hero.js
│   │   ├── services.js
│   │   ├── projects.js
│   │   └── team.js
│   ├── components/     # Composants Astro réutilisables
│   │   ├── Header.astro
│   │   ├── Hero.astro
│   │   ├── Services.astro
│   │   ├── Projects.astro
│   │   ├── Team.astro
│   │   ├── Contact.astro
│   │   └── Footer.astro
│   ├── css/           # Fichiers CSS compilés
│   │   └── reset.css
│   └── pages/         # Pages du site
│       └── index.astro
├── astro.config.mjs   # Configuration Astro
├── tsconfig.json      # Configuration TypeScript
├── package.json       # Dépendances et scripts
└── README.md
```

## 🚀 Sections du Site

Le site est composé des sections suivantes :

- **Header** : Navigation principale
- **Hero** : Section d'accueil avec présentation principale
- **Services** : Présentation des services offerts
- **Projects** : Galerie de projets réalisés
- **Team** : Présentation de l'équipe
- **Contact** : Formulaire de contact
- **Footer** : Pied de page avec informations complémentaires


## 🛠️ Technologies Utilisées

- **Astro 5.14.1** : Framework web statique moderne
- **JavaScript** : Animations et interactions
- **ESLint** : Linter pour la qualité du code (configuration Airbnb)

  ### Normes & conventions
    - **BEM** (Block Element Modifier) pour la structure HTML et CSS
    - **ESLint** (déjà intégré à Vite) pour la qualité du code
    - **Indentation :** 2 espaces
    - **Sauts de ligne :** LF (Line Feed)


