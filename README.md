# Overseas Mobility

A full-stack web application for managing **international student mobility** (exchange programs) at a university, built for the *Tecnologie e Applicazioni Web* course at Ca' Foscari University of Venice.

It digitalises the whole lifecycle of an exchange application — from the first request, through the Learning Agreement and the lecturer's approval, to grade recognition after the student comes back — with a separate workspace for each of the three actors involved.

**Stack:** Angular 17 · TypeScript · Node.js / Express · MongoDB / Mongoose · JWT · Docker Compose

---

## Features

**Students**
- Create an application choosing host institution, supervising lecturer, academic year and semester
- Build the exam mapping (home ↔ host modules) and upload the Learning Agreement (PDF)
- After departure, either propose a modification of the plan or complete the mobility with end date, grades and Transcript of Records
- Withdraw an application before departure

**Lecturers**
- Review the applications they supervise and accept or reject them (with an optional reason)
- Approve or reject proposed modifications to the Learning Agreement
- Convert each overseas grade into a home-university grade; entering the last missing grade recognises the Transcript of Records

**Overseas Office (admin)**
- Manage students, lecturers and host institutions
- Verify that the pre-departure phase is complete
- Close an application once grades are recognised, or cancel it at any time

## Technical highlights

- **Role-based access control** — JWT authentication with an Express middleware that restricts each API area to its role, plus route guards and an HTTP interceptor on the Angular side.
- **Ownership checks on every query** — students and lecturers can only read or modify the applications that belong to them, including file downloads.
- **Business rules enforced server-side** — a state machine governs which actions are allowed at each stage (e.g. modification and completion are mutually exclusive, a rejection is final), and the backend validates credits (≥ 12 per side, home ≤ host) and that the mobility duration matches the chosen semester.
- **Secure file handling** — PDF-only uploads with size limits and randomised file names, served only to authorised users.
- **Passwords hashed with bcrypt.**
- **One-command setup** — frontend, backend and database each run in their own container; the database is seeded with demo data on startup.

## Application workflow

```
Student creates application
        │
        ▼
Student submits start date + exam mapping + Learning Agreement
        │
        ▼
Lecturer decision ──── rejected ──▶ end (student may open a new application)
        │ accepted
        ▼
Overseas Office verifies pre-departure phase
        │
        ▼  mobility starts
   ┌────┴─────────────────────┐
   ▼                          ▼
Modification proposal      Completion (end date, grades,
(lecturer accepts/rejects)  Transcript of Records)
                              │
                              ▼
                 Lecturer converts the grades
                              │
                              ▼
                 Overseas Office closes the application
```

## Getting started

**Requirements:** Docker Desktop (or Docker Engine + Compose plugin). Ports `4200`, `3001` and `27018` must be free.

```bash
git clone https://github.com/gianmarcogandini/overseas-mobility.git
cd overseas-mobility
docker compose up --build
```

Then open:

| Service | URL |
|---|---|
| Frontend | http://localhost:4200 |
| Backend health check | http://localhost:3001/api/health |
| MongoDB | `localhost:27018` |

> The database is reset and re-seeded with demo data every time the backend starts.
> For anything beyond local testing, set a real secret: `JWT_SECRET=... docker compose up`.

### Demo accounts

On the login page choose the role first, then use one of these accounts (all data is fictional):

| Role | Username | Password |
|---|---|---|
| Overseas Office | `admin` | `admin` |
| Student | `pmoretti`, `mrossi`, `gcolombo`, `fesposito`, … | `student` |
| Lecturer | `mconti`, `gferri`, `eventuri`, `lgalli`, … | `lecturer` |

The seed contains 10 host institutions, 200 modules and a few sample applications.

## Project structure

```
backend/
  src/
    models/          Mongoose schemas (Student, Lecturer, Admin, Host, Module,
                     Application, Mapping, NewMapping)
    routes/          REST API, split by role: admin/, student/, lecturer/
    middleware/      JWT authentication, role check, PDF upload
    seed/            demo data
frontend/
  src/app/
    admin/ student/ lecturer/   pages and dashboards for each role
    services/                   API clients
    guards/ interceptors/       route protection and token injection
docker-compose.yml
```

## API overview

| Prefix | Access | Purpose |
|---|---|---|
| `/api/auth` | public | login, current user |
| `/api/student/applications` | student | create, plan, modify, complete, cancel own applications |
| `/api/lecturer/applications` | lecturer | decisions, modification review, grade conversion |
| `/api/admin/*` | admin | users, host institutions, application supervision |
| `/api/hosts`, `/api/lecturers`, `/api/modules` | any logged-in user | reference data |

## Authors

Group project developed by **Gianmarco Gandini** and **Pietro Zanasi** for the *Tecnologie e Applicazioni Web* course (Ca' Foscari University of Venice, 2025/26).
