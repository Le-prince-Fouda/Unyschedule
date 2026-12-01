# Unyschedule

Unyschedule is a web application for managing university timetables. It centralizes academic data—including lecturers, rooms, departments, specializations, academic levels, and course units—to simplify timetable creation, consultation, and administration.

The project was designed to replace a lengthy, error-prone manual scheduling process with a faster, structured, and accessible system. Ultimately, it should prevent situations such as assigning a lecturer or room to two classes at the same time.

## Table of Contents

- [Objectives](#objectives)
- [Features](#features)
- [Live Demo](#live-demo)
- [Screenshots](#screenshots)
- [Users and Permissions](#users-and-permissions)
- [Business Rules](#business-rules)
- [Technologies](#technologies)
- [Current Architecture](#current-architecture)
- [Domain Model](#domain-model)
- [Installation](#installation)
- [Usage](#usage)
- [Evolution Toward a Microservices Architecture](#evolution-toward-a-microservices-architecture)
- [Roadmap](#roadmap)
- [Author](#author)

## Objectives

- Centralize the data required for academic scheduling.
- Simplify timetable creation and modification.
- Make schedules quickly accessible to administrators, lecturers, class representatives, and students.
- Prevent conflicts involving rooms, lecturers, and time slots.
- Allow timetables to be exported and printed.

## Features

### Academic Data Management

- Registration of lecturers, rooms, departments, specializations, academic levels, and course units.
- Consultation of stored information.
- Modification and deletion of data by authorized users.
- Association of the different entities required to build a timetable.

### Timetable Management

- Creation of time slots from existing data.
- Storage and display of timetables.
- Search and full or partial consultation of a timetable.
- Modification and deletion of time slots.
- Planned detection of room and lecturer conflicts.
- Planned PDF export for printing.

### Access Management

- Administration of accounts and permissions.
- Public or restricted access according to the user's role.
- Planned temporary additions by lecturers and class representatives, for example to reserve a room for a make-up class.

> Some features described above belong to the functional vision and roadmap. Their availability depends on the progress of the implementation.

## Live Demo

A deployed version of the application is available at the following address:

**[Open the Unyschedule live demo](https://unyschedule-1.onrender.com)**

> The application is hosted on Render. The first load may take a few moments if the service was inactive.

## Screenshots

This section will showcase the application's main interfaces.

### Home Page

<!-- Replace the path below with the path to your image, then remove the comment tags. -->
<!-- ![Unyschedule home page](docs/screenshots/home-page.png) -->

### Admin Dashboard

<!-- ![Unyschedule admin dashboard](docs/screenshots/admin-dashboard.png) -->

### Academic Data Management

<!-- ![Academic data management](docs/screenshots/academic-data.png) -->

### Timetable View

<!-- ![Timetable view](docs/screenshots/timetable.png) -->

## Users and Permissions

| Role | Main Permissions |
| --- | --- |
| **Administrator** | Manage academic data, create and modify timetables, manage special accounts, consult events, and export schedules. |
| **Special user** | Consult data and schedules, export a timetable, and make authorized temporary additions. This role is intended primarily for lecturers and class representatives. |
| **User** | Consult academic information, timetables, and events, and print available documents. |

## Business Rules

The system must ensure that timetables remain consistent. The planned checks include the following:

- A lecturer cannot teach two classes at the same time.
- A room cannot host multiple classes during the same time slot.
- A course unit must be associated with the relevant academic level and lecturer.
- A room's capacity must be compatible with the expected number of students.
- Submitted data must comply with the type and limits defined for each field.
- Temporary additions must expire automatically at the end of their validity period.

## Technologies

| Area | Technology |
| --- | --- |
| Server runtime | Node.js |
| Backend | Express.js |
| Page rendering | EJS |
| Frontend | HTML, CSS, JavaScript, Bootstrap |
| Database | MySQL |
| Version control | Git and GitHub |
| Deployment | Render |

## Current Architecture

The current version follows a simple monolithic web architecture:

```mermaid
flowchart LR
    U[User] --> UI[EJS Interface]
    UI --> APP[Express Application]
    APP --> DB[(MySQL Database)]
```

This organization is appropriate for the project's current phase because it simplifies the development, deployment, and maintenance of a limited-scale application.

## Domain Model

The main entities identified during the design phase are shown below:

```mermaid
erDiagram
    DEPARTMENT ||--o{ SPECIALIZATION : contains
    DEPARTMENT ||--o{ LECTURER : groups
    SPECIALIZATION ||--o{ ACADEMIC_LEVEL : organizes
    ACADEMIC_LEVEL ||--o{ COURSE_UNIT : follows
    LECTURER ||--o{ TIME_SLOT : teaches
    COURSE_UNIT ||--o{ TIME_SLOT : concerns
    ROOM ||--o{ TIME_SLOT : hosts
    DAY ||--o{ TIME_SLOT : schedules
    TIME ||--o{ TIME_SLOT : defines
```

A time slot therefore connects a lecturer, a course unit, a room, a day, and a time for a given academic level.

## Installation

### Prerequisites

- [Node.js](https://nodejs.org/) and npm
- [MySQL](https://www.mysql.com/)
- Git

### Setup

```bash
git clone https://github.com/Le-prince-Fouda/Unyschedule.git
cd Unyschedule
npm install
```

Next, create a `.env` file in the project's root directory and enter the settings for your environment:

```env
PORT=3000
DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=unyschedule_db
```

Create the MySQL database, then import the SQL schema provided by the project if it has not yet been loaded.

### Running the Application

```bash
npm start
```

By default, the application is then available at `http://localhost:3000`.

> The exact environment variable names and startup command must match those defined in the source code and the `package.json` file.

## Usage

1. Register the institution's information.
2. Add departments, specializations, academic levels, and rooms.
3. Register lecturers and course units.
4. Link course units to the relevant academic levels and lecturers.
5. Create the timetable's time slots.
6. Consult, filter, and modify the schedule according to the account's permissions.

## Evolution Toward a Microservices Architecture

A more ambitious evolution of the project would separate the application's main responsibilities into independent services. This architecture would become relevant if the number of users, request volume, or deployment requirements increased significantly.

```mermaid
flowchart TD
    UI[User Interface] --> AUTH[Authentication Service]
    UI --> SCHEDULE[Timetable Design Service]
    UI --> VIEW[Consultation Service]
    AUTH --> USERS[(User Database)]
    SCHEDULE --> ACADEMIC[(Academic and Timetable Data)]
    VIEW --> ACADEMIC
```

### Identity and Authentication Service

This service manages accounts, roles, and permissions. Separating it strengthens security and allows user management to evolve without changing the scheduling engine.

### Timetable Design Service

This service manages rooms, lecturers, course units, academic levels, and time slots. It applies business rules, detects conflicts, and stores timetables.

### Consultation Service

This service prepares the views intended for students, lecturers, and other users. Because consultation may generate more requests than administration, this service could be replicated and scaled independently.

### Evolution Principles

- Keep the monolith while its simplicity remains advantageous.
- Define clear APIs between domains before extracting services.
- Gradually separate the data owned by each service.
- Add a shared entry point, such as an API Gateway, if the frontend needs to access several services.
- Introduce centralized logging, automated tests, and monitoring before adopting a distributed deployment.

## Roadmap

- [x] Initial modeling of academic data.
- [x] Web application and MySQL database setup.
- [x] Interfaces for entering and consulting the main data.
- [ ] Complete account and role management.
- [ ] Automatic detection of all scheduling conflicts.
- [ ] Advanced timetable search and filtering.
- [ ] Temporary additions with automatic expiration.
- [ ] PDF export and printing.
- [ ] Unit tests, integration tests, and business-rule validation.
- [ ] API documentation.
- [ ] Load testing before any migration to microservices.
- [ ] Gradual extraction of authentication, scheduling, and consultation services if justified by the project's needs.

## Author

**Francky Audrey Fouda Ambassa**  
Computer science student and developer of the Unyschedule project.

## License

No license is currently specified. Add a `LICENSE` file before explicitly permitting the reuse or redistribution of the project.
