# EduMind AI — System Architecture

**Version:** 1.0 · **Date:** 2026-11-27
**Readers:** the team. Sections 1–3 are written in plain language — read them even if you are new to backend work.

---

## 1. Architecture in plain language

EduMind AI is a **modular monolith**: one backend application (not many small services), but internally divided into clearly separated layers, each of which may only talk to its neighbours.

Think of the system as four people in one office:

1. **The Frontend (React SPA)** — everything you see and click. It never touches the database or the ML models directly. It only asks the API for data and shows charts/tables.
2. **The API (FastAPI)** — the reception desk. It validates what you send (Pydantic), checks *who* you are (JWT) and *what you may do* (RBAC), then forwards the request to the right service.
3. **The Services layer** — the actual business brain: "compute attendance %", "create a student", "generate a risk alert". All rules live here, in testable Python functions, not in the routes and not in SQL strings.
4. **The Data layer (PostgreSQL + file store)** — the filing cabinet. SQLAlchemy writes/reads it; Alembic migrates its structure. Uploaded datasets and trained models live on disk; the database stores their metadata and hashes.

A **separate offline process** — the ML pipeline package — is the lab behind the office. It trains models on dataset versions, evaluates them, stores artifacts on disk and records results in the database. The API then *serves* those models. This separation is deliberate: training is slow, batch-oriented and resource-hungry; serving must be fast. Keeping them apart means a buggy experiment can never take the website down, and no experiment can silently change what users see — **production behaviour changes only when a human promotes a model version**.

```
                    ┌────────────────────────────────────────────────┐
                    │                 Browser (React SPA)            │
                    │  Student · Teacher · Institution · Super Admin │
                    └──────────────────────┬─────────────────────────┘
                                           │ HTTPS (JSON)
                    ┌──────────────────────▼─────────────────────────┐
                    │  Nginx (static files + reverse proxy /api)     │
                    └──────────────────────┬─────────────────────────┘
                                           │
┌───────────────┐          ┌───────────────▼──────────────────────────────┐
│  ML pipeline  │  writes  │                FastAPI application           │
│  (offline)    │─────────▶│  api routers → services → repositories       │
│  EDA · train  │  reads   │        auth · rbac · validation · audit      │
│  SHAP · drift │          └───────┬───────────────────────┬──────────────┘
└───────┬───────┘                  │                       │
        │                          ▼                       ▼
        │            ┌──────────────────────┐   ┌──────────────────────┐
        └───────────▶│  PostgreSQL          │   │  Artifact store      │
                     │  (system of record)  │   │  /data + /models     │
                     └──────────────────────┘   └──────────────────────┘
```

**Why a modular monolith and not microservices?** A 3–4 person student team over 6 months cannot afford distributed-systems overhead (service discovery, network failures, multi-service deployments). We get most of the benefits — clear boundaries, replaceable parts — by enforcing layer rules and keeping the prediction service an isolated module. If EduMind AI becomes a commercial SaaS, the prediction service and the import pipeline are the two seams most likely to be extracted first; the design anticipates that without paying for it now.

## 2. Layers and rules

| Layer | Location | May call | Must never |
|---|---|---|---|
| API routers | `backend/app/api/` | services | contain business rules; touch DB directly |
| Services | `backend/app/services/` | repositories, other services | know about HTTP (no Request/Response objects) |
| Repositories/models | `backend/app/models/`, `repositories/` | SQLAlchemy session | leak ORM objects into routers (Pydantic schemas at the boundary) |
| ML package | `ml/edumind_ml/` | DB (read-only for features), artifact store | be imported by the API at request time for training tasks |
| Frontend | `frontend/src/` | API via typed client | compute business facts (e.g., pass/fail) client-side |

Every table the API exposes is tenant-scoped: services inject `current_user.institution_id` into queries (see §6).

## 3. Component breakdown (backend)

```
backend/
├── app/
│   ├── main.py                 # app factory, middleware, router registration
│   ├── core/                   # config (env), security (bcrypt/JWT), logging, errors
│   ├── api/v1/                 # routers: auth, students, academics, attendance,
│   │                           # assessments, datasets, analytics, predictions,
│   │                           # risks, recommendations, interventions, reports,
│   │                           # models, monitoring, notifications, admin
│   ├── schemas/                # Pydantic request/response models
│   ├── services/               # business logic + RBAC checks + audit hooks
│   ├── repositories/           # SQLAlchemy query objects
│   ├── models/                 # ORM models (mirror of DATABASE_DESIGN.md)
│   └── reports/                # ReportLab PDF builders
├── alembic/                    # migrations
└── tests/                      # pytest (unit, integration, isolation, e2e-api)
```

Frontend (`frontend/src/`): `features/<domain>/` pages + components, `components/ui/` (design-system primitives: Button, Card, DataTable, StatCard, EmptyState, ConfirmDialog…), `lib/api.ts` (typed client generated from OpenAPI), `lib/auth.ts` (token storage + refresh interceptor), `routes/` (role-guarded router).

## 4. Key flows

### 4.1 Authentication (login → protected request)

```mermaid
sequenceDiagram
    participant UI as React SPA
    participant API as FastAPI /api/v1/auth
    participant DB as PostgreSQL

    UI->>API: POST /login {email, password}
    API->>DB: fetch user by email
    API->>API: bcrypt.checkpw (constant-time compare)
    alt valid + active
        API->>DB: store SHA-256(refresh_token), expiry 14d
        API-->>UI: access JWT (30 min) + Set-Cookie refresh token (HttpOnly, Secure, SameSite=Strict)
    else invalid / deactivated
        API-->>UI: 401 generic error (no user enumeration)
        API->>API: rate-limit counter per IP
    end
    UI->>API: GET /api/v1/students with Bearer access token
    API->>API: verify signature+exp → load claims (sub, role, institution_id, auth_version)
    API->>DB: validate active state + current role/scope/auth_version; query scoped by institution_id
    API-->>UI: 200 payload
```

Design decisions, in beginner terms:

- **Immediate revocation:** every authenticated request checks current account active state, role, institution and `auth_version` in the database (or an equivalently strongly invalidated cache). Deactivation or role/scope change increments `auth_version`, so an existing 30-minute JWT fails on its next request rather than remaining valid until expiry.
- **Refresh-cookie protection:** access tokens are held in memory by the SPA; refresh tokens are HttpOnly, Secure, SameSite=Strict cookies scoped to `/api/v1/auth`, rotated and hashed at rest. Refresh/logout use a CSRF token in a custom header and validate Origin/Referer. Nginx serves SPA and API from one origin; cookie auth is never enabled for arbitrary cross-origin callers.
- **Why opaque (random) refresh tokens stored hashed?** If the database leaks, raw refresh tokens cannot be replayed; rotation means a stolen token dies on first legitimate use, and reuse-detection kills the whole stolen family.
- **Why bcrypt?** Purpose-built password hashing, resistant to GPU cracking via configurable cost; we never invent our own crypto.

### 4.2 Prediction request (teacher opens risk board)

```mermaid
sequenceDiagram
    participant T as Teacher UI
    participant API as Predictions router
    participant SVC as PredictionService
    participant DB as PostgreSQL
    participant M as Loaded model + explainer

    T->>API: GET /api/v1/academic-risk?semester=..&subject=..
    API->>SVC: authorize (teacher of these students?)
    SVC->>DB: build S2 feature vectors (attendance, internals, history…)
    SVC->>M: model.predict_proba + shap_values
    SVC->>DB: persist predictions + risk_assessments (status=open)
    SVC-->>T: list {student_id, risk_level, risk_score, top_factors, model_version, limitations}
    T->>API: POST /academic-risk/{id}/acknowledge {note}
    API->>DB: update risk row + audit log
```

- Models are loaded **once per process** (lazy singleton keyed by `model_version_id`), never re-read per request.
- Feature vectors are rebuilt from the DB at request time — the system never stores a stale "prediction-ready" copy that could diverge from the truth.
- Every prediction row stores `features_snapshot` (JSONB) so any historical prediction can be re-explained even after the underlying records change.

### 4.3 Dataset import → training → promotion

```mermaid
flowchart LR
    A[Upload CSV/XLSX] --> B[Validate + quality report]
    B --> C{Admin approves?}
    C -- no --> X[Discard staging]
    C -- yes --> D[dataset_version vN<br/>immutable + SHA-256]
    D --> E[Preprocessing job<br/>versioned config]
    E --> F[Derived dataset version]
    F --> G[Train experiment<br/>MLflow run, seed, config hash]
    G --> H[model_version status=candidate]
    H --> I{Admin reviews metrics<br/>vs production baseline}
    I -- approve --> J[status=production<br/>audit log + notification]
    I -- reject --> K[status=archived]
```

## 5. Technology selection — why each piece

| Technology | Role | Why this and not an alternative |
|---|---|---|
| **FastAPI** | API framework | Async, Pydantic validation for free, auto OpenAPI docs (which also generate the frontend client), Python-only team friendliness |
| **PostgreSQL** | System of record | Real transactions, constraints, JSONB (feature snapshots, configs), window functions for analytics; SQLite is fine for a demo but silently tolerates schema drift we would later regret |
| **SQLAlchemy 2.x + Alembic** | ORM + migrations | Typed ORM with parameterized SQL everywhere (SQL-injection safe by construction); Alembic gives reviewable, replayable schema history |
| **React 19 + TypeScript + Vite** | SPA | Component model for dashboards; TypeScript catches contract bugs between API and UI; Vite = fast dev loop |
| **Tailwind CSS 4** | Styling | Design tokens in code, consistent spacing/typography, no runtime CSS framework |
| **Recharts** | Charts | Composable React charts — sufficient for histograms, heatmaps (as grid), trends; avoids D3 complexity |
| **React Hook Form + Zod** | Forms | Declarative validation mirroring backend Pydantic rules; Zod schemas shared via generated types |
| **scikit-learn** | ML core | Battle-tested baselines, Pipelines/ColumnTransformer enforce *fit-on-train-only* preprocessing (the leakage cure) |
| **XGBoost** | Strong learner | Consistently top performer on tabular educational data (see ML_STRATEGY references); native early stopping |
| **SHAP** | Explainability | Game-theoretic feature contributions with sound local accuracy properties; TreeExplainer is exact for tree ensembles |
| **MLflow** | Experiment tracking | Lightweight run/params/metrics/artifact store; compare experiments without a heavyweight platform |
| **Joblib** | Artifact persistence | Standard for sklearn/XGBoost pipelines (preprocessor + model in one object → no train/serve skew) |
| **Docker Compose + Nginx** | Deployment | One-command reproducible environment; Nginx serves the built SPA and proxies `/api` |
| **pytest / Vitest+RTL / Playwright** | Tests | Unit+integration (API), component tests (UI), browser e2e for the golden workflows |

Versions are pinned in `requirements*.txt` / lock files in Phase 1 (verified latest stable on 2026-11-27: FastAPI 0.165.x, SQLAlchemy 2.x, Pydantic 2.14.x, scikit-learn 1.9.x, XGBoost 3.4.x, SHAP 0.54.x, MLflow 3.18.x, React 19.3.x, Vite 8.x, Tailwind 4.3.x; TypeScript pinned at 5.9.x — see PROJECT_CHARTER D6).

## 6. Multi-tenancy & data isolation

- Every tenant-owned table carries `institution_id` (full list in `DATABASE_DESIGN.md` §7).
- Repositories accept an institution scope; services enforce it. A repository method that queries tenant data *requires* the scope parameter — there is no "unscoped fetch" API to misuse.
- `super_admin` bypasses scope explicitly via a `cross_institution=True` flag that always emits an audit log entry.
- Deep defence: a Phase 10 parametrized test suite hits **every list endpoint** with two seeded institutions and asserts zero cross-rows; Postgres Row-Level Security is documented as an optional hardening step, not a v1 dependency.
- Users belong to exactly one institution (super admin to none). Students can only ever query their own ids; teachers only students enrolled in subjects assigned to them.

## 7. API surface (v1)

Versioned REST under `/api/v1`, JSON, cursor/page pagination (`page`, `page_size` ≤ 100), whitelisted sort/filter fields, error envelope `{error:{code,message,details}}`, OpenAPI docs auto-generated.

| Prefix | Purpose |
|---|---|
| `/api/v1/auth` | register, login, refresh, logout, forgot/reset password, me |
| `/api/v1/institutions` | institution CRUD (super admin) |
| `/api/v1/departments` `/api/v1/courses` `/api/v1/subjects` `/api/v1/semesters` | academic structure CRUD |
| `/api/v1/students` `/api/v1/teachers` | people management, search, profiles, timelines |
| `/api/v1/attendance` | session marking, bulk import, percentages, trends |
| `/api/v1/assessments` `/api/v1/assignments` `/api/v1/examinations` | definitions + marks entry/imports + aggregates |
| `/api/v1/datasets` | upload, versions, column mapping, quality report, preprocessing jobs |
| `/api/v1/analytics` | EDA statistics + chart datasets (histograms, correlation, trends) |
| `/api/v1/predictions` | per-student predictions, what-if simulation |
| `/api/v1/academic-risk` | risk board, acknowledgement workflow |
| `/api/v1/recommendations` `/api/v1/interventions` | rule outputs + intervention lifecycle/outcomes |
| `/api/v1/reports` | generate/download the 7 PDF report types |
| `/api/v1/models` | registry, promote/archive (approval flow) |
| `/api/v1/monitoring` | drift snapshots, prediction distributions |
| `/api/v1/notifications` `/api/v1/audit-logs` | centre + immutable audit viewer |

Rate limiting (slowapi) on `/auth/login` and file-upload endpoints. Full per-endpoint contracts are written as the routers are implemented; OpenAPI is the single source of truth for the frontend client.

## 8. Data-flow diagrams (thesis artefacts)

**DFD Level 0 (context):** External entities Student, Teacher, Institution Admin, Super Admin interact with EduMind AI (process 0); data stores are the PostgreSQL DB and the artifact store; flows: academic records in, dashboards/predictions/reports out.

**DFD Level 1:**

```mermaid
flowchart TB
    T([Teacher]) -->|marks, attendance| P1(1.0 Record management)
    A([Admin]) -->|CSV/XLSX| P2(2.0 Import & validation)
    P2 --> D1[(Academic records)]
    P1 --> D1
    D1 --> P3(3.0 EDA engine)
    D1 --> P4(4.0 ML training pipeline)
    P4 --> D2[(Model registry + artifacts)]
    D1 --> P5(5.0 Prediction & risk service)
    D2 --> P5
    P5 --> D3[(Predictions & risk assessments)]
    D3 --> P6(6.0 Recommendation engine)
    P6 --> D4[(Interventions & outcomes)]
    T -->|acknowledge / act| P6
    P3 --> V1[EDA views]
    P5 --> V2[Risk board / student view]
    D4 --> P7(7.0 Reporting) --> V3[PDF reports]
    S([Student]) --> V2
```

## 9. Security architecture (summary)

- Passwords: bcrypt (cost 12); reset tokens: single-use, 15 min, hashed at rest.
- Tokens: HS256 access 30 min, current account/role/scope/auth-version checked on every request; opaque refresh 14 d, HttpOnly/Secure/SameSite=Strict cookie, path-scoped, rotation + family revocation; CSRF header token + Origin/Referer validation on cookie-auth endpoints; secrets from env only.
- Transport: Nginx TLS termination (self-signed in dev, proper cert in deployment).
- Input: Pydantic at the boundary + whitelisted sort/filter fields + parameterized SQL.
- Uploads: extension + magic-byte check, 10 MB cap, randomized names, quarantine on validation failure.
- Headers: HSTS, X-Content-Type-Options, X-Frame-Options DENY, CSP (script-src 'self').
- Audit: append-only `audit_logs` for auth events, sensitive reads (cross-institution, risk ack, report download), import/promotion actions.
- CORS: explicit origin allow-list from env; credentials mode restricted. Public registration cannot select role/institution privilege: it creates only student accounts through institution-issued/invited flows. Staff roles are provisioned by authorized admins and super-admin accounts only by a platform-controlled process.

### 9.1 Authorization checks by role

- **Student:** authenticate and verify resource ownership for each profile/record/prediction/report; self-service only. No peer enumeration, teaching actions, imports or registry access.
- **Teacher:** verify active teacher record, same institution, current subject/semester assignment and enrollment before viewing or changing attendance/marks; class risk/intervention/report access only for those assigned cohorts. Similarity results remain same-institution and same-cohort; identities are never returned.
- **Institution admin:** verify active admin role and tenant scope for institution academic CRUD, user provisioning, imports, institution reports and permitted promotion approvals. Never cross institution or manage super-admin accounts.
- **Super admin:** platform actions require explicit permission; cross-institution access/write requires a reason-coded path and audit event. No implicit impersonation.

These are enforced in API dependencies and service methods, not only in UI routes. Tenant foreign keys also constrain relationships in the database (`DATABASE_DESIGN.md` §11).

Full checklist executed in Phase 10 (see `ACCEPTANCE_CRITERIA.md` §Phase 10).

## 10. Deployment view

```mermaid
flowchart LR
    subgraph docker compose
        NG[Nginx :80/443] --> API[FastAPI + Uvicorn :8000]
        NG --> SPA[static SPA build]
        API --> PG[(postgres:17 :5432)]
        API --> MLF[(MLflow :5000 optional)]
        CRON[Scheduler job] -->|weekly snapshots| API
    end
    VOL[(volumes: pgdata, uploads, models, mlruns)]
    PG --- VOL
```

- `docker compose up` brings up db, api, web (nginx), optional mlflow. `.env` holds secrets (never committed; `.env.example` documents every key).
- Backups: nightly `pg_dump` + artifact tar to a mounted volume; documented restore runbook in Phase 11.
- Environments: `dev` (hot reload), `staging` (= compose, on demo machine), `prod` (same image, stronger secrets/TLS).

## 11. Architectural decision log (ADR summary)

| # | Decision | Rationale | Alternatives rejected |
|---|---|---|---|
| ADR-1 | Modular monolith | Team size, timeline, single deployable | Microservices (operational cost), Django (team knows FastAPI patterns better; less explicit validation) |
| ADR-2 | Offline training + served artifacts | Protects uptime; human-gated promotion changes behaviour | In-app training endpoints for v1 production path |
| ADR-3 | Service-layer RBAC + institution scope | Testable without HTTP; uniform enforcement | DB-level RLS only (kept as optional hardening) |
| ADR-4 | Opaque hashed refresh tokens | Replay-resistant, revocable | Long-lived JWTs (unrevocable) |
| ADR-5 | JSONB snapshots for predictions/configs | Historical re-explanation without denormalized columns | Wide fixed columns (schema churn) |
| ADR-6 | Recharts over Matplotlib-in-API | Interactive dashboards, small payloads | Server-rendered PNGs (static, heavy) — Matplotlib/Seaborn remain for thesis notebooks |
| ADR-7 | TypeScript 5.9 pin | Ecosystem maturity vs 7.x native port | TS 7.0.x (revisit D6) |
