Markdown<div align="center">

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
- 🖥️ **Interactive React + Vite UI** featuring job seeker and employer dashboards, modals, profile views, and market intelligence UI

> **Codebase Reality Note:** This documentation reflects what is actually present in `JobNova_0.1-main (1).zip` (`JobNova_0.1-main/frontend` and `JobNova_0.1-main/jobnova-backend`). Authentication (`/api/auth/**`) and job application workflows (`/api/applications/**`) are implemented as Spring Boot REST endpoints backed by PostgreSQL. Several frontend views and service modules (`Homepage.jsx`, `JobSeekerDashboard.jsx`, `EmployerDashboard.jsx`, `MarketIntelligenceDashboard.jsx`, `NotificationPanel.jsx`, `Profile.jsx`, `enhancedAPI.js`, `marketIntelligenceAPI.js`) also reference endpoints (such as `/api/jobs`, `/api/remotive-jobs`, `/api/market-intelligence/...`, `/api/notifications`, `/api/ai/cover-letter`, and `/api/health`) or `localStorage` fallbacks that do not yet have corresponding Java controllers in `jobnova-backend`, and resume file persistence returns `501 Not Implemented`.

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

**JobNova** (`JobNova_0.1-main`) is a full-stack job portal and application tracking platform built with a **React 19 + Vite 7** frontend and a **Java 21 + Spring Boot 4.1.1 + PostgreSQL** backend.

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

A layered Spring Boot monolith on the backend communicating over HTTP/JSON and multipart requests with a React + Vite frontend and PostgreSQL.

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
    Ctrl -.-> Authz
    Svc -. "Calls without matching Java route" .-> Missing
6. Project StructurePlaintextJobNova_0.1-main/
├── .gitignore
├── README.md
├── render.yaml
├── vercel.json
├── frontend/
│   ├── .env.example
│   ├── .env.production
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
    ├── startup-error.txt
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
        │   │      ├── SignInRequest.java
        │   │      └── SignUpRequest.java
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
7. BackendThe backend (jobnova-backend/src/main/java/com/example/jobnova_backend) is organized by technical/architectural role into packages.PackageResponsibilityconfigSecurityConfig (stateless JWT chain, CORS for localhost:3000 & localhost:5173, public auth/health/error routes) and PasswordConfig (BCryptPasswordEncoder(12))securityJwtAuthenticationFilter (validates Bearer access JWT, sets User principal & ROLE_<ROLE> authority) and RoleAuthorization (requireAuthenticatedUser, requireRole)controllerAuthController (/api/auth/signin, /api/auth/signup), RefreshTokenController (/api/auth/refresh), LogoutController (/api/auth/logout), and ApplicationController (/api/applications/**)serviceJwtService (HMAC keys, 15m access token, 7d refresh token, token parsing) and ApplicationService (@Transactional application submission, retrieval, status updates, withdrawal, stats)dtoSignInRequest, SignUpRequest, and ApplicationStatusRequest with Jakarta Bean Validation constraintsentityUser, Job (with embedded JobLocation, Salary, Experience), and Application (with Status enum, TimelineEntry embeddable, jsonb maps, and @Version)repositoryUserRepository, JobRepository, and ApplicationRepository extending JpaRepository<T, Long>exceptionGlobalExceptionHandler (@RestControllerAdvice handling validation, data integrity, unreadable body, and unexpected errors)8. FrontendAreaContentsEntry & Shell (src/)main.jsx (StrictMode, BrowserRouter), App.jsx (AuthProvider, view state for homepage/signin/signup/dashboard/profile, NavHeader, role-based dashboard routing), index.cssAuth & NavigationAuthContext.jsx (user, loading, error, signUp, signIn, logout, localStorage persistence), SignIn.jsx, SignUp.jsx, Dashboard.jsx, Homepage.jsx, Footer.jsx, JobbyLogo.jsx, LoadingScreen.jsx, BackendLoadingScreen.jsxJob Seeker UIJobSeekerDashboard.jsx, JobCard.jsx, JobApplicationModal.jsx, ApplicationCard.jsxEmployer UIEmployerDashboard.jsx, PostJobModal.jsx, JobPostingModal.jsx, ApplicationsModal.jsxProfile & PanelsProfile.jsx, MarketIntelligenceDashboard.jsx, NotificationPanel.jsxAPI Clients (src/services/)api.js and enhancedAPI.js (Axios instances with withCredentials: true, Authorization: Bearer interceptor, 401 refresh retry, and localStorage postedJobs fallback in enhancedAPI.createJob); marketIntelligenceAPI.js9. Data ModelPostgreSQL schema defined by the JPA entities under jobnova-backend/src/main/java/com/example/jobnova_backend/entity/.Code snippeterDiagram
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
        double precision salary_min
        double precision salary_max
        varchar salary_currency
        double precision experience_min
        double precision experience_max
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
Entity / TablePurposeUser (users, user_refresh_tokens)User accounts (jobseeker or employer), BCrypt password hash, normalized email/name, and active refresh tokensJob (jobs, job_skills, job_requirements, job_benefits)Job listings with embedded JobLocation, Salary, and Experience, skill/requirement/benefit collections, is_active, and applications_countApplication (applications, application_timeline)Job applications with unique (job_id, applicant_id), Status enum, ordered TimelineEntry history, jsonb metadata (profile_data, interview_details, feedback, salary_expectation), and @Version10. API OverviewImplemented Backend Endpoints (jobnova-backend)Method & EndpointControllerPurposeAuthPOST /api/auth/signupAuthControllerRegister jobseeker or employer, issue tokens, set jwt HttpOnly cookiePublicPOST /api/auth/signinAuthControllerVerify credentials, issue tokens, set jwt HttpOnly cookiePublicPOST /api/auth/refreshRefreshTokenControllerValidate refresh token from jwt cookie, rotate token, return new access tokenPublic (cookie)POST /api/auth/logoutLogoutControllerRemove refresh token if present and clear jwt cookie (maxAge=0)PublicPOST /api/applications/job/{jobId}ApplicationControllerSubmit application (jobseeker only; rejects non-empty resume with 501)Bearer JWTGET /api/applications/job/{jobId}ApplicationControllerList paginated/filtered/sorted applications for a job (job owner only)Bearer JWTGET /api/applications/myApplicationControllerList paginated/filtered/sorted applications for current jobseekerBearer JWTPATCH /api/applications/{applicationId}/statusApplicationControllerUpdate status, interviewDetails, feedback, and timeline (job owner employer)Bearer JWTGET /api/applications/{applicationId}ApplicationControllerFetch single application (applicant or job owner only)Bearer JWTPATCH /api/applications/{applicationId}/withdrawApplicationControllerWithdraw own application as jobseeker unless selected or rejectedBearer JWTGET /api/applications/job/{jobId}/statsApplicationControllerReturn total and per-status application counts for a job (job owner only)Bearer JWTAuthenticated requests send the access token as a header:HTTPAuthorization: Bearer <jwt>
Endpoint Alignment Note: frontend/src/services/api.js and enhancedAPI.js invoke paths such as /applications/apply/${jobId}, /applications/my-applications, /applications/status/${id}, /applications/withdraw/${id}, /applications/stats/${jobId}, and GET /auth/refresh, which differ from the implemented Spring controller paths and methods above.11. Authentication & SecurityStateless JWT & cookie rotation: SecurityConfig sets SessionCreationPolicy.STATELESS, disables form login and HTTP Basic auth, and allows public access to OPTIONS /**, /api/auth/signin, /api/auth/signup, /api/auth/refresh, /api/auth/logout, /api/health, and /error. JwtService signs 15-minute access tokens and 7-day refresh tokens (>= 32 UTF-8 byte secrets). RefreshTokenController rotates refresh tokens and revokes all stored refresh tokens for a user if a valid token is presented after already being removed/revoked.Password hashing: PasswordConfig configures BCryptPasswordEncoder(12) for hashing passwords on sign-up and verifying them on sign-in.Role & ownership checks: JwtAuthenticationFilter loads User from UserRepository and populates SecurityContextHolder with ROLE_<ROLE.toUpperCase()>. ApplicationService and RoleAuthorization verify jobseeker vs. employer roles and check ownership (applicant.getId() or job.getPostedBy().getId()).CORS & error handling: SecurityConfig permits credentials (allowCredentials(true)) for http://localhost:3000 and http://localhost:5173. GlobalExceptionHandler formats validation (400), integrity (409), malformed JSON (400), and unexpected (500) errors as JSON.12. Application WorkflowAuthenticate: SignUp.jsx or SignIn.jsx → AuthContext.jsx → api.js → AuthController + JwtService → UserRepository (users, user_refresh_tokens). Access token and user are saved in localStorage; refresh token is set in HttpOnly cookie jwt.Apply to a job: JobApplicationModal.jsx / JobCard.jsx → api.js / enhancedAPI.js → ApplicationController.applyForJob → ApplicationService.applyForJob → validates jobseeker role, active Job, no duplicate application, and non-empty resume (501), saves Application + SUBMITTED timeline entry, and increments Job.applicationsCount.Review or withdraw: Employers update status/interview/feedback via PATCH /api/applications/{applicationId}/status (ApplicationsModal.jsx), and job seekers withdraw via PATCH /api/applications/{applicationId}/withdraw (ApplicationCard.jsx), updating Application.timeline and decrementing Job.applicationsCount on withdrawal.Code snippetsequenceDiagram
    actor U as Job Seeker
    participant FE as Frontend UI & API Client
    participant FLT as JwtAuthenticationFilter
    participant CTL as ApplicationController
    participant SVC as ApplicationService
    participant DB as PostgreSQL

    U->>FE: Submit application form
    FE->>FLT: POST /api/applications/job/{jobId} (Bearer JWT)
    FLT->>DB: findById(userId) & set SecurityContext
    FLT->>CTL: Forward request
    CTL->>SVC: applyForJob(...)
    SVC->>DB: Find Job & check duplicate Application
    SVC->>DB: Save Application (SUBMITTED + timeline) & update Job count
    SVC-->>CTL: 201 Created payload
    CTL-->>FE: HTTP 201 JSON
    FE-->>U: Show confirmation
13. Getting StartedPrerequisitesJava 21 JDK and Maven (or ./mvnw / mvnw.cmd)PostgreSQL (jobnova_db on localhost:5432 by default)Node.js and npmQuick StartBash# 1. Install frontend dependencies
cd JobNova_0.1-main/frontend
npm install

# 2. Resolve backend dependencies
cd ../jobnova-backend
./mvnw dependency:resolve
14. ConfigurationConfigure environment variables before starting the backend and frontend:VariableDefault / ExamplePurposeDB_URLjdbc:postgresql://localhost:5432/jobnova_dbPostgreSQL JDBC URL (application.properties)DB_USERNAMEpostgresPostgreSQL username (application.properties)DB_PASSWORD"" (set in env)PostgreSQL password (application.properties)PORT8080Backend HTTP port (server.port)JWT_SECRETRequired (>= 32 UTF-8 bytes)Access token signing secret (app.jwt.secret)JWT_REFRESH_SECRETRequired (>= 32 UTF-8 bytes)Refresh token signing secret (app.jwt.refresh-secret)NODE_ENVOptional ("production" enables Secure cookie flag)Checked by isProduction() in auth controllersVITE_API_BASE_URLhttp://localhost:5000/api (fallback)Base API URL in frontend services & componentsVITE_API_URLhttps://jobnova-mphs.onrender.com (fallback)Health check base URL in App.jsx & BackendLoadingScreen.jsx⚠️ Never commit real API keys, database passwords, or JWT secrets. Always use placeholders or environment secret managers.15. Running the ProjectBackend (JobNova_0.1-main/jobnova-backend)Bashexport DB_URL="jdbc:postgresql://localhost:5432/jobnova_db"
export DB_USERNAME="postgres"
export DB_PASSWORD="<your-db-password>"
export JWT_SECRET="<at-least-32-character-secret>"
export JWT_REFRESH_SECRET="<another-at-least-32-character-secret>"

./mvnw spring-boot:run
Frontend (JobNova_0.1-main/frontend)Bashnpm run dev
16. TestingBash# Backend tests (currently JobnovaBackendApplicationTests.contextLoads)
cd JobNova_0.1-main/jobnova-backend
./mvnw test

# Frontend lint
cd ../frontend
npm run lint
17. TroubleshootingSymptomThings to checkBackend fails on startup (startup-error.txt)Confirm PostgreSQL is running, JWT_SECRET and JWT_REFRESH_SECRET are set to >= 32 UTF-8 bytes, and DB_* credentials are valid401 / 403 on protected routesVerify Authorization: Bearer <token> is sent, the token has not expired (15m access token), and userId exists in usersCORS blocked in browserConfirm frontend origin is http://localhost:3000 or http://localhost:5173 in SecurityConfig and allowCredentials is enabled501 Not Implemented on resume uploadApplicationService.applyForJob intentionally rejects non-empty resume files until file storage is configuredFrontend requests fail against backendCheck VITE_API_BASE_URL / VITE_API_URL and align frontend service paths with implemented backend controllers18. ScreenshotsNo screenshot image assets are included in JobNova_0.1-main (1).zip (frontend/public/images/JobNovalogo.png is present as the brand logo).19. Roadmap[ ] Add JobController and UserController plus /api/health on the backend[ ] Align frontend service routes (api.js, enhancedAPI.js, marketIntelligenceAPI.js) with Spring Boot endpoints[ ] Implement persistent, access-controlled resume file storage[ ] Externalize CORS allowed origins and replace ddl-auto=update with versioned migrations[ ] Add unit and integration tests for authentication and application workflows20. Technical Challenges & SolutionsChallengeApproachRefresh token replay / theftRefreshTokenController removes used refresh tokens from user_refresh_tokens, rotates to a new refresh token, and clears all stored refresh tokens for the user if a valid token is missing from the stored listInvalid status transitions & ownership leaksApplicationService validates roles (jobseeker vs. employer), checks postedBy / applicant ownership, blocks employers from setting withdrawn, and prevents withdrawing selected or rejected applicationsPartial/unconfigured file uploadsApplicationService.applyForJob explicitly throws 501 Not Implemented ("Resume uploads are not configured yet") instead of silently dropping uploaded resumes21. ContributingFork the repository and create a feature branchMake your changes across frontend and/or jobnova-backendRun ./mvnw test and npm run lintOpen a pull request describing your changes and any API or schema updates22. LicenseNo license file is present in JobNova_0.1-main (1).zip.23. AuthorProject files in JobNova_0.1-main (1).zip do not list an individual author or contributor name.If you find this project useful, consider giving it a ⭐
