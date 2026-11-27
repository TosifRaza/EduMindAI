# EduMind AI — Software Requirements Specification (SRS)

**Version:** 1.1 · **Date:** 2026-11-28 · **Standard:** adapted IEEE 830 / ISO 29148
**Companion docs:** `PROJECT_CHARTER.md` (scope, ethics), `SYSTEM_ARCHITECTURE.md` (how it will be built), `ML_STRATEGY.md` (intelligence layer).

---

## 1. Introduction

### 1.1 Purpose
Specify the functional and non-functional requirements of EduMind AI v1 so that the 3–4 member team, the academic guide and any future maintainer share one verifiable definition of behaviour. Each requirement has a stable ID used by TASKS.md, test names and the acceptance-criteria document.

### 1.2 Scope
EduMind AI ingests academic records (demographics, prior results, attendance, assignments, internal assessments), stores them in a multi-tenant PostgreSQL schema, trains and serves validated ML models over them, and exposes role-specific dashboards, explainable risk outputs, what-if simulation, rule-based recommendations, descriptive intervention tracking and PDF reports.

### 1.3 Definitions
- **CIE/SEE:** Continuous Internal Evaluation / Semester End Examination (Indian university pattern).
- **Prediction scenario:** the set of features available at the named cutoff event: S1 end of teaching week 4 before graded assessments; S2 after first assignment and first internal results are released, before the next assessment; S3 after all CIE/midterm results are released, before the first SEE paper. Full event definitions are in `RESEARCH_METHODOLOGY.md` §5.1.
- **Risk output:** either institution-policy-based advisory triage or supervised prediction of an actual future outcome band. The two have separate provenance and evaluation; an alert requires educator review and is never a verdict.
- **Institution isolation:** every tenant-owned row carries `institution_id`; a user's queries are constrained to it.

### 1.4 User classes
| Class | Role key | Description | Privileges (summary) |
|---|---|---|---|
| Super Administrator | `super_admin` | Platform operator | Manage institutions, all users, model registry, audit logs, platform config |
| Institution Administrator | `institution_admin` | College/school admin | Full CRUD within own institution, imports, reports, approve model promotion |
| Teacher | `teacher` | Faculty member | Own assigned subjects/students: attendance entry, marks entry, class analytics, risk triage, interventions, reports |
| Student | `student` | Learner | Own profile, attendance, marks, own predictions + recommendations, study planner |

### 1.6 Authorization rules (required for every request)

| Role | Allowed scope and actions | Explicit limits |
|---|---|---|
| Student | Read/update permitted own profile fields; read own attendance, marks, academic history, predictions, recommendations, planner and own reports; manage own planner items. | Cannot enumerate peers, access class analytics, acknowledge risk alerts, change marks/attendance, import data, manage users, or access model registry. Object ownership is checked in the service for every resource ID. |
| Teacher | Read students enrolled in currently assigned subjects/semesters; enter/correct attendance and assessment data for those assignments; view class analytics/risk board; acknowledge/resolve alerts; create interventions/recommendations; run permitted what-if and same-cohort similarity views; generate allowed class/student reports. | Cannot access unassigned subjects, administer accounts/institution settings, approve/promote production models, or cross institution boundaries. Sensitive read/action events are audited. |
| Institution administrator | Manage academic structure, staff/student accounts and imports within own institution; view institution-level analytics/reports; configure grading/attendance policy; approve institution model promotion only where the deployment's model governance permits it. | Cannot manage another institution or super-admin; cannot bypass student/teacher tenant constraints; all writes and model approvals are audited. |
| Super administrator | Manage institutions and platform-level accounts/configuration; inspect platform registry and audit records; perform cross-institution support only through an explicit reason-coded, audited path. | No implicit student impersonation; cross-tenant reads/writes are separately authorized and logged. Super-admin account has no institution scope. |

All roles are revalidated against current server-side account state on every request. UI route guards are convenience only and never replace API authorization.

### 1.5 Constraints and dependencies
- Stack is fixed per `PROJECT_CHARTER.md` §4 of the master brief (React/TS, FastAPI, PostgreSQL, scikit-learn/XGBoost/SHAP/MLflow).
- DPDP Act 2023 and Rules 2025 have phased commencement. This is a privacy-by-design plan, not a compliance certification or legal conclusion. No blanket consent or exemption claim is made: assess the actual use, date, applicable child provisions and any prescribed exemption. The commencement dates and the 2025 Rules corrigendum / 2026 Removal of Difficulties Order are summarized in `RESEARCH_METHODOLOGY.md` §11.1. Do not process real student data until institutional authorization and qualified privacy/legal review approve the purpose, notice/consent approach, retention and safeguards.
- Public datasets used in development carry their own licences (UCI Student Performance — citation-required academic use; OULAD — CC BY 4.0); the synthetic generator is original code.

## 2. Overall Description

### 2.1 Product perspective
A modular monolith: one FastAPI application (API + services), one React SPA, one PostgreSQL database, an offline ML pipeline package sharing the same database and artifact store, deployed via Docker Compose with Nginx.

### 2.2 Operating environment
Modern browsers (last 2 versions), Docker Engine ≥ 26 + Compose v2 on the demo machine, Python 3.12, Node 24 (build only).

### 2.3 High-level use cases
| UC | Actor | Goal |
|---|---|---|
| UC-1 | Institution admin | Register institution, configure grading scheme, enrol teachers/students |
| UC-2 | Teacher | Enter/import attendance and marks for assigned subjects |
| UC-3 | Institution admin | Upload CSV/Excel dataset, map columns, review quality report, approve import |
| UC-4 | ML engineer (offline) | Run EDA, train models for a dataset version, compare experiments, promote a model |
| UC-5 | Teacher | View class risk board, open a student explanation, acknowledge alert, record intervention |
| UC-6 | Teacher | Run what-if simulation for a student, print report |
| UC-7 | Student | View own performance, predicted outcome (with limitations note), recommendations, study planner |
| UC-8 | Super admin | Inspect model registry, approve/candidate/archive versions, read audit trail |
| UC-9 | Admin/Teacher | Generate and download PDF reports |

## 3. Functional Requirements

Priority: **M** = must (v1 blocker), **S** = should, **C** = could (de-scope ladder).

### 3.1 Authentication & user management (AUTH)
| ID | Requirement | Pri |
|---|---|---|
| FR-AUTH-01 | Public registration creates only a student account for a valid institution-issued/invitation flow; role and institution scope are server-derived and cannot be supplied or elevated by the registrant. Teacher/admin/super-admin accounts are provisioned by authorized administrators; passwords are hashed with bcrypt (cost ≥ 12). | M |
| FR-AUTH-02 | Login returns a short-lived JWT access token (30 min, HS256, claims: sub, role, institution_id, auth_version, jti) and opaque refresh token. Refresh token is stored only as SHA-256 hash in the server; browser receives it only in `HttpOnly; Secure; SameSite=Strict; Path=/api/v1/auth` cookie (no localStorage). SPA/API share origin through Nginx. | M |
| FR-AUTH-03 | Refresh rotation: each refresh token usable once; presenting a previously used token revokes the family and writes an audit log. Cookie-based refresh/logout endpoints require CSRF token in a custom header plus Origin/Referer validation; SameSite is defense-in-depth, not the only CSRF control. | M |
| FR-AUTH-04 | Logout revokes the presented refresh token, clears the cookie with matching attributes, and requires CSRF validation. “Log out all sessions” revokes all user token families. | M |
| FR-AUTH-05 | Password reset via single-use, 15-minute token; in v1 the link is delivered through a pluggable notifier (dev: logged to console) | S |
| FR-AUTH-06 | Profile management: change password (re-auth required), update display name; email change requires password confirmation | S |
| FR-AUTH-07 | Authorized institution admin may activate/deactivate users within own institution; super admin may manage platform accounts. Every authenticated request checks current `is_active`, role, institution scope and `auth_version` against server-side account state; deactivation/role change increments `auth_version`, so it takes effect on the next request and does not wait for the 30-minute JWT expiry. | M |
| FR-AUTH-08 | Login rate limiting: max 5 failed attempts/min/IP, then HTTP 429 | M |
| FR-AUTH-09 | Role model: `super_admin`, `institution_admin`, `teacher`, `student`; server-side role and resource authorization checks apply at service boundaries. Exact allowed actions are in SRS §1.6 and `SYSTEM_ARCHITECTURE.md` §9.1. | M |
| FR-AUTH-10 | Every authenticated request resolves the actor's institution scope; `super_admin` may operate cross-institution but every such access writes an audit log entry | M |

### 3.2 Student & teacher management (STM)
| ID | Requirement | Pri |
|---|---|---|
| FR-STM-01 | Create/edit students with unique enrollment number (unique per institution), name, course, department, current semester, admission year, status (active/dormant/graduated/left), optional guardian contact, and age/purpose privacy-review status where applicable; the status field does not itself prove consent or legal basis | M |
| FR-STM-02 | Student profile page aggregates: demographics, academic history timeline, attendance summary, assessments, predictions, risk status, interventions, recommendations | M |
| FR-STM-03 | Search/filter/paginate students by name, enrollment no., course, semester, status, risk level | M |
| FR-STM-04 | Teacher records with employee code, department, designation; teachers are assignable to subjects per semester | M |
| FR-STM-05 | Students see only their own data; teachers see students enrolled in subjects assigned to them; admins see their institution | M |

### 3.3 Academic management (ACA)
| ID | Requirement | Pri |
|---|---|---|
| FR-ACA-01 | CRUD institutions (super admin): name, code, address, contact | M |
| FR-ACA-02 | CRUD departments, courses (duration in semesters, degree type), subjects (code, credits, semester no., type), within an institution | M |
| FR-ACA-03 | Semester terms: course + academic year + term + start/end dates + status (upcoming/active/completed) | M |
| FR-ACA-04 | Grading schemes per institution: pass %, grade bands (min/max %, grade, grade point), CIE/SEE weightage; all mark→grade logic reads the scheme, nothing hardcoded | M |
| FR-ACA-05 | Enrollments link student × subject × semester with unique constraint and status; teacher–subject assignments scoped per semester | M |
| FR-ACA-06 | Academic calendar entries (term dates, exam windows) displayed on dashboards | S |

### 3.4 Attendance management (ATT)
| ID | Requirement | Pri |
|---|---|---|
| FR-ATT-01 | Mark attendance per student × subject × date (present/absent/late/excused); unique constraint prevents duplicate entry for the same session; edits create an audit log, never silent overwrite | M |
| FR-ATT-02 | Attendance % = present (or late-counted-as-present when scheme configures so) ÷ sessions held; computed per subject, per semester, cumulative | M |
| FR-ATT-03 | Monthly attendance trend per subject and overall | M |
| FR-ATT-04 | Threshold notifications: below 75% (warn) and below 65% (critical), configurable; notifications go to teacher + institution admin; student sees own attendance status | M |
| FR-ATT-05 | Bulk CSV import of attendance with the validation pipeline (§3.6); rejected rows reported, accepted rows staged | M |
| FR-ATT-06 | Attendance register report per subject per month (PDF) | S |

### 3.5 Assessment & performance management (ASM)
| ID | Requirement | Pri |
|---|---|---|
| FR-ASM-01 | Define assignments, internal assessments, practicals and examinations per subject × semester with max marks, weightage, dates | M |
| FR-ASM-02 | Enter/edit marks per assessment for enrolled students; validation 0 ≤ marks ≤ max; edits audit-logged with before/after | M |
| FR-ASM-03 | Compute subject-level aggregates: CIE total, SEE total, weighted final %, grade via scheme; semester GPA/percentage per student | M |
| FR-ASM-04 | Record past-semester academic history (semester no., %, result, backlogs) — entered manually or imported | M |
| FR-ASM-05 | Marks CSV/Excel upload (roster-based) with column mapping and row-level validation report | M |
| FR-ASM-06 | Subject-wise and semester-wise result sheets (PDF/CSV export) | S |

### 3.6 Data import & processing engine (DIP)
| ID | Requirement | Pri |
|---|---|---|
| FR-DIP-01 | Upload CSV/XLSX ≤ 10 MB; server-side sniffing (content type + magic bytes), encoding detection; file stored immutably under `data/uploads/{institution}/{dataset}/{version}/raw` with manifest (SHA-256, uploader, timestamp) | M |
| FR-DIP-02 | Column mapping UI: preview first 20 rows, map file columns → canonical fields; mapping stored as versioned JSONB config | M |
| FR-DIP-03 | Data quality report before commit: row/column counts, missing-value table, duplicate detection (exact + enrollment-duplicate), dtype issues, outlier flags (IQR method), value-range violations; nothing is silently modified | M |
| FR-DIP-04 | Import creates a new immutable `dataset_version` (source data + SHA-256 + schema snapshot); re-upload of identical file (same hash) is rejected as duplicate | M |
| FR-DIP-05 | Preprocessing job: apply versioned config (imputation, encoding, scaling, feature engineering) producing a *derived* dataset version; original untouched; config + code commit hash recorded for reproducibility | M |
| FR-DIP-06 | Preprocessing history view: every job with config, input/output versions, status, log | S |

### 3.7 Exploratory data analysis (EDA)
| ID | Requirement | Pri |
|---|---|---|
| FR-EDA-01 | Per dataset version: descriptive statistics (count, mean, std, min, quartiles, max per numeric column; counts per categorical) | M |
| FR-EDA-02 | Server-computed chart data (JSON arrays, rendered with Recharts): histograms, box plots, scatter plots, correlation heatmap (Pearson), pairwise feature relationships | M |
| FR-EDA-03 | Academic relationship views required by the research brief: attendance↔marks, study-hours↔marks, prior-marks↔future-marks, internal↔final, semester-over-semester trend | M |
| FR-EDA-04 | EDA results cached per (dataset_version, config hash); recomputed on demand | S |
| FR-EDA-05 | Notebook reproduction: the same statistics are produced by documented Jupyter notebooks for the thesis | M |

### 3.8 Machine learning services (MLS) — behaviour visible through the API; training detail in `ML_STRATEGY.md`
| ID | Requirement | Pri |
|---|---|---|
| FR-MLS-01 | Prediction endpoints produce marks regression, pass probability, policy-based advisory risk, and separately supervised actual-outcome risk from the **production** model where a model applies. Response identifies target type/source, model or policy version, dataset version, scenario, timestamp, probabilities, top contributing factors (SHAP where applicable), and limitations. C1 policy bands are not training labels for C2 outcome models. | M |
| FR-MLS-02 | Risk assessments persist (prediction + risk row), appear in teacher dashboards as open alerts requiring acknowledgement (ack/dismiss/resolve with note) | M |
| FR-MLS-03 | What-if simulator: authorized users submit current + hypothetical feature values; service runs real model inference on the modified feature vector; response labelled *hypothetical estimate*; simulation rows persisted with `scenario=what_if` | M |
| FR-MLS-04 | Segmentation: run K-means on a dataset version; cluster quality (silhouette, Davies-Bouldin, inertia); human-labelled segment names stored with centroid profile; students mapped to segments | M |
| FR-MLS-05 | Similar students (KNN): teacher-only, same institution, same cohort; returns aggregate neighbour-profile summaries and traits, with no direct identifiers, internal IDs or row-level matched-record identifiers. Omission of identifiers is not described as anonymization. | M |
| FR-MLS-06 | Model registry API: list model versions with metrics, dataset version, config, seed, MLflow run id, status (candidate/production/archived); promotion requires institution admin (or super admin) approval and writes audit log | M |
| FR-MLS-07 | Monitoring snapshots: prediction distribution stats, per-feature PSI drift vs training reference, performance metrics once labels arrive; surfaced on admin dashboard | S |

### 3.9 Recommendations & interventions (RIN)
| ID | Requirement | Pri |
|---|---|---|
| FR-RIN-01 | Rule-based recommendation engine maps measurable signals (weak subjects, attendance bands, pending assignments, study-hour bands, prior failures) to a prioritized recommendation list; every recommendation records the triggering rule | M |
| FR-RIN-02 | Interventions: create (type, description, dates, owner), track status (planned/ongoing/completed/cancelled), record outcome note, baseline/follow-up window and observed measures. Reports describe observed change only; KNN similarity is exploratory retrieval and is not causal matching or proof of effectiveness. | M |
| FR-RIN-03 | Intervention progress report per student and per class | S |

### 3.10 Notifications (NTF)
| ID | Requirement | Pri |
|---|---|---|
| FR-NTF-01 | In-app notification centre (list, unread count, mark-read) for: risk alerts, low attendance, import completion, model promotion, intervention updates | M |
| FR-NTF-02 | Notifications generated on defined events; never contain other students' identities or raw marks of peers | M |

### 3.11 Reporting (REP)
| ID | Requirement | Pri |
|---|---|---|
| FR-REP-01 | PDF generation for 7 report types: individual student performance; student academic risk; department performance; semester comparison; model evaluation; dataset quality; intervention progress | M |
| FR-REP-02 | Every report shows reporting period, generated timestamp, semester and dataset version where applicable, model version or policy version where applicable, prediction target/scenario, methodology and limitations; synthetic-source data adds a visible SYNTHETIC watermark. | M |
| FR-REP-03 | Reports are access-controlled and their generation is audit-logged | M |

### 3.12 Administration & audit (ADM)
| ID | Requirement | Pri |
|---|---|---|
| FR-ADM-01 | Super admin dashboards: institution list, user management, system health, model registry, audit log viewer (filterable) | M |
| FR-ADM-02 | Audit log records: actor, institution, action, entity type/id, JSONB detail, IP, timestamp; immutable (no update/delete endpoints) | M |
| FR-ADM-03 | Platform config stored in DB/env (rate limits, thresholds, feature flags) with change audit | S |

## 4. Non-Functional Requirements

| ID | Category | Requirement |
|---|---|---|
| NFR-01 | Performance | P95 API latency < 300 ms for CRUD and dashboard aggregates on demo-scale data (≤ 50k rows/tabular table); prediction endpoint < 800 ms including SHAP |
| NFR-02 | Performance | Dashboard endpoints use aggregate SQL / cached aggregates; no N+1 queries (verified in tests) |
| NFR-03 | Security | OWASP Top-10 review checklist executed in Phase 10: parameterized SQL only (SQLAlchemy), strict Pydantic validation, CORS allow-list from env, security headers, no secrets in code/logs |
| NFR-04 | Security | File uploads: type sniffing, size limit, randomized storage names, no user-controlled paths |
| NFR-05 | Privacy | Institution isolation enforced by service scope and composite foreign keys + covered by isolation tests; sensitive reads audited; privacy status fields do not themselves prove a legal consent basis |
| NFR-06 | Reliability | Graceful error envelope `{error:{code,message,details}}`; no stack traces to clients; structured logs with request id |
| NFR-07 | Maintainability | Layered backend (api → services → repositories/models), typed (TypeScript strict, Python type hints), ≥ 70% test coverage on core modules |
| NFR-08 | Reproducibility | Re-running training with the same dataset version + config + seed reproduces reported metrics within ±0.005 (deterministic checks in ML tests) |
| NFR-09 | Usability | Responsive layout (mobile ≥ 360 px), loading/empty/error states on every data view, WCAG AA contrast, confirmation dialogs on destructive actions |
| NFR-10 | Deployability | Full stack starts with `docker compose up`; documented `.env.example`; database migrations via Alembic |
| NFR-11 | Auditability | All prediction, import, model-promotion, sensitive-read and auth events audit-logged |
| NFR-12 | Privacy design | Data minimization, retention review, age/purpose review and synthetic-data labelling are documented. This SRS does not certify DPDP compliance; legal applicability and phased commencement are reviewed before real-data use. |

## 5. External Interfaces

- **REST API:** versioned under `/api/v1/*` (endpoints in `SYSTEM_ARCHITECTURE.md` §7); OpenAPI JSON/Swagger UI at `/docs`; JSON errors per NFR-06.
- **File interfaces:** CSV/XLSX import (UTF-8/UTF-16/latin-1 tolerant, delimiter auto-detect); PDF exports; model artifacts `.joblib` + JSON metadata.
- **Web SPA:** React 19 + TypeScript, Recharts visualizations, accessible forms (labels, keyboard, error text).
- **No third-party external services in v1** beyond optional SMTP (adapter) and MLflow local tracking.

## 6. Data Requirements (summary)

Canonical entities and full schema live in `DATABASE_DESIGN.md`. Keep dataset schemas distinct. UCI imports retain the dataset's native 33 fields and benchmark mappings in `RESEARCH_METHODOLOGY.md` §3.1; they do not contain Indian university semester, attendance-session, CIE/SEE, subject-enrollment or intervention records. Application imports use institution-defined enrollment/subject/semester, attendance sessions, assignments, CIE/midterm and SEE/final fields. A transformation may map a field only when its meaning and observation window are documented; each derived model feature records source dataset, source field and S1/S2/S3 availability. Synthetic application records remain visibly marked and are not effectiveness evidence.

## 7. Traceability

Every FR ID maps to an implementation task in TASKS.md, a checkable criterion in `ACCEPTANCE_CRITERIA.md`, and (where applicable) a design/research source. This group-level map covers every current FR/NFR ID; the Phase 1 `docs/TRACEABILITY.md` deliverable will expand it to individual test names and evidence links.

| Requirement IDs | TASKS / phase | Acceptance evidence | Design or research source |
|---|---|---|---|
| FR-AUTH-01..10 | Phase 7 | AC Phase 7 auth and role checks; AC §3 auth/refresh and RBAC; added registration, CSRF and immediate-revocation checks | SYSTEM_ARCHITECTURE §§4.1, 9; DATABASE_DESIGN §3 |
| FR-STM-01..05 | Phase 7 | AC Phase 7 isolation and RBAC; AC §3 ownership/isolation checks | DATABASE_DESIGN §§5, 11; SRS §§1.4–1.6 |
| FR-ACA-01..06 | Phase 7 | AC Phase 7 academic CRUD and tenant-FK checks | DATABASE_DESIGN §§4, 11 |
| FR-ATT-01..06 | Phase 7 | AC Phase 7 attendance; AC §3 session-level uniqueness and percentage criteria | DATABASE_DESIGN §§6, 10 |
| FR-ASM-01..06 | Phase 7 | AC Phase 7 assessments/marks and audit checks | DATABASE_DESIGN §6 |
| FR-DIP-01..06 | Phase 7 | AC Phase 7 upload/import e2e and validation checks | DATABASE_DESIGN §§7, 12; SYSTEM_ARCHITECTURE import flow |
| FR-EDA-01..05 | Phase 4 | AC Phase 4 EDA figures, dataset/version provenance | RESEARCH §§3–4; ML_STRATEGY §§2, 13 |
| FR-MLS-01..07 | Phases 5–7 | AC Phases 5–6 and §3 ML criteria for scenario leakage, actual target lineage, C1/C2 separation, model uniqueness and provenance | RESEARCH §§5–8; ML_STRATEGY §§2–14 |
| FR-RIN-01..03 | Phases 7, 9 | AC Phase 9 golden chain; AC §3 intervention outcome and non-causal wording | RESEARCH §§5.3, 10; ML_STRATEGY §7 |
| FR-NTF-01..02 | Phases 7–9 | AC Phase 9 end-to-end workflow and peer-identity protections | SRS FR-NTF; SYSTEM_ARCHITECTURE endpoint map |
| FR-REP-01..03 | Phases 7, 9 | AC Phase 9 report checks; AC §3 provenance and audit checks | DATABASE_DESIGN §8; SYSTEM_ARCHITECTURE reporting flow |
| FR-ADM-01..03 | Phases 7, 10 | AC Phase 7 registry/audit; AC Phase 10 security review | SYSTEM_ARCHITECTURE §§6, 9; DATABASE_DESIGN §§3, 12 |
| NFR-01..04, NFR-06..10 | Phases 1, 7–10 | AC §§1–2 performance, error, usability, deployability and QA gates | SYSTEM_ARCHITECTURE §§5, 9–10 |
| NFR-05, NFR-11..12 | Phases 7, 10 | AC Phase 7 composite-FK isolation/audit and AC §4 privacy/log checks | DATABASE_DESIGN §§11–14; PROJECT_CHARTER §§7, 11; RESEARCH §11 |

The full FR-by-FR implementation/test map remains a Phase 1 `docs/TRACEABILITY.md` deliverable; no software implementation is implied by this planning table.

## 8. Out of scope

See `PROJECT_CHARTER.md` §4.2 — billing, LMS integration, mobile apps, live email, deep sequence models, LLM-generated advice are explicitly deferred, not silently dropped.
