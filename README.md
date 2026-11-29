<div align="center">

# 🚀 JobNova

**A full-stack job portal and application tracking platform.**

Connect job seekers and employers with role-aware workflows, JWT authentication with refresh token rotation, and persistent PostgreSQL application tracking.

![Java](https://img.shields.io/badge/Java_21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot_4.1.1-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white)
![Spring Data JPA](https://img.shields.io/badge/Spring_Data_JPA-6DB33F?style=for-the-badge&logo=spring&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Apache Maven](https://img.shields.io/badge/Apache_Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)
![React](https://img.shields.io/badge/React_19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite_7-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS_v4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)

</div>

---

## Highlights

- 🔐 **JWT + refresh token rotation** with `BCryptPasswordEncoder(12)`, `HttpOnly` refresh cookies, and reuse detection
- 👥 **Role-aware accounts** for `jobseeker` and `employer` users with ownership enforcement
- 📋 **Application lifecycle & timeline** supporting submission, status transitions, withdrawal, and per-job statistics
- 🧩 **Relational + JSONB data model** in PostgreSQL with `Application`, `Job`, and `User` JPA entities
- 🖥️ **React + Vite UI** with job seeker and employer dashboards, modals, profile views, and a market intelligence view

## Project Status

JobNova is under active development. The backend auth and application workflows are complete, and some frontend screens are built ahead of their backend endpoints.

| Area | Status |
| :--- | :--- |
| Auth (sign-up, sign-in, refresh rotation, logout) | ✅ Implemented |
| Applications API (apply, review, withdraw, stats) | ✅ Implemented |
| Role-based dashboards, modals, profile UI | ✅ Implemented (frontend) |
| Jobs API, notifications, market intelligence, AI cover letter, `/api/health` | 🚧 Frontend only, backend planned |
| Resume upload | 🚧 Returns `501 Not Implemented` until storage is added |
| Frontend ↔ backend route alignment | 🚧 In progress |

---

## Table of Contents

1. [Overview](#1-overview)
2. [Problem Statement](#2-problem-statement)
3. [Key Features](#3-key-features)
4. [Tech Stack](#4-tech-stack)
5. [System Architecture](#5-system-architecture)
6. [Project Structure](#6-project-structure)
7. [Backend](#7-backend)
8. [Frontend](#8-frontend)
9. [Data Model](#9-data-model)
10. [API Overview](#10-api-overview)
11. [Authentication & Security](#11-authentication--security)
12. [Application Workflow](#12-application-workflow)
13. [Getting Started](#13-getting-started)
14. [Configuration](#14-configuration)
15. [Running the Project](#15-running-the-project)
16. [Testing](#16-testing)
17. [Troubleshooting](#17-troubleshooting)
18. [Screenshots](#18-screenshots)
19. [Roadmap](#19-roadmap)
20. [Technical Challenges & Solutions](#20-technical-challenges--solutions)
21. [Contributing](#21-contributing)
22. [License](#22-license)
23. [Author](#23-author)

---

## 1. Overview

**JobNova** is a full-stack job portal and application tracking platform built with a **React 19 + Vite 7** frontend and a **Java 21 + Spring Boot 4.1.1 + PostgreSQL** backend.

| Part | Description |
| :--- | :--- |
| **Frontend** (`frontend/`) | React 19 + Vite 7 + Tailwind CSS v4 single-page app with `AuthContext`, `SignIn`/`SignUp`, `Homepage`, `JobSeekerDashboard`, `EmployerDashboard`, `Profile`, `MarketIntelligenceDashboard`, `NotificationPanel`, and Axios/Fetch service modules. |
| **Backend** (`jobnova-backend/`) | Spring Boot 4.1.1 REST API (`com.example.jobnova_backend`) with stateless JWT security, refresh token rotation, `RoleAuthorization`, `ApplicationService`, JPA entities (`User`, `Job`, `Application`), and `GlobalExceptionHandler`. |
| **Database & Deployment** | PostgreSQL relational + `jsonb` + `@ElementCollection` schema (`jobnova_db` default), Maven wrapper (`mvnw`), `vercel.json` configs, and root `render.yaml`. |

## 2. Problem Statement

Job seekers and hiring teams need clear role boundaries, trustworthy authentication, and reliable application state tracking without duplicate submissions or unauthorized status changes.

JobNova addresses this by:

- Enforcing **role and ownership checks** (`jobseeker` vs. `employer`, applicant vs. job owner) on application actions.
- Protecting sessions with **short-lived access JWTs (15m)** and **rotating 7-day refresh tokens** with reuse detection.
- Recording **application status timelines** and **per-job application counts** transactionally in PostgreSQL.

## 3. Key Features

| Area | What it does | Main components |
| :--- | :--- | :--- |
| **Authentication & Sessions** | Sign-up, sign-in, BCrypt(12) password hashing, 15m access JWT + 7d rotating refresh token in `HttpOnly` `jwt` cookie, reuse revocation, logout | `AuthController`, `RefreshTokenController`, `LogoutController`, `JwtService`, `PasswordConfig`, `AuthContext.jsx`, `SignIn.jsx`, `SignUp.jsx` |
| **Application Workflow** | Apply to active jobs, block duplicates, reject non-empty resume uploads (`501`), paginate/filter/sort job & seeker applications, update status/interview/feedback, withdraw, view stats | `ApplicationController`, `ApplicationService`, `Application`, `ApplicationStatusRequest`, `ApplicationCard.jsx`, `ApplicationsModal.jsx`, `JobApplicationModal.jsx` |
| **Domain Entities & Persistence** | Relational tables, `@ElementCollection` join tables, and `jsonb` fields for users, refresh tokens, jobs, skills/requirements/benefits, applications, and timelines | `User`, `Job`, `Application`, `UserRepository`, `JobRepository`, `ApplicationRepository`, `application.properties` |
| **Security & Error Handling** | Stateless filter chain, CORS (`localhost:3000`, `localhost:5173`), role guards, structured JSON error responses | `SecurityConfig`, `JwtAuthenticationFilter`, `RoleAuthorization`, `GlobalExceptionHandler` |
| **Dashboards & Auxiliary UI** | Role-switched dashboards, profile editor UI, market intelligence view (USD→INR factor `83`), notifications panel, and Axios 401 refresh-retry interceptors | `App.jsx`, `JobSeekerDashboard.jsx`, `EmployerDashboard.jsx`, `JobCard.jsx`, `PostJobModal.jsx`, `JobPostingModal.jsx`, `Profile.jsx`, `MarketIntelligenceDashboard.jsx`, `NotificationPanel.jsx`, `api.js`, `enhancedAPI.js`, `marketIntelligenceAPI.js` |

## 4. Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend** | Java `21`, Spring Boot `4.1.1` (`webmvc`, `validation`, `security`, `data-jpa`), JJWT `0.12.6`, Jackson Databind, `BCryptPasswordEncoder(12)`, Apache Maven (`mvnw`) |
| **Frontend** | React `^19.2.0`, React DOM `^19.2.0`, React Router DOM `^7.18.1`, Vite `^7.2.4`, Tailwind CSS `^4.1.18` (`@tailwindcss/vite`), Axios `^1.13.4`, React Icons `^5.7.0`, ESLint `^9.39.1` |
| **Database** | PostgreSQL (`org.postgresql.Driver`, default DB `jobnova_db`, Hibernate ORM with `ddl-auto=update`, `jsonb` and `@ElementCollection` tables) |
| **Deployment Configs** | Vercel (`vercel.json`, `frontend/vercel.json`), Render (`render.yaml`) |

## 5. System Architecture

A layered Spring Boot monolith that communicates over HTTP/JSON and multipart requests with a React + Vite frontend, backed by PostgreSQL.

```mermaid
flowchart LR
    User["User (Browser)"]

    subgraph Frontend["Frontend: React 19 + Vite 7"]
        App["App.jsx + AuthContext.jsx"]
        Views["Dashboards, Modals, Profile,<br/>MarketIntelligence, Notifications"]
        Svc["api.js | enhancedAPI.js |<br/>marketIntelligenceAPI.js"]
    end

    subgraph Backend["Backend: Spring Boot 4.1.1 (Java 21)"]
        Sec["SecurityConfig +<br/>JwtAuthenticationFilter"]
        Ctrl["AuthController | RefreshTokenController<br/>LogoutController | ApplicationController"]
        Authz["RoleAuthorization +<br/>GlobalExceptionHandler"]
        Bus["JwtService +<br/>ApplicationService (@Transactional)"]
        Repo["UserRepository | JobRepository |<br/>ApplicationRepository"]
    end

    subgraph DB["PostgreSQL"]
        PG[("users, user_refresh_tokens,<br/>jobs, job_*, applications,<br/>application_timeline")]
    end

    subgraph Unimpl["Frontend-Referenced Routes<br/>(No Java Controller Yet)"]
        Missing["/api/health, /api/jobs, /remotive-jobs,<br/>/api/market-intelligence, /api/notifications,<br/>/api/ai/cover-letter"]
    end

    User <--> App
    App <--> Views
    Views <--> Svc
    Svc -- "HTTP + Bearer JWT + HttpOnly Cookie" --> Sec
    Sec --> Ctrl
    Ctrl --> Authz
    Ctrl --> Bus
    Authz --> Bus
    Bus --> Repo
    Repo <--> PG
    Svc -. "Calls without matching Java route" .-> Missing
```

## 6. Project Structure

<details>
<summary>Click to expand</summary>

```text
JobNova/
├── .gitignore
├── README.md
├── render.yaml
├── vercel.json
├── frontend/
│   ├── .env.example
│   ├── .gitignore
│   ├── README.md
│   ├── eslint.config.js
│   ├── index.html
│   ├── package.json
│   ├── package-lock.json
│   ├── vercel.json
│   ├── vite.config.js
│   ├── public/
│   │   └── images/
│   │       └── JobNovalogo.png
│   └── src/
│       ├── App.jsx
│       ├── index.css
│       ├── main.jsx
│       ├── components/
│       │   ├── ApplicationCard.jsx
│       │   ├── ApplicationsModal.jsx
│       │   ├── BackendLoadingScreen.jsx
│       │   ├── Dashboard.jsx
│       │   ├── EmployerDashboard.jsx
│       │   ├── Footer.jsx
│       │   ├── Homepage.jsx
│       │   ├── JobApplicationModal.jsx
│       │   ├── JobCard.jsx
│       │   ├── JobPostingModal.jsx
│       │   ├── JobSeekerDashboard.jsx
│       │   ├── JobbyLogo.jsx
│       │   ├── LoadingScreen.jsx
│       │   ├── MarketIntelligenceDashboard.jsx
│       │   ├── NotificationPanel.jsx
│       │   ├── PostJobModal.jsx
│       │   ├── Profile.jsx
│       │   ├── SignIn.jsx
│       │   └── SignUp.jsx
│       └── services/
│           ├── AuthContext.jsx
│           ├── api.js
│           ├── enhancedAPI.js
│           └── marketIntelligenceAPI.js
└── jobnova-backend/
    ├── .gitattributes
    ├── .gitignore
    ├── mvnw
    ├── mvnw.cmd
    ├── pom.xml
    ├── .mvn/wrapper/maven-wrapper.properties
    └── src/
        ├── main/
        │   ├── java/com/example/jobnova_backend/
        │   │   ├── JobnovaBackendApplication.java
        │   │   ├── config/
        │   │   │   ├── PasswordConfig.java
        │   │   │   └── SecurityConfig.java
        │   │   ├── controller/
        │   │   │   ├── ApplicationController.java
        │   │   │   ├── AuthController.java
        │   │   │   ├── LogoutController.java
        │   │   │   └── RefreshTokenController.java
        │   │   ├── dto/
        │   │   │   ├── ApplicationStatusRequest.java
        │   │   │   ├── SignInRequest.java
        │   │   │   └── SignUpRequest.java
        │   │   ├── entity/
        │   │   │   ├── Application.java
        │   │   │   ├── Job.java
        │   │   │   └── User.java
        │   │   ├── exception/
        │   │   │   └── GlobalExceptionHandler.java
        │   │   ├── repository/
        │   │   │   ├── ApplicationRepository.java
        │   │   │   ├── JobRepository.java
        │   │   │   └── UserRepository.java
        │   │   ├── security/
        │   │   │   ├── JwtAuthenticationFilter.java
        │   │   │   └── RoleAuthorization.java
        │   │   └── service/
        │   │       ├── ApplicationService.java
        │   │       └── JwtService.java
        │   └── resources/
        │       └── application.properties
        └── test/
            └── java/com/example/jobnova_backend/
                └── JobnovaBackendApplicationTests.java
```

</details>

## 7. Backend

The backend (`jobnova-backend/src/main/java/com/example/jobnova_backend`) is organized into packages by architectural role.

| Package | Responsibility |
| :--- | :--- |
| `config` | `SecurityConfig` (stateless JWT chain, CORS for `localhost:3000` and `localhost:5173`, public auth/health/error routes) and `PasswordConfig` (`BCryptPasswordEncoder(12)`) |
| `security` | `JwtAuthenticationFilter` (validates Bearer access JWT, sets `User` principal and `ROLE_<ROLE>` authority) and `RoleAuthorization` (`requireAuthenticatedUser`, `requireRole`) |
| `controller` | `AuthController` (`/api/auth/signin`, `/api/auth/signup`), `RefreshTokenController` (`/api/auth/refresh`), `LogoutController` (`/api/auth/logout`), and `ApplicationController` (`/api/applications/**`) |
| `service` | `JwtService` (HMAC keys, 15m access token, 7d refresh token, token parsing) and `ApplicationService` (`@Transactional` submission, retrieval, status updates, withdrawal, stats) |
| `dto` | `SignInRequest`, `SignUpRequest`, and `ApplicationStatusRequest` with Jakarta Bean Validation constraints |
| `entity` | `User`, `Job` (with embedded `JobLocation`, `Salary`, `Experience`), and `Application` (with `Status` enum, `TimelineEntry` embeddable, `jsonb` maps, and `@Version`) |
| `repository` | `UserRepository`, `JobRepository`, and `ApplicationRepository` extending `JpaRepository<T, Long>` |
| `exception` | `GlobalExceptionHandler` (`@RestControllerAdvice` handling validation, data integrity, unreadable body, and unexpected errors) |

## 8. Frontend

| Area | Contents |
| :--- | :--- |
| **Entry & Shell** (`src/`) | `main.jsx` (StrictMode, BrowserRouter), `App.jsx` (AuthProvider, view state for homepage/signin/signup/dashboard/profile, NavHeader, role-based dashboard routing), `index.css` |
| **Auth & Navigation** | `AuthContext.jsx` (user, loading, error, signUp, signIn, logout, `localStorage` persistence), `SignIn.jsx`, `SignUp.jsx`, `Dashboard.jsx`, `Homepage.jsx`, `Footer.jsx`, `JobbyLogo.jsx`, `LoadingScreen.jsx`, `BackendLoadingScreen.jsx` |
| **Job Seeker UI** | `JobSeekerDashboard.jsx`, `JobCard.jsx`, `JobApplicationModal.jsx`, `ApplicationCard.jsx` |
| **Employer UI** | `EmployerDashboard.jsx`, `PostJobModal.jsx`, `JobPostingModal.jsx`, `ApplicationsModal.jsx` |
| **Profile & Panels** | `Profile.jsx`, `MarketIntelligenceDashboard.jsx`, `NotificationPanel.jsx` |
| **API Clients** (`src/services/`) | `api.js` and `enhancedAPI.js` (Axios instances with `withCredentials: true`, `Authorization: Bearer` interceptor, 401 refresh retry, and `localStorage` `postedJobs` fallback in `enhancedAPI.createJob`), `marketIntelligenceAPI.js` |

## 9. Data Model

PostgreSQL schema defined by the JPA entities under `jobnova-backend/src/main/java/com/example/jobnova_backend/entity/`.

```mermaid
erDiagram
    USERS ||--o{ USER_REFRESH_TOKENS : has
    USERS ||--o{ JOBS : posts
    USERS ||--o{ APPLICATIONS : submits
    JOBS ||--o{ JOB_SKILLS : lists
    JOBS ||--o{ JOB_REQUIREMENTS : lists
    JOBS ||--o{ JOB_BENEFITS : lists
    JOBS ||--o{ APPLICATIONS : receives
    APPLICATIONS ||--o{ APPLICATION_TIMELINE : records

    USERS {
        bigint id PK
        varchar email UK
        varchar password
        varchar name
        varchar role
        timestamp created_at
        timestamp updated_at
    }

    USER_REFRESH_TOKENS {
        bigint user_id FK
        varchar refresh_token
    }

    JOBS {
        bigint id PK
        bigint posted_by FK
        varchar title
        varchar description
        varchar company
        varchar city
        varchar state
        varchar country
        boolean remote
        double salary_min
        double salary_max
        varchar salary_currency
        double experience_min
        double experience_max
        varchar employment_type
        varchar job_type
        varchar category
        int applications_count
        int views_count
        boolean is_active
        timestamp deadline
        timestamp created_at
        timestamp updated_at
    }

    JOB_SKILLS {
        bigint job_id FK
        varchar skill
    }

    JOB_REQUIREMENTS {
        bigint job_id FK
        varchar requirement
    }

    JOB_BENEFITS {
        bigint job_id FK
        varchar benefit
    }

    APPLICATIONS {
        bigint id PK
        bigint job_id FK
        bigint applicant_id FK
        varchar cover_letter
        jsonb profile_data
        varchar status
        jsonb interview_details
        jsonb feedback
        jsonb salary_expectation
        timestamp created_at
        timestamp updated_at
        bigint version
    }

    APPLICATION_TIMELINE {
        bigint application_id FK
        int timeline_order
        varchar timeline_status
        timestamp timeline_date
        varchar timeline_notes
    }
```

| Entity / Table | Purpose |
| :--- | :--- |
| `User` (`users`, `user_refresh_tokens`) | User accounts (`jobseeker` or `employer`), BCrypt password hash, normalized email/name, and active refresh tokens |
| `Job` (`jobs`, `job_skills`, `job_requirements`, `job_benefits`) | Job listings with embedded `JobLocation`, `Salary`, and `Experience`, skill/requirement/benefit collections, `is_active`, and `applications_count` |
| `Application` (`applications`, `application_timeline`) | Job applications with unique `(job_id, applicant_id)`, `Status` enum, ordered `TimelineEntry` history, `jsonb` metadata (`profile_data`, `interview_details`, `feedback`, `salary_expectation`), and `@Version` |

## 10. API Overview

### Implemented Backend Endpoints

| Method & Endpoint | Controller | Purpose | Auth |
| :--- | :--- | :--- | :--- |
| `POST /api/auth/signup` | `AuthController` | Register jobseeker or employer, issue tokens, set `jwt` HttpOnly cookie | Public |
| `POST /api/auth/signin` | `AuthController` | Verify credentials, issue tokens, set `jwt` HttpOnly cookie | Public |
| `POST /api/auth/refresh` | `RefreshTokenController` | Validate refresh token from `jwt` cookie, rotate token, return new access token | Public (cookie) |
| `POST /api/auth/logout` | `LogoutController` | Remove refresh token if present and clear `jwt` cookie (`maxAge=0`) | Public |
| `POST /api/applications/job/{jobId}` | `ApplicationController` | Submit application (jobseeker only; rejects non-empty resume with `501`) | Bearer JWT |
| `GET /api/applications/job/{jobId}` | `ApplicationController` | List paginated/filtered/sorted applications for a job (job owner only) | Bearer JWT |
| `GET /api/applications/my` | `ApplicationController` | List paginated/filtered/sorted applications for the current jobseeker | Bearer JWT |
| `PATCH /api/applications/{applicationId}/status` | `ApplicationController` | Update status, `interviewDetails`, `feedback`, and timeline (job owner employer) | Bearer JWT |
| `GET /api/applications/{applicationId}` | `ApplicationController` | Fetch a single application (applicant or job owner only) | Bearer JWT |
| `PATCH /api/applications/{applicationId}/withdraw` | `ApplicationController` | Withdraw own application as jobseeker unless selected or rejected | Bearer JWT |
| `GET /api/applications/job/{jobId}/stats` | `ApplicationController` | Total and per-status application counts for a job (job owner only) | Bearer JWT |

Authenticated requests send the access token as a header:

```http
Authorization: Bearer <jwt>
```

> **Endpoint Alignment Note:** `frontend/src/services/api.js` and `enhancedAPI.js` invoke paths such as `/applications/apply/${jobId}`, `/applications/my-applications`, `/applications/status/${id}`, `/applications/withdraw/${id}`, `/applications/stats/${jobId}`, and `GET /auth/refresh`. These differ from the implemented Spring controller paths and methods above and are tracked in the [Roadmap](#19-roadmap).

## 11. Authentication & Security

- **Stateless JWT & cookie rotation:** `SecurityConfig` sets `SessionCreationPolicy.STATELESS`, disables form login and HTTP Basic auth, and allows public access to `OPTIONS /**`, `/api/auth/signin`, `/api/auth/signup`, `/api/auth/refresh`, `/api/auth/logout`, `/api/health`, and `/error`. `JwtService` signs 15-minute access tokens and 7-day refresh tokens (secrets must be at least 32 UTF-8 bytes). `RefreshTokenController` rotates refresh tokens and revokes all stored refresh tokens for a user if a valid token is presented after it was already removed or revoked.
- **Password hashing:** `PasswordConfig` configures `BCryptPasswordEncoder(12)` for hashing passwords on sign-up and verifying them on sign-in.
- **Role & ownership checks:** `JwtAuthenticationFilter` loads the `User` from `UserRepository` and populates `SecurityContextHolder` with `ROLE_<ROLE.toUpperCase()>`. `ApplicationService` and `RoleAuthorization` verify jobseeker vs. employer roles and check ownership (`applicant.getId()` or `job.getPostedBy().getId()`).
- **CORS & error handling:** `SecurityConfig` permits credentials (`allowCredentials(true)`) for `http://localhost:3000` and `http://localhost:5173`. `GlobalExceptionHandler` formats validation (400), integrity (409), malformed JSON (400), and unexpected (500) errors as JSON.

## 12. Application Workflow

1. **Authenticate:** `SignUp.jsx` or `SignIn.jsx` → `AuthContext.jsx` → `api.js` → `AuthController` + `JwtService` → `UserRepository` (`users`, `user_refresh_tokens`). The access token and user are saved in `localStorage`, and the refresh token is set in the `HttpOnly` cookie `jwt`.
2. **Apply to a job:** `JobApplicationModal.jsx` / `JobCard.jsx` → `api.js` / `enhancedAPI.js` → `ApplicationController.applyForJob` → `ApplicationService.applyForJob`. It validates the jobseeker role, an active `Job`, no duplicate application, and no resume upload (`501`). It then saves the `Application` with a `SUBMITTED` timeline entry and increments `Job.applicationsCount`.
3. **Review or withdraw:** employers update status, interview details, and feedback via `PATCH /api/applications/{applicationId}/status` (`ApplicationsModal.jsx`). Job seekers withdraw via `PATCH /api/applications/{applicationId}/withdraw` (`ApplicationCard.jsx`), which updates `Application.timeline` and decrements `Job.applicationsCount`.

```mermaid
sequenceDiagram
    actor U as Job Seeker
    participant FE as Frontend UI and API Client
    participant FLT as JwtAuthenticationFilter
    participant CTL as ApplicationController
    participant SVC as ApplicationService
    participant DB as PostgreSQL

    U->>FE: Submit application form
    FE->>FLT: POST /api/applications/job/{jobId} (Bearer JWT)
    FLT->>DB: findById(userId), set SecurityContext
    FLT->>CTL: Forward request
    CTL->>SVC: applyForJob(...)
    SVC->>DB: Find Job, check duplicate Application
    SVC->>DB: Save Application (SUBMITTED + timeline), update Job count
    SVC-->>CTL: 201 Created payload
    CTL-->>FE: HTTP 201 JSON
    FE-->>U: Show confirmation
```

## 13. Getting Started

### Prerequisites

- Java 21 JDK (Maven is optional; the `./mvnw` / `mvnw.cmd` wrapper is included)
- PostgreSQL (`jobnova_db` on `localhost:5432` by default)
- Node.js and npm

### Quick Start

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/JobNova.git
cd JobNova

# 2. Create the database
createdb jobnova_db

# 3. Install frontend dependencies
cd frontend
npm install
cp .env.example .env     # then set the values described in Configuration

# 4. Resolve backend dependencies
cd ../jobnova-backend
./mvnw dependency:resolve
```

## 14. Configuration

Set these environment variables before starting the backend and frontend.

### Backend

| Variable | Default / Example | Purpose |
| :--- | :--- | :--- |
| `DB_URL` | `jdbc:postgresql://localhost:5432/jobnova_db` | PostgreSQL JDBC URL (`application.properties`) |
| `DB_USERNAME` | `postgres` | PostgreSQL username |
| `DB_PASSWORD` | *(empty, set in env)* | PostgreSQL password |
| `PORT` | `8080` | Backend HTTP port (`server.port`) |
| `JWT_SECRET` | **Required** (at least 32 UTF-8 bytes) | Access token signing secret (`app.jwt.secret`) |
| `JWT_REFRESH_SECRET` | **Required** (at least 32 UTF-8 bytes) | Refresh token signing secret (`app.jwt.refresh-secret`) |
| `NODE_ENV` | Optional (`production` enables the `Secure` cookie flag) | Checked by `isProduction()` in the auth controllers |

### Frontend

| Variable | Recommended local value | Purpose |
| :--- | :--- | :--- |
| `VITE_API_BASE_URL` | `http://localhost:8080/api` | Base API URL in frontend services and components (the code fallback is `http://localhost:5000/api`, so set this explicitly) |
| `VITE_API_URL` | `http://localhost:8080` | Health check base URL in `App.jsx` and `BackendLoadingScreen.jsx` (the code fallback is a hosted Render URL) |

> ⚠️ Never commit real API keys, database passwords, or JWT secrets. Use git-ignored `.env` files or your host's secret manager.

## 15. Running the Project

### Backend (`jobnova-backend/`)

```bash
export DB_URL="jdbc:postgresql://localhost:5432/jobnova_db"
export DB_USERNAME="postgres"
export DB_PASSWORD="<your-db-password>"
export JWT_SECRET="<at-least-32-character-secret>"
export JWT_REFRESH_SECRET="<another-at-least-32-character-secret>"

./mvnw spring-boot:run
```

The API starts on `http://localhost:8080`.

### Frontend (`frontend/`)

```bash
npm run dev
```

The app starts on `http://localhost:5173` (Vite default).

## 16. Testing

```bash
# Backend tests (currently JobnovaBackendApplicationTests.contextLoads)
cd jobnova-backend
./mvnw test

# Frontend lint
cd ../frontend
npm run lint
```

## 17. Troubleshooting

| Symptom | Things to check |
| :--- | :--- |
| Backend fails on startup | Confirm PostgreSQL is running, `JWT_SECRET` and `JWT_REFRESH_SECRET` are set to at least 32 UTF-8 bytes, and `DB_*` credentials are valid |
| `401` / `403` on protected routes | Verify `Authorization: Bearer <token>` is sent, the token has not expired (15m access token), and the `userId` exists in `users` |
| CORS blocked in browser | Confirm the frontend origin is `http://localhost:3000` or `http://localhost:5173` in `SecurityConfig` and `allowCredentials` is enabled |
| `501 Not Implemented` on resume upload | `ApplicationService.applyForJob` intentionally rejects non-empty resume files until file storage is configured |
| Frontend requests fail against backend | Check `VITE_API_BASE_URL` / `VITE_API_URL` and align frontend service paths with the implemented backend controllers |

## 18. Screenshots

> Screenshots coming soon. Add images to `docs/screenshots/` and embed them here, for example:
>
> `![Job Seeker Dashboard](docs/screenshots/jobseeker-dashboard.png)`

## 19. Roadmap

- [ ] Add `JobController` and `UserController` plus `/api/health` on the backend
- [ ] Align frontend service routes (`api.js`, `enhancedAPI.js`, `marketIntelligenceAPI.js`) with Spring Boot endpoints
- [ ] Implement persistent, access-controlled resume file storage
- [ ] Externalize CORS allowed origins and replace `ddl-auto=update` with versioned migrations (Flyway/Liquibase)
- [ ] Add unit and integration tests for authentication and application workflows
- [ ] Add screenshots and a live demo link

## 20. Technical Challenges & Solutions

| Challenge | Approach |
| :--- | :--- |
| Refresh token replay / theft | `RefreshTokenController` removes used refresh tokens from `user_refresh_tokens`, rotates to a new refresh token, and clears all stored refresh tokens for the user if a valid token is missing from the stored list |
| Invalid status transitions & ownership leaks | `ApplicationService` validates roles (jobseeker vs. employer), checks `postedBy` / applicant ownership, blocks employers from setting `withdrawn`, and prevents withdrawing `selected` or `rejected` applications |
| Partial/unconfigured file uploads | `ApplicationService.applyForJob` explicitly throws `501 Not Implemented` ("Resume uploads are not configured yet") instead of silently dropping uploaded resumes |

## 21. Contributing

1. Fork the repository and create a feature branch.
2. Make your changes across `frontend` and/or `jobnova-backend`.
3. Run `./mvnw test` and `npm run lint`.
4. Open a pull request describing your changes and any API or schema updates.

## 22. License

Distributed under the MIT License. See [`LICENSE`](LICENSE) for details.

## 23. Author

**`<Your Name>`** · [GitHub](https://github.com/<your-username>) · [LinkedIn](https://linkedin.com/in/<your-handle>)

---

<div align="center">

If you find this project useful, consider giving it a ⭐

</div>
