# High-Level Design (HLD) Document

## Career Advancement & Management Center (CAMC) Platform

**Indian Institute of Technology Indore (IIT Indore)**

---

## 1. Executive Summary & System Objectives

The **Career Advancement & Management Center (CAMC)** platform (historically known as the Training & Placement Cell, **TPC**) is an enterprise-grade, multi-tenant academic placement automation system. It orchestrates the end-to-end recruitment lifecycle for undergraduate, postgraduate, and doctoral students across internships and full-time hiring seasons.

### 1.1 Core Problems Addressed

- **Elimination of Fragmented Operations**: Replaces disconnected spreadsheets, physical notices, and manual email chains with a centralized, auditable platform.
- **Complex Eligibility Enforcement**: Automates real-time verification of departmental criteria, cumulative grade cutoffs (CPI), active backlog checks, gender diversity preferences, and placement policy compliance.
- **Schedule Conflict Prevention**: Implements real-time algorithmic interview clash detection during intensive campus recruitment rounds.
- **Intelligent Knowledge Retrieval & Data Operations**: Employs an integrated AI agent ecosystem for Retrieval-Augmented Generation (RAG) documentation lookup and natural-language-to-SQL business intelligence.

### 1.2 Target Stakeholders & Personas

| Role                       | Identifier     | Key Capabilities                                                                                                                         |
| :------------------------- | :------------- | :--------------------------------------------------------------------------------------------------------------------------------------- |
| **Students**         | `STUDENT`    | Profile management, academic verification, multi-resume management, job discovery, drive application, offer acceptance.                  |
| **Recruiters (HR)**  | `RECRUITER`  | Corporate registration, Job Announcement Form (JAF) submission, applicant shortlist review, candidate feedback.                          |
| **TPC Coordinators** | `TPC_MEMBER` | Dual-mode operator: Candidate capabilities + Job Coordinator (JC) drive execution, attendance logging, clash inspection, resume vetting. |
| **Faculty Advisors** | `FACULTY`    | Departmental verification, internship No Objection Certificate (NOC) requests, placement eligibility oversight.                          |
| **Administrators**   | `ADMIN`      | Season creation, company master catalog, student bulk CSV onboarding, CPI updates, offer locks, access control, audit logs.              |
| **Public Visitors**  | Public         | Campus statistics, curriculum brochures, placement policy access, recruiter inquiry portal.                                              |

---

## 2. System Architecture & High-Level Context

The CAMC platform employs a decoupled, containerized service architecture managed behind a unified reverse proxy layer.

```mermaid
graph TD
    subgraph Clients["User Ingress"]
        BrowserStudent["Student / Coordinator Browser"]
        BrowserRecruiter["Corporate Recruiter Browser"]
        BrowserAdmin["TPC Admin / Faculty Browser"]
        PublicUser["Public Web Visitor"]
    end

    subgraph EdgeLayer["Edge & Traffic Management (tpc-pipeline)"]
        Nginx["Nginx Reverse Proxy & SSL Termination<br/>(Ports 80 / 443)"]
        Certbot["Certbot Let's Encrypt Service"]
        StaticUploads["Static Uploads Volume<br/>(/usr/share/nginx/uploads)"]
    end

    subgraph PresentationTier["Presentation Tier"]
        LandingApp["Public Landing Page<br/>(Next.js 14 - Port 3000)<br/>Path: /"]
        PortalApp["Main Operations Portal<br/>(Next.js 14 App Router - Port 3000)<br/>Path: /portal"]
    end

    subgraph ServiceTier["Service & Application Tier"]
        BackendAPI["Core API Service (tpc-backend)<br/>(NestJS 10 / TypeScript - Port 5000)<br/>Path: /api/v1"]
        AIAgents["AI Intelligence Service (tpc-agents)<br/>(Django 5 / LangChain - Port 8000)<br/>Path: /django"]
    end

    subgraph DataTier["Data & Persistence Tier"]
        PostgreSQL["PostgreSQL 17 Database<br/>with pgvector Extension<br/>(Port 5432)"]
        PgAdmin["pgAdmin 4 Administration Console<br/>(Port 8888 / /pgadmin4)"]
        ChromaStore["ChromaDB / Vector Indices<br/>(Document Embeddings)"]
    end

    subgraph ExternalServices["External Integrations"]
        GoogleOAuth["Google Cloud Identity<br/>(@iiti.ac.in OAuth 2.0)"]
        SMTPGateway["SMTP Email Gateway<br/>(Nodemailer Dispatch)"]
        SentryAPM["Sentry APM & Error Tracking"]
        LLMProviders["LLM Providers<br/>(Groq / Google Gemini)"]
    end

    %% Ingress routes
    Clients -->|HTTPS Requests| Nginx
    Certbot -.->|SSL Certificates| Nginx

    %% Reverse Proxy dispatch
    Nginx -->|/| LandingApp
    Nginx -->|/portal| PortalApp
    Nginx -->|/api/v1| BackendAPI
    Nginx -->|/django| AIAgents
    Nginx -->|/uploads| StaticUploads
    Nginx -->|/pgadmin4| PgAdmin

    %% Presentation to Service
    PortalApp -->|REST / JWT via Axios| BackendAPI
    LandingApp -->|Lead Inquiries| BackendAPI

    %% Backend to Data & External
    BackendAPI -->|Sequelize ORM| PostgreSQL
    BackendAPI -->|OAuth Verification| GoogleOAuth
    BackendAPI -->|Notifications| SMTPGateway
    BackendAPI -->|Telemetry & Logging| SentryAPM
    BackendAPI -->|File Storage| StaticUploads

    %% Agents connections
    AIAgents -->|psycopg read-only queries| PostgreSQL
    AIAgents -->|Chroma Vector Search| ChromaStore
    AIAgents -->|Inference APIs| LLMProviders
    AIAgents -->|Django Admin Inspection| PostgreSQL
```

---

## 3. Subsystem Breakdown & Tech Stack

```
TPC Monorepo Root
├── tpc-landing-page   # Public-facing showcase and recruitment marketing portal
├── tpc-frontend       # Authenticated role-based operations portal
├── tpc-backend        # Core enterprise REST API, business logic, DB models
├── tpc-agents         # Dual-agent AI system (RAG FAQ + Text-to-SQL analytics)
└── tpc-pipeline       # Docker orchestration, Nginx gateway, CI/CD, DB config
```

### 3.1 Public Landing Page (`tpc-landing-page`)

* **Framework**: Next.js 14, React, TypeScript, Tailwind CSS.
* **Responsibilities**:
  * Public portal entry (`/`, `/aboutus`, `/contactus`, `/recruiterscorner`, `/studentscorner`).
  * Institutional academic brochures, demographic statistics, placement highlights.
  * Corporate interest form submission (leads into recruiter pipelines).

### 3.2 Authenticated Portal (`tpc-frontend`)

* **Framework**: Next.js 14 (App Router), Redux Toolkit, Tailwind CSS, Radix UI primitives, Material UI / Data Grid (`material-react-table`), Formik / Yup validation.
* **Key Features**:
  * Unified routing entry with `middleware.ts` intercepting tokens and dispatching to `/student`, `/admin`, `/recruiter`, `/faculty`, or `/JAF`.
  * **Dual-Mode Dashboard**: Seamless single-click switching for student placement coordinators between applicant view and drive administrator view without session re-authentication.
  * Dynamic Job Announcement Form (JAF) 3-step wizard with real-time field validation.
  * Client-side CSV/Excel export engines (`papaparse`, `xlsx`, `export-to-csv`).

### 3.3 Core Enterprise API (`tpc-backend`)

* **Framework**: NestJS 10, TypeScript, Express engine, Sequelize ORM (`sequelize-typescript`), Passport.js (`passport-jwt`, `passport-google-oauth20`).
* **Design Patterns**: Dependency Injection, Decorator Pattern (`@RoleGuard`, `@Transaction`), Interceptor pipeline (`QueryInterceptor`, `TransactionInterceptor`, `LoggerInterceptor`), Global Exception Filters.
* **Key Modules**:
  * `AuthModule`: Google OAuth exchange, JWT generation, role resolution.
  * `JobModule` & `SalaryModule`: JAF processing, eligibility calculation engine, CTC structures.
  * `ClashesModule`: High-performance interview slot overlap computation across company drives.
  * `RegistrationsModule` & `ResumeModule`: Policy acknowledgment and verified PDF storage.
  * `AnalyticsDashboardModule`: Placement metrics, branch distributions, CTC percentiles.
  * `ServiceModule`: Nodemailer async email queue dispatcher with chunked processing (`EMAIL_CHUNK_SIZE`).

### 3.4 AI Intelligence Engine (`tpc-agents`)

* **Framework**: Python 3.12, Django 5, Django REST Framework, LangChain, ChromaDB, `pgvector`, Laya Decision Engine.
* **Architecture**:
  * **Agent 1 — RAG Support Agent (`rag_app/`)**: Vectorizes platform policy and FAQs into ChromaDB. Formulates context-grounded, role-tailored responses using Groq/OpenAI LLMs with strict safety boundaries and un-answered question telemetry.
  * **Agent 2 — Dual-Phase Text-to-SQL Engine (`sql_app/`)**:
    * *Clarifier Agent*: Interactively queries database schema and engages Human-In-The-Loop (HITL) terminal dialogue to eliminate ambiguous parameters.
    * *Laya RL Agent*: Validates SQL syntax, join predicates, and type safety.
    * *SQL Execution Agent*: Executes read-only queries against PostgreSQL and dumps structured outputs into automated CSVs to prevent LLM context overflows.
  * **Django Admin Integration (`tpc_admin/`)**: Direct unmanaged ORM mapping against production PostgreSQL tables for administrative audit.

### 3.5 Infrastructure & Pipeline (`tpc-pipeline`)

* **Gateway**: Nginx (reverse proxy, HTTP/2, TLS 1.3, SSL caching, Gzip compression, rate limiting).
* **Databases**: PostgreSQL 17 with `pgvector` containerized with dedicated volume storage (`local-pgdata`).
* **Operational Controls**:
  * Instant platform maintenance mode toggling via `maintenance.flag` (`downtime on | status | off`).
  * Automated database backup and point-in-time restore scripts.
  * GitHub Actions CI/CD deploying multi-stage containers to GitHub Container Registry (`ghcr.io/web-team-iiti-gymkhana/*`).

---

## 4. Data Architecture & Domain Model

The relational database layer encapsulates the full university placement domain with strict referential integrity, foreign key cascades, and temporal audit timestamps (`createdAt`, `updatedAt`).

```mermaid
erDiagram
    User ||--o{ Student : "profile"
    User ||--o{ Recruiter : "profile"
    User ||--o{ Faculty : "profile"
    User ||--o{ TpcMember : "member profile"
    User ||--o{ AdminModel : "admin role"

    Student ||--o{ Resume : "uploads"
    Student ||--o{ Registration : "registers"
    Student ||--o{ Application : "submits"
    Student ||--o{ OnCampusOffer : "receives"
    Student ||--o{ OffCampusOffer : "reports"
    Student ||--o{ Penalty : "incurs"
    Student ||--o{ InterviewExperience : "contributes"

    Season ||--o{ Registration : "enrolls"
    Season ||--o{ Job : "hosts"

    Company ||--o{ Job : "opens"
    Company ||--o{ Recruiter : "employs"

    Job ||--o{ Salary : "defines brackets"
    Job ||--o{ Event : "schedules rounds"
    Job ||--o{ JobCoordinator : "assigned"
    Job ||--o{ FacultyApprovalRequest : "requests"
    Job ||--o{ Application : "receives"
    Job ||--o{ Feedback : "gathers"

    Event ||--o{ Application : "progresses through"
    TpcMember ||--o{ JobCoordinator : "acts as"
    Program ||--o{ Student : "academic department"
```

### 4.1 Key Entities and Domain Rules

1. **User (`User`)**:

   - Universal authentication anchor. Stores `email`, `role` (`STUDENT`, `RECRUITER`, `ADMIN`, `TPC_MEMBER`, `FACULTY`), and contact data.
   - Enforces unique constraint over `(email, role)`.
2. **Student (`Student`)**:

   - Stores institute roll number, branch program link, CPI, 10th/12th percentages, backlogs, category, gender, and placement registration status.
3. **Season (`Season`)**:

   - Defines recruitment periods (e.g. *2024-2025 Placement Season*, *Summer Internship 2025*).
   - Enforces policy PDF acceptance before students can submit job applications.
4. **Job Opening (`Job`)**:

   - Holds company relationship, season link, job description, role, eligible branches (`Program`), minimum CPI criteria, active backlog allowances, selection procedure details, and current lifecycle stage (`JobStatusTypeEnum`).
5. **Event (`Event`)**:

   - Specific recruitment round under a Job (e.g., Pre-Placement Talk, Coding Assessment, Technical Interview 1, HR Interview).
   - Holds `startDateTime`, `endDateTime`, and round sequence numbers, driving the clash detection engine.
6. **Application (`Application`)**:

   - Join model tracking a candidate student's progress through a job drive, linking the specific verified `Resume` used and the current `Event` round reached.
7. **Offers (`OnCampusOffer` & `OffCampusOffer`)**:

   - Records accepted salary package, designation, offer letter upload, and triggers placement status locking across active seasons.

---

## 5. End-to-End System Workflows

### 5.1 Authentication & Role-Based Access Control (RBAC)

```mermaid
sequenceDiagram
    autonumber
    actor User as User (Student/Staff)
    participant Fe as Next.js Frontend
    participant Mw as Next.js Middleware
    participant Be as NestJS Backend API
    participant OAuth as Google Cloud Identity
    participant DB as PostgreSQL DB

    User->>Fe: Navigate to /login (or /recruiter/signin)
    Fe->>OAuth: Initiate OAuth 2.0 flow (@iiti.ac.in)
    OAuth-->>Fe: Return Authorization Code
    Fe->>Be: POST /api/v1/auth/google/callback (Code)
    Be->>OAuth: Validate Code & Fetch Profile
    Be->>DB: Query User & Linked Roles
    DB-->>Be: Return User Record
    Be->>Be: Mint JWT (id, email, role, studentId/recruiterId)
    Be-->>Fe: Set HTTP-Only / Secure Access Cookie
    Fe->>Mw: Route to destination URL
    Mw->>Mw: Decode JWT Claims & Verify Role Guard
    Mw-->>Fe: Render Role Dashboard (/student, /admin, /recruiter)
```

### 5.2 Dynamic Job Announcement Form (JAF) to JC Assignment

```mermaid
sequenceDiagram
    autonumber
    actor Recruiter as Corporate Recruiter
    participant FE as Next.js JAF Form
    participant BE as NestJS Job Module
    participant DB as PostgreSQL
    actor Admin as TPC Admin
    actor JC as Student Job Coordinator

    Recruiter->>FE: Fill 3-Step JAF (Role, Salary, Eligibility, Selection Rounds)
    FE->>BE: POST /api/v1/recruiter/job
    BE->>DB: Insert Job (Status: INITIALIZED, active: false)
    BE->>DB: Insert Salary Brackets & Eligibility Records
    Admin->>FE: Open Admin Job Review (/admin/jobs)
    Admin->>BE: PUT /api/v1/job/status/:id (Status: SCHEDULED, active: true)
    Admin->>BE: POST /api/v1/job/coordinator (Assign TPC Members as JCs)
    BE->>DB: Insert JobCoordinator record
    BE->>JC: Dispatch Notification Email
    BE-->>FE: Job becomes visible to eligible students
```

### 5.3 Automated Interview Clash Detection Algorithm

During high-frequency placement drives, multiple companies schedule parallel interview slots. The `ClashesService` runs an optimized Common Table Expression (CTE) query to alert coordinators before round execution:

```mermaid
sequenceDiagram
    autonumber
    actor JC as Job Coordinator
    participant FE as Admin Portal (/admin/jobs/[id])
    participant CS as ClashesService (NestJS)
    participant DB as PostgreSQL

    JC->>FE: View Job Event Schedule
    FE->>CS: GET /api/v1/clashes/:jobId
    CS->>DB: Execute Overlapping Intervals CTE
    Note over DB: pa: Target Job Active Events (endDateTime >= NOW())<br/>restEvents: All other Jobs' Events<br/>Find: studentId Match AND<br/>(Event.start <= Target.end AND Event.end >= Target.start)
    DB-->>CS: List of Clashing Candidates, Competing Companies, Time Overlaps
    CS-->>FE: Return Clashes DTO
    FE->>JC: Display Warning Badge & Clashing Schedule Matrix
    JC->>FE: Re-slot candidate or coordinate with competing company
```

### 5.4 Multi-Round Progression & Final Offer Acceptance

```mermaid
flowchart TD
    A[Eligible Student Applies with Verified Resume] --> B[Registered Applicant Pool]
    B --> C[Round 1: Pre-Placement Talk / Poll]
    C --> D[Round 2: Online Coding / Aptitude Test]
    D --> E{Promoted by Coordinator?}
    E -- No --> F[Status: Rejected / Archived]
    E -- Yes --> G[Round 3: Technical Interviews]
    G --> H{Schedule Clash Detected?}
    H -- Yes --> I[Resolve Conflict via Clash Matrix]
    H -- No --> J[Conduct Interview]
    I --> J
    J --> K[Round 4: HR / Final Interview]
    K --> L{Selected for Offer?}
    L -- Yes --> M[Coordinator clicks 'Make Offer']
    M --> N[Select Salary Category Bracket]
    N --> O[Create OnCampusOffer Record]
    O --> P[Lock Student Placement Status in Season]
    P --> Q[Update Real-Time Analytics Dashboard]
```

---

## 6. AI Subsystem Architecture (`tpc-agents`)

The `tpc-agents` service augments the CAMC platform with conversational intelligence and analytics via two dedicated agents:

```mermaid
graph LR
    subgraph SupportPipeline["RAG & Policy Support Agent (app.py)"]
        MarkdownDocs["Portal Markdowns & FAQs"] --> Chunker["Markdown Chunker<br/>(Size: 600, Overlap: 80)"]
        Chunker --> Chroma[("ChromaDB Vector Store")]
        UserQuery["User Natural Query + Role"] --> LangChainMgr["LangChain ChatBot Manager"]
        Chroma --> LangChainMgr
        LangChainMgr --> LayaEval{"Laya Decision<br/>Engine"}
        LayaEval --> GroqLLM["Groq LLM Synthesis<br/>(gpt-oss-20b)"]
        GroqLLM --> FinalAnswer["Role-Grounded Response"]
        LayaEval -. Unanswered .-> FAQLog["FAQ Unanswered Logger"]
    end

    subgraph SQLPipeline["Two-Phase Text-to-SQL Agent (app2.py)"]
        NLQuery["Admin Analytical Request"] --> Clarifier["Clarifier Agent (Groq)"]
        PostgresSchema[("DB Schema & Enums")] --> Clarifier
        Clarifier --> HITL{"Human in the Loop<br/>ask_human()"}
        HITL --> Spec["FINAL_REQUIREMENTS Specification"]
        Spec --> SQLExecAgent["SQL Agent (Google Gemini)"]
        SQLExecAgent --> LayaRL["Laya RL Query Checker<br/>(Safety & Join Validation)"]
        LayaRL --> ReadDB[("PostgreSQL DB<br/>(Read-Only Execute)")]
        ReadDB --> AutoCSV["Auto CSV File Generation"]
        AutoCSV --> Summary["Final Query Result + CSV Download"]
    end
```

### 6.1 Architectural Safeguards in AI Services

1. **Strict Read-Only SQL Guardrails**: The Text-to-SQL agent is programmatically restricted from executing DDL or DML statements (`DROP`, `DELETE`, `UPDATE`, `INSERT`, `ALTER`).
2. **Context Window Protection**: Database query outputs are exported directly to disk as CSV files rather than dumping raw tabular records into the LLM token buffer.
3. **Role-Grounded RAG**: System prompts inject the authenticated user's role to prevent privilege leaks (e.g. students querying recruiter-specific internal guidelines).

---

## 7. Infrastructure, Deployment & Network Topography

```mermaid
graph TD
    subgraph Internet["Public Internet"]
        ClientHTTPS["HTTPS Requests (Port 443)"]
        ClientHTTP["HTTP Requests (Port 80)"]
    end

    subgraph DockerHost["Production Host Server (Docker Compose)"]
        NginxIngress["Nginx Reverse Proxy Container"]

        subgraph Containers["Service Containers"]
            C_Landing["landing_page: Next.js (Port 3000)"]
            C_Frontend["frontend: Next.js (Port 3000)"]
            C_Backend["backend: NestJS (Port 5000)"]
            C_Agents["agents: Django / Python (Port 8000)"]
            C_DB["db: PostgreSQL 17 + pgvector (Port 5432)"]
            C_PgAdmin["pgadmin: pgAdmin4 (Port 80 -> 8888)"]
        end

        subgraph PersistentVolumes["Host Volumes"]
            V_Uploads["tpc-backend/uploads (PDF Resumes, Policies)"]
            V_PGData["local-pgdata (Database Tables, Vector Embeddings)"]
            V_Certbot["/etc/letsencrypt (SSL Certificates)"]
            V_Maint["nginx-state (/var/maintenance/maintenance.flag)"]
        end
    end

    ClientHTTP -->|Redirect to HTTPS| NginxIngress
    ClientHTTPS --> NginxIngress

    V_Certbot -.->|SSL Keys| NginxIngress
    V_Maint -.->|Check Flag| NginxIngress

    NginxIngress -->|location /| C_Landing
    NginxIngress -->|location /portal| C_Frontend
    NginxIngress -->|location /api/v1| C_Backend
    NginxIngress -->|location /django| C_Agents
    NginxIngress -->|location /uploads/| V_Uploads
    NginxIngress -->|location /pgadmin4/| C_PgAdmin

    C_Backend -->|Port 5432| C_DB
    C_Agents -->|Port 5432| C_DB
    C_Backend --> V_Uploads
    C_DB --> V_PGData
```

### 7.1 Nginx Ingress Dispatch Map

| Path Pattern             | Upstream Destination                        | Caching / Security Strategy                                                                                                               |
| :----------------------- | :------------------------------------------ | :---------------------------------------------------------------------------------------------------------------------------------------- |
| `/`                    | `landing_page:3000`                       | SSR / Static web assets.                                                                                                                  |
| `/portal`              | `frontend:3000`                           | Authenticated Next.js App Router app.                                                                                                     |
| `/portal/_next/static` | `frontend:3000`                           | Micro-cached static asset bundle.                                                                                                         |
| `/api/v1`              | `backend:5000`                            | Reverse proxy to NestJS REST API.                                                                                                         |
| `/django/`             | `agents:8000`                             | Proxied to Python Django AI Agents.                                                                                                       |
| `/uploads/`            | Direct Disk (`/usr/share/nginx/uploads/`) | Static asset delivery: 30-day cache, `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, strict CSP (`default-src 'none'`). |
|                          |                                             |                                                                                                                                           |
| `TCP 5432`             | `db:5432`                                 | Stream block proxy for direct CLI DB tunnels.                                                                                             |

### 7.2 Zero-Downtime Maintenance Flag Mechanism

The Nginx configuration inspects `/var/maintenance/maintenance.flag`.

* When present: Requests immediately return HTTP 503 with the styled `maintenance.html` fallback and `Retry-After: 300` headers.
* Server administration CLI:
  ```bash
  downtime on      # Touches /var/maintenance/maintenance.flag
  downtime off     # Removes the maintenance flag
  downtime status  # Returns current maintenance status
  ```

---

## 8. Security, Governance & Observability

### 8.1 Security Controls & Defense in Depth

- **HTTP Protection Headers**: Hardened with `Helmet` (Content-Security-Policy, X-Frame-Options, HSTS, DNS Prefetch Control).
- **Transport Security**: TLS 1.3 encryption with automated certificate renewal via Certbot.
- **Payload Sanitization**: NestJS `ValidationPipe` with `whitelist: true` and `forbidNonWhitelisted: true` preventing unauthorized parameter injection.
- **Rate Limiting**: NestJS `ThrottlerModule` configured on sensitive endpoints to prevent brute-force attacks.
- **Upload Hardening**: Uploaded resumes must be verified PDF MIME types, stored with UUID file paths, and served without script execution privileges.

### 8.2 Telemetry & Observability

- **Error Tracking**: Global Sentry SDK integration across both NestJS backend (`@sentry/nestjs`) and Next.js frontend, capturing full stack traces with environment context.
- **Structured Logging**: Winston JSON logging with colorized terminal outputs in development and Sentry transport sinks in production.
- **Audit Trails**: Full database change tracking via Sequelize timestamps and historical database snapshots in `backups/`.

---

## 9. Non-Functional Attributes Summary

| Metric                      | Target / Implementation                                                                                          |
| :-------------------------- | :--------------------------------------------------------------------------------------------------------------- |
| **Availability**      | 99.9% uptime during active campus placement season; automated container restarts (`restart: always`).          |
| **Response Time**     | API response $\le 150\text{ ms}$ for standard queries; $\le 800\text{ ms}$ for heavy clash analysis CTEs.    |
| **Throughput**        | Handles burst traffic during placement slot opening (thousands of concurrent student requests).                  |
| **Scalability**       | Stateless API and frontend containers horizontally scalable behind Nginx or AWS ALB.                             |
| **Backup & Recovery** | Automated database dump scripts (`db:backup:prod`) and verified dry-run migrations (`db:migrate:safe:prod`). |
