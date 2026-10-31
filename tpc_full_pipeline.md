# 🚀 CAMC Pipeline & Infrastructure (`tpc-pipeline`)

This repository is the central orchestration, infrastructure-as-code, and gateway layer for the **Career Advancement & Management Center (CAMC)** platform (IIT Indore). It binds the microservices, sets up reverse-proxy routing, manages SSL termination, provides database persistence with vector extensions, and manages deployment lifecycles.

---

## 📌 1. Architecture Overview

```mermaid
graph TD
    Client["Client Request (Port 80 / 443)"] --> Nginx["Nginx Reverse Proxy & Gateway<br/>(Rate Limiting, SSL, Cache, Maintenance Flag)"]

    subgraph OrchestratedServices["Docker Compose Services"]
        Landing["landing_page (Next.js)<br/>Port 3000 | Path: /"]
        Frontend["frontend (Next.js App Router)<br/>Port 3000 | Path: /portal"]
        Backend["backend (NestJS API)<br/>Port 5000 | Path: /api/v1"]
        Agents["agents (Django + LangChain)<br/>Port 8000 | Path: /django/"]
        PGAdmin["pgadmin (pgAdmin4)<br/>Port 80 -> 8888 | Path: /pgadmin4/"]
        DB[("pgdb: PostgreSQL 17 + pgvector<br/>Port 5432 (Stream Proxy)")]
    end

    subgraph Volumes["Host Storage & Mounts"]
        V_PG["local-pgdata (PostgreSQL Tables & Vectors)"]
        V_Uploads["./tpc-backend/uploads (PDF Resumes, Policies, JDs)"]
        V_Certs["/etc/letsencrypt (Certbot TLS Certificates)"]
        V_State["nginx-state (/var/maintenance/maintenance.flag)"]
    end

    Nginx -->|/| Landing
    Nginx -->|/portal| Frontend
    Nginx -->|/api/v1| Backend
    Nginx -->|/django/| Agents
    Nginx -->|/pgadmin4/| PGAdmin
    Nginx -->|/uploads/| V_Uploads
    Nginx -->|TCP 5432| DB

    Backend --> DB
    Agents --> DB
    DB --> V_PG
    Nginx -.-> V_Certs
    Nginx -.-> V_State
```

---

## 🧭 2. Ingress & Reverse Proxy Routing Table

All external HTTP/HTTPS traffic enters via Nginx and is dispatched based on the path prefix:

| Path Pattern             | Upstream Service          | Container & Port              | Description                                               |
| :----------------------- | :------------------------ | :---------------------------- | :-------------------------------------------------------- |
| `/`                    | `landing_page_upstream` | `landing_page:3000`         | Public landing page (institue stats, recruiter inquiries) |
| `/portal`              | `frontend_upstream`     | `frontend:3000`             | Authenticated Next.js operations portal                   |
| `/portal/_next/static` | `frontend_upstream`     | `frontend:3000`             | Next.js static chunks (micro-cached via Nginx `STATIC`) |
| `/api/v1`              | `backend_upstream`      | `backend:5000`              | Core NestJS REST API                                      |
| `/django/`             | `agents_upstream`       | `agents:8000`               | Python Django AI Agent service (RAG & Text-to-SQL)        |
| `/uploads/`            | *Direct Disk*           | `/usr/share/nginx/uploads/` | Static files (resumes, JDs, policies) with 30-day cache   |
| `/pgadmin4/`           | `pgadmin_upstream`      | `pgadmin:80`                | Web-based database management console                     |
| `TCP 5432`             | `db:5432`               | Stream proxy                  | TCP passthrough for direct database client connections    |

---

## 🛡️ 3. Smart Rate Limiting & Campus NAT Protection

Nginx incorporates **Geo- and Identity-Aware Rate Limiting** to prevent hostel/lab IP collisions:

```
                                Incoming Request
                                       │
                    ┌──────────────────┴──────────────────┐
                    ▼                                     ▼
         Has Cookie / JWT Token?                No Token (Pre-Login / Guest)
                    │                                     │
                    ▼                                     ▼
        Key = Student's Unique JWT               Check Client Network ($campus_network)
        Bucket = "user_quota"                             │
        Limit = 25 req/s (burst 50)             ┌─────────┴─────────┐
                                                ▼                   ▼
                                           Campus Network      Outside Internet
                                                │                   │
                                                ▼                   ▼
                                       Key = Cookie (tpc_did)   Key = IP Address
                                       Limit = 15 r/s (b: 30)   Limit = 5 r/s (b: 10)
```

- **Logged-In Students/Staff (`user_quota`)**: Keyed on JWT access token (`$cookie_accessToken` or `Authorization: Bearer`). Each student gets their **own isolated 25 req/s (burst 50)** quota.
- **Campus Pre-Login (`campus_device_quota`)**: Automatic browser identification via `ngx_http_userid_module` (`tpc_did` cookie). Lab/hostel students on the same NAT IP do not block each other.
- **Outside Unauthenticated (`outside_unauth_quota`)**: Strict **5 req/s (burst 10)** limit per external IP to prevent scraping and bot flooding.
- **Standardized Error Handling**: Exceeded limits return HTTP 429 with JSON payload (`@rate_limited`).

---

## ⚡ 4. Quickstart: Local Development Setup

### Prerequisites

- Docker Engine $\ge 24.0$ & Docker Compose v2
- Domain configuration or local `/etc/hosts` pointing to `dev.domain`

### Step 1: Clone & Configure Environment

```bash
git clone https://github.com/web-team-iiti-gymkhana/tpc-pipeline.git
cd tpc-pipeline
```

### Step 2: Spin Up the Stack

Development uses `docker-compose.dev.yml` (pulls `develop` branch tags from GHCR):

```bash
# Start all containers in background
docker compose -f docker-compose.dev.yml up -d

# Check live logs
docker compose -f docker-compose.dev.yml logs -f

# Check container status
docker compose -f docker-compose.dev.yml ps
```

### Step 3: Access Services

- **Landing Page**: `https://dev.domain` (or `http://localhost:3000`)
- **Portal**: `https://dev.domain/portal`
- **Backend API Docs (Swagger)**: `https://dev.domain/api/v1`
- **pgAdmin**: `https://dev.domain/pgadmin4/` (Default port: `8888`)

---

## 🚢 5. Production Environment & Compose Files

| Compose File                | Intended Environment  | Image Source / Tags            | SSL / Nginx Config                           |
| :-------------------------- | :-------------------- | :----------------------------- | :------------------------------------------- |
| `docker-compose.prod.yml` | Production            | GHCR `main` branch images    | `nginx.conf` + Let's Encrypt Certbot certs |
| `docker-compose.dev.yml`  | Staging / Development | GHCR `develop` branch images | `nginx.dev.conf` + custom/dev certs        |
| `docker-compose.http.yml` | Bootstrap / Staging   | GHCR `main` images           | `nginx.http.conf` (Port 80 only, no SSL)   |

---

## 🗄️ 6. Database Architecture (`pgdb`)

- **Base Image**: `pgvector/pgvector:pg17` (PostgreSQL 17 with integrated vector extension support).
- **Multi-Database Bootstrapping**: `postgresql/init-django-db.sh` runs automatically on volume creation:
  - Initializes the primary database (`POSTGRES_DB`) for the NestJS backend.
  - Provisions an isolated secondary database (`POSTGRES_DB_DJANGO`) for the Django AI agent service.
- **Tuning**: Custom parameters configured in `postgresql.conf` (shared buffers, work memory, max connections).
- **Host Storage**: Relational data persists in named volume `local-pgdata`.

---

## 🛠️ 7. Operational Scripts Runbook (`scripts/`)

All scripts reside in the `scripts/` directory:

```bash
chmod +x scripts/*
```

### 1. Instant Maintenance Mode (`scripts/downtime`)

Toggles an immediate maintenance screen via Nginx state flag without stopping containers:

```bash
# Enable Maintenance Mode (Serves maintenance.html with HTTP 503)
./scripts/downtime on

# Disable Maintenance Mode
./scripts/downtime off

# Check Current Status
./scripts/downtime status
```

### 2. Zero-Downtime Redeployment (`scripts/master-redeploy.sh`)

Pulls updated images from GitHub Container Registry and performs a graceful rolling container restart without terminating the database or dropping SSL connections:

```bash
bash scripts/master-redeploy.sh
```

### 3. Automated Database Backups & Restoration

```bash
# Manual Backup (Outputs compressed dump to /home/rojgar/db_backups/)
bash scripts/db_backup.sh

# Restore from a Backup Dump
bash scripts/restore_db.sh <path_to_dumpfile.dump.gz>
```

### 4. Recommended Production Cron Jobs

```crontab
# Weekly Docker cleanup (Sunday at 03:00)
0 3 * * 0 docker system prune -af >> /var/log/docker_cleanup.log 2>&1

# Automated Postgres backup (Every 12 hours)
10 */12 * * * /home/rojgar/tpc_portal/scripts/db_backup.sh >> /var/log/db_backup.log 2>&1
```

---

## 🔐 8. Exhaustive Environment Variables Reference

The pipeline relies on a unified root `.env` file that Docker Compose injects into individual service containers. The variables are grouped below by component and functional responsibility:

### 8.1 PostgreSQL Database Container (`pgdb`)

These variables control the initial bootstrapping of the containerized PostgreSQL 17 engine when the storage volume (`local-pgdata`) is created:

| Variable              | Default / Example | Consumed By | Purpose & Notes                                                |
| :-------------------- | :---------------- | :---------- | :------------------------------------------------------------- |
| `POSTGRES_USER`     | `txxx`          | `pgdb`    | Superuser role created on PostgreSQL container initialization. |
| `POSTGRES_PASSWORD` | `[Secret]`      | `pgdb`    | Password assigned to the superuser role.                       |
| `POSTGRES_DB`       | `tpc_prod`      | `pgdb`    | Initial primary database created inside PostgreSQL.            |

### 8.2 pgAdmin 4 Administration Console (`pgadmin`)

Configures the initial administrative credentials for the web-based pgAdmin dashboard accessible at `/pgadmin4/`:

| Variable                     | Default / Example    | Consumed By | Purpose & Notes                        |
| :--------------------------- | :------------------- | :---------- | :------------------------------------- |
| `PGADMIN_DEFAULT_EMAIL`    | `admin@iiti.ac.in` | `pgadmin` | Login email for pgAdmin4 dashboard.    |
| `PGADMIN_DEFAULT_PASSWORD` | `[Secret]`         | `pgadmin` | Login password for pgAdmin4 dashboard. |

### 8.3 NestJS Backend Database Connection (`backend`)

Configures Sequelize ORM and the PostgreSQL client inside the Node.js backend:

| Variable         | Default / Example | Consumed By          | Purpose & Notes                                                         |
| :--------------- | :---------------- | :------------------- | :---------------------------------------------------------------------- |
| `DB_NAME`      | `tpc_prod`      | `backend`          | Database targeted by Sequelize ORM for runtime tables.                  |
| `PROD_DB_NAME` | `tpc_prod`      | `backend`, scripts | Production database name referenced by migration and backup scripts.    |
| `DB_USERNAME`  | `postgres`      | `backend`          | Role name used by NestJS to authenticate against PostgreSQL.            |
| `DB_PASSWORD`  | `[Secret]`      | `backend`          | Password used by NestJS to authenticate against PostgreSQL.             |
| `DB_HOST`      | `db`            | `backend`          | Hostname of the Postgres container on the shared Docker bridge network. |
| `DB_PORT`      | `5432`          | `backend`          | Port on which the database container listens.                           |

### 8.4 Next.js App Router Subpath Routing (`frontend`)

The authenticated portal operates under the `/portal` subpath behind Nginx:

| Variable                     | Default / Example | Consumed By  | Purpose & Notes                                                                          |
| :--------------------------- | :---------------- | :----------- | :--------------------------------------------------------------------------------------- |
| `NEXT_PUBLIC_BASE_PATH`    | `"/portal"`     | `frontend` | Informs Next.js App Router of its URL subpath mount behind Nginx.                        |
| `NEXT_PUBLIC_ASSET_PREFIX` | `"/portal"`     | `frontend` | Prepends `/portal` to all static JS/CSS chunk requests (`/portal/_next/static/...`). |

### 8.5 JWT & Session Authentication Secrets (`backend`, `frontend`)

Cryptographic secrets used to sign and verify JSON Web Tokens (JWT) across user roles:

| Variable               | Default / Example                                | Consumed By  | Purpose & Notes                                                                          |
| :--------------------- | :----------------------------------------------- | :----------- | :--------------------------------------------------------------------------------------- |
| `RECRUITER_SECRET`   | `[Secret]`                                     | `backend`  | Secret key used to sign and verify JWTs for corporate recruiter accounts.                |
| `USER_SECRET`        | `[Secret]`                                     | `backend`  | Secret key used to sign and verify JWTs for students, coordinators, faculty, and admins. |
| `NEXT_PUBLIC_SECRET` | `[Secret]`                                     | `frontend` | Public shared secret for client-side cryptographic handshakes and validation.            |
| `NEXTAUTH_URL`       | `https://placement.iiti.ac.in/portal/api/auth` | `frontend` | Canonical callback URL required by NextAuth.js for session validation.                   |

### 8.6 Communications & Automated Email Dispatch (`backend`)

Configures Nodemailer for transactional emails (round promotion, offer release, passwordless links):

| Variable            | Default / Example                                       | Consumed By | Purpose & Notes                                                                                   |
| :------------------ | :------------------------------------------------------ | :---------- | :------------------------------------------------------------------------------------------------ |
| `MAIL_USER`       | `placement@iiti.ac.in`                                | `backend` | Institute SMTP account email address used as the sender identity.                                 |
| `MAIL_PASSWORD`   | `[Secret]`                                            | `backend` | App-specific password for the SMTP user account.                                                  |
| `DEFAULT_MAIL_TO` | `placement@iiti.ac.in`                                | `backend` | Fallback administrator address for system alerts and bounce notifications.                        |
| `APP_NAME`        | `Career Advancement and Mentoring Centre, IIT Indore` | `backend` | Formal institutional name embedded in email templates and system alerts.                          |
| `SEND_MAIL`       | `true`                                                | `backend` | Boolean toggle (`true`/`false`). Set to `false` in development to suppress outbound emails. |

### 8.7 Google Cloud OAuth 2.0 (`backend`)

Enforces institutional Single Sign-On (SSO) for `@iiti.ac.in` email accounts:

| Variable                 | Default / Example                    | Consumed By | Purpose & Notes                                                              |
| :----------------------- | :----------------------------------- | :---------- | :--------------------------------------------------------------------------- |
| `GOOGLE_CLIENT_ID`     | `666...apps.googleusercontent.com` | `backend` | Google Cloud Web Client ID registered under the institute developer console. |
| `GOOGLE_CLIENT_SECRET` | `[Secret]`                         | `backend` | Google Cloud OAuth Client Secret paired with the client ID.                  |

### 8.8 Public Origins, Storage & Network Resolvers

Establishes the public URLs and file paths used by both client browsers and server-side redirects:

| Variable                     | Default / Example                       | Consumed By            | Purpose & Notes                                                                          |
| :--------------------------- | :-------------------------------------- | :--------------------- | :--------------------------------------------------------------------------------------- |
| `BACKEND_URL`              | `https://placement.iiti.ac.in`        | `backend`            | Backend root URL used for server-side link generation and callbacks.                     |
| `FRONTEND_URL`             | `https://placement.iiti.ac.in/portal` | `backend`            | Destination portal URL for redirecting authenticated users post-OAuth.                   |
| `NEXT_PUBLIC_BACKEND_URL`  | `https://placement.iiti.ac.in`        | `frontend`           | Public backend API origin injected into browser Axios/fetch requests.                    |
| `NEXT_PUBLIC_FRONTEND_URL` | `https://placement.iiti.ac.in`        | `frontend`           | Public frontend origin used for client-side route redirects.                             |
| `UPLOAD_DIR`               | `"uploads/"`                          | `backend`, `nginx` | Directory relative to app root where uploaded student resumes, policies, and JDs reside. |

### 8.9 Bot Defense (reCAPTCHA) & Telemetry (Sentry)

Shields public forms from spam bots and streams application health telemetry:

| Variable                           | Default / Example | Consumed By               | Purpose & Notes                                                                   |
| :--------------------------------- | :---------------- | :------------------------ | :-------------------------------------------------------------------------------- |
| `RECAPTCHA_SECRET`               | `6L...`         | `backend`               | Server-side Google reCAPTCHA secret key for verifying token authenticity.         |
| `NEXT_PUBLIC_RECAPTCHA_SITE_KEY` | `6Led...`       | `frontend`              | Client-side site key injected into public inquiry and recruiter forms.            |
| `SENTRY_DSN`                     | `https://...`   | `backend`, `frontend` | Sentry project Data Source Name URL for full-stack error tracking and APM traces. |

---

### 8.10 TPC Agents & Django AI Engine (`agents`)

The AI agent microservice utilizes two database connections (an internal state/vector DB and a read-only portal DB), along with dual LLM provider endpoints:

#### A. Django Security & Host Filters

| Variable                        | Default / Example                         | Consumed By | Purpose & Notes                                                                 |
| :------------------------------ | :---------------------------------------- | :---------- | :------------------------------------------------------------------------------ |
| `DJANGO_SECRET_KEY`           | `[Secret]`                              | `agents`  | Secret cryptographic key used for Django session signing and CSRF tokens.       |
| `DJANGO_DEBUG`                | `False`                                 | `agents`  | Boolean flag. Must remain `False` in production to prevent stack trace leaks. |
| `DJANGO_ALLOWED_HOSTS`        | `placement.iiti.ac.in,localhost,agents` | `agents`  | Comma-separated list of valid HTTP `Host` headers accepted by Django.         |
| `DJANGO_CSRF_TRUSTED_ORIGINS` | `https://placement.iiti.ac.in`          | `agents`  | Explicit origins trusted by Django for cross-origin POST requests.              |

#### B. Django Internal Database (`pgvector-db`)

Dedicated database for Agent 1 (RAG FAQ system), chat conversation traces, and Chroma/pgvector semantic embeddings:

| Variable               | Default / Example | Consumed By          | Purpose & Notes                                                               |
| :--------------------- | :---------------- | :------------------- | :---------------------------------------------------------------------------- |
| `POSTGRES_DB_DJANGO` | `pgvector-db`   | `agents`, `pgdb` | Name of the internal database created automatically by `init-django-db.sh`. |
| `POSTGRES_HOST`      | `db`            | `agents`           | Hostname of the Postgres container within Docker network.                     |
| `POSTGRES_PORT`      | `5432`          | `agents`           | Port of the internal Postgres container.                                      |

#### C. Main Portal Database Connection (Read-Only Text-to-SQL Agent)

Credentials used by Agent 2 (Two-Phase Text-to-SQL Agent) to introspect schemas and query placement records:

| Variable               | Default / Example | Consumed By | Purpose & Notes                                               |
| :--------------------- | :---------------- | :---------- | :------------------------------------------------------------ |
| `POSTGRES_DB_NESTJS` | `tpc_prod`      | `agents`  | Target database name of the main NestJS portal.               |
| `NESTJS_DB_HOST`     | `db`            | `agents`  | Hostname to connect to the main portal database.              |
| `NESTJS_DB_PORT`     | `5432`          | `agents`  | Port of the main portal database.                             |
| `NESTJS_DB_USER`     | `txxx`          | `agents`  | Database user for executing read-only analytical SQL queries. |
| `NESTJS_DB_PASSWORD` | `[Secret]`      | `agents`  | Password for the analytical SQL user.                         |

#### D. LLM Inference Providers & Model Configuration

Connects the agents to cloud LLM backends (Groq for rapid reasoning and Google Gemini for SQL synthesis):

| Variable           | Default / Example                  | Consumed By | Purpose & Notes                                                         |
| :----------------- | :--------------------------------- | :---------- | :---------------------------------------------------------------------- |
| `GROQ_API_KEY`   | `gsk_...`                        | `agents`  | API key for authenticating with the Groq inference cloud.               |
| `GROQ_BASE_URL`  | `https://api.groq.com/openai/v1` | `agents`  | OpenAI-compatible API base endpoint exposed by Groq.                    |
| `GROQ_MODEL`     | `openai/gpt-oss-120b`            | `agents`  | Foundation model powering Agent 1 (RAG) and Agent 2 (Clarifier HITL).   |
| `GEMINI_API_KEY` | `AIza...`                        | `agents`  | Google AI Studio API key for Gemini model access.                       |
| `GEMINI_MODEL`   | `gemini-3.8-flash`               | `agents`  | Multimodal / fast model driving Agent 2 (SQL Generation and Execution). |

---

## 🤝 9. Contributing Guidelines

1. **Keep Parity**: Always update `nginx.dev.conf` whenever editing `nginx.conf`.
2. **Never Commit Secrets**: Ensure `.env` is ignored by `.gitignore`.
3. **Test Ingress Routing**: Verify that all path prefixes (`/`, `/portal`, `/api/v1`, `/django/`, `/uploads/`) resolve with proper headers before merging.
4. **Volume Integrity**: Never modify host upload paths (`tpc-backend/uploads`) directly without checking file ownership and permissions (`chmod 755`).
