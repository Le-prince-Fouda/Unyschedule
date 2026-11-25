# Unyschedule

Unyschedule est une application web de gestion des emplois du temps universitaires. Elle centralise les informations du pôle académique — enseignants, salles, départements, spécialités, niveaux et unités d’enseignement — afin de faciliter la création, la consultation et l’administration des plannings.

Le projet a été conçu pour remplacer une planification manuelle longue et sujette aux incohérences par un système plus rapide, structuré et accessible. À terme, il doit notamment empêcher qu’un enseignant ou une salle soit affecté à deux cours simultanés.

## Sommaire

- [Objectifs](#objectifs)
- [Fonctionnalités](#fonctionnalités)
- [Démo en ligne](#démo-en-ligne)
- [Captures d’écran](#captures-décran)
- [Utilisateurs et droits](#utilisateurs-et-droits)
- [Règles de gestion](#règles-de-gestion)
- [Technologies](#technologies)
- [Architecture actuelle](#architecture-actuelle)
- [Modèle métier](#modèle-métier)
- [Installation](#installation)
- [Utilisation](#utilisation)
- [Évolution vers une architecture microservices](#évolution-vers-une-architecture-microservices)
- [Feuille de route](#feuille-de-route)
- [Auteur](#auteur)

## Objectifs

- Centraliser les données nécessaires à la planification académique.
- Simplifier la création et la modification des emplois du temps.
- Rendre les plannings rapidement accessibles aux administrateurs, enseignants, délégués et étudiants.
- Prévenir les conflits liés aux salles, aux enseignants et aux créneaux horaires.
- Permettre l’export et l’impression des emplois du temps.

## Fonctionnalités

### Gestion des données académiques

- Enregistrement des enseignants, salles, départements, spécialités, niveaux et unités d’enseignement.
- Consultation des informations enregistrées.
- Modification et suppression des données par les utilisateurs autorisés.
- Association des différentes entités nécessaires à la construction d’un planning.

### Gestion des emplois du temps

- Création de plages horaires à partir des données existantes.
- Enregistrement et affichage des emplois du temps.
- Recherche et consultation complète ou partielle d’un planning.
- Modification et suppression des créneaux.
- Détection prévue des conflits de salle et d’enseignant.
- Export prévu au format PDF pour l’impression.

### Gestion des accès

- Administration des comptes et des autorisations.
- Consultation publique ou restreinte selon le rôle.
- Ajouts temporaires prévus pour les enseignants et délégués, par exemple pour réserver une salle lors d’un cours de rattrapage.

> Certaines fonctionnalités décrites ci-dessus appartiennent à la vision fonctionnelle et à la feuille de route. Leur disponibilité dépend de l’avancement de l’implémentation.

## Démo en ligne

Une version déployée de l’application est accessible à l’adresse suivante :

**[Ouvrir la démo Unyschedule](https://unyschedule-1.onrender.com)**

> L’application est hébergée sur Render. Son premier chargement peut prendre quelques instants si le service était en veille.

## Captures d’écran

Cette section présentera les principales interfaces de l’application.

### Page d’accueil

<!-- Remplacez le chemin ci-dessous par celui de votre image, puis supprimez les balises de commentaire. -->
<!-- ![Page d’accueil d’Unyschedule](docs/screenshots/home-page.png) -->

### Espace d’administration

<!-- ![Espace d’administration d’Unyschedule](docs/screenshots/admin-dashboard.png) -->

### Gestion des données académiques

<!-- ![Gestion des données académiques](docs/screenshots/academic-data.png) -->

### Consultation de l’emploi du temps

<!-- ![Consultation de l’emploi du temps](docs/screenshots/timetable.png) -->

## Utilisateurs et droits

| Rôle | Principaux droits |
| --- | --- |
| **Administrateur** | Gérer les données académiques, créer et modifier les emplois du temps, gérer les comptes spéciaux, consulter les événements et exporter les plannings. |
| **Utilisateur spécial** | Consulter les données et les plannings, exporter un emploi du temps et effectuer des ajouts temporaires autorisés. Ce rôle correspond notamment aux enseignants et aux délégués. |
| **Utilisateur** | Consulter les informations académiques, les emplois du temps et les événements, puis imprimer les documents disponibles. |

## Règles de gestion

Le système doit garantir la cohérence des emplois du temps. Les contrôles envisagés comprennent notamment :

- un enseignant ne peut pas assurer deux cours au même moment ;
- une salle ne peut pas accueillir plusieurs cours sur un même créneau ;
- une unité d’enseignement doit être associée au niveau et à l’enseignant concernés ;
- la capacité d’une salle doit être compatible avec l’effectif attendu ;
- les données saisies doivent respecter le type et les limites définis pour chaque champ ;
- les ajouts temporaires doivent expirer automatiquement à la fin de leur période de validité.

## Technologies

| Domaine | Technologie |
| --- | --- |
| Environnement serveur | Node.js |
| Backend | Express.js |
| Rendu des pages | EJS |
| Frontend | HTML, CSS, JavaScript, Bootstrap |
| Base de données | MySQL |
| Versionnement | Git et GitHub |
| Déploiement | Render |

## Architecture actuelle

La version actuelle suit une architecture web monolithique simple :

```mermaid
flowchart LR
    U[Utilisateur] --> UI[Interface EJS]
    UI --> APP[Application Express]
    APP --> DB[(Base de données MySQL)]
```

Cette organisation convient à la phase actuelle du projet : elle facilite le développement, le déploiement et la maintenance d’une application de taille limitée.

## Modèle métier

Les principales entités identifiées lors de la conception sont les suivantes :

```mermaid
erDiagram
    DEPARTEMENT ||--o{ SPECIALITE : contient
    DEPARTEMENT ||--o{ ENSEIGNANT : regroupe
    SPECIALITE ||--o{ NIVEAU : organise
    NIVEAU ||--o{ UNITE_ENSEIGNEMENT : suit
    ENSEIGNANT ||--o{ CRENEAU : assure
    UNITE_ENSEIGNEMENT ||--o{ CRENEAU : concerne
    SALLE ||--o{ CRENEAU : accueille
    JOUR ||--o{ CRENEAU : date
    HEURE ||--o{ CRENEAU : horaire
```

Un créneau relie ainsi un enseignant, une unité d’enseignement, une salle, un jour et une heure pour un niveau donné.

## Installation

### Prérequis

- [Node.js](https://nodejs.org/) et npm
- [MySQL](https://www.mysql.com/)
- Git

### Mise en place

```bash
git clone https://github.com/Le-prince-Fouda/Unyschedule.git
cd Unyschedule
npm install
```

Créez ensuite un fichier `.env` à la racine du projet et renseignez les paramètres correspondant à votre environnement :

```env
PORT=3000
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=votre_mot_de_passe
DB_NAME=unyschedule_db
```

Créez la base de données MySQL, puis importez le schéma SQL fourni par le projet s’il n’a pas encore été chargé.

### Lancement

```bash
npm start
```

L’application est ensuite accessible par défaut à l’adresse `http://localhost:3000`.

> Les noms exacts des variables d’environnement et la commande de démarrage doivent correspondre à ceux définis dans le code et dans le fichier `package.json`.

## Utilisation

1. Enregistrer les informations de l’établissement.
2. Ajouter les départements, spécialités, niveaux et salles.
3. Enregistrer les enseignants et les unités d’enseignement.
4. Relier les unités d’enseignement aux niveaux et aux enseignants concernés.
5. Créer les créneaux de l’emploi du temps.
6. Consulter, filtrer et modifier le planning selon les autorisations du compte.

## Évolution vers une architecture microservices

Une évolution plus ambitieuse du projet consiste à séparer les grandes responsabilités de l’application en services indépendants. Cette architecture devient pertinente si le nombre d’utilisateurs, le volume de requêtes ou les besoins de déploiement augmentent fortement.

```mermaid
flowchart TD
    UI[Interface utilisateur] --> AUTH[Service d’authentification]
    UI --> SCHEDULE[Service de conception des emplois du temps]
    UI --> VIEW[Service de consultation]
    AUTH --> USERS[(Base des utilisateurs)]
    SCHEDULE --> ACADEMIC[(Données académiques et plannings)]
    VIEW --> ACADEMIC
```

### Service d’identification et d’authentification

Ce service gère les comptes, les rôles et les autorisations. Sa séparation renforce la sécurité et permet de faire évoluer la gestion des utilisateurs sans modifier le moteur de planification.

### Service de conception des emplois du temps

Ce service gère les salles, enseignants, unités d’enseignement, niveaux et créneaux. Il applique les règles métier, détecte les conflits et enregistre les plannings.

### Service de consultation

Ce service prépare les vues destinées aux étudiants, enseignants et autres utilisateurs. Comme la consultation peut générer davantage de requêtes que l’administration, ce service pourrait être répliqué et mis à l’échelle indépendamment.

### Principes d’évolution

- Conserver d’abord le monolithe tant que sa simplicité reste avantageuse.
- Définir des API claires entre les domaines avant d’extraire les services.
- Séparer progressivement les données propres à chaque service.
- Ajouter un point d’entrée commun, par exemple une API Gateway, si plusieurs services deviennent accessibles au frontend.
- Mettre en place des journaux centralisés, des tests automatisés et un système de supervision avant un déploiement distribué.

## Feuille de route

- [x] Modélisation initiale des données académiques.
- [x] Mise en place de l’application web et de la base MySQL.
- [x] Interfaces de saisie et de consultation des principales données.
- [ ] Gestion complète des comptes et des rôles.
- [ ] Détection automatique de tous les conflits de planification.
- [ ] Recherche et filtrage avancés des emplois du temps.
- [ ] Ajouts temporaires avec expiration automatique.
- [ ] Export PDF et impression.
- [ ] Tests unitaires, tests d’intégration et validation des règles métier.
- [ ] Documentation d’une API.
- [ ] Étude de charge avant toute migration vers les microservices.
- [ ] Extraction progressive des services d’authentification, de planification et de consultation si les besoins le justifient.

## Auteur

**Francky Audrey Fouda Ambassa**  
Étudiant en informatique et développeur du projet Unyschedule.

## Licence

Aucune licence n’est actuellement spécifiée. Ajoutez un fichier `LICENSE` avant d’autoriser explicitement la réutilisation ou la redistribution du projet.
