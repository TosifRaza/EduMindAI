# EduMind AI — Task Tracker

Single source of truth for progress. Updated at the weekly review and at every gate.
Legend: `[ ]` pending · `[~]` in progress · `[x]` done (date) · `[-]` de-scoped (reason in CHANGELOG) · owners: A/B/C/D per TEAM_RESPONSIBILITIES.md.

---

## Phase 0 — Research & requirements (W1; revised package pending guide approval)

- [x] Inspect repository; record emptiness + toolchain versions — 2026-11-27
- [x] Research datasets & licences (UCI-320, OULAD) with retrieved URLs — 2026-11-27
- [x] Verify literature L1–L9 + India DPDP status — 2026-11-27
- [x] Check current stable dependency versions (pip/npm registry) — 2026-11-27
- [x] Write PROJECT_CHARTER.md — 2026-11-27
- [x] Write SRS.md — 2026-11-27
- [x] Write SYSTEM_ARCHITECTURE.md (incl. diagrams) — 2026-11-27
- [x] Write RESEARCH_METHODOLOGY.md — 2026-11-27
- [x] Write DATABASE_DESIGN.md — 2026-11-27
- [x] Write ML_STRATEGY.md — 2026-11-27
- [x] Write DEVELOPMENT_ROADMAP.md — 2026-11-27
- [x] Write TEAM_RESPONSIBILITIES.md — 2026-11-27
- [x] Write RISK_REGISTER.md — 2026-11-27
- [x] Write ACCEPTANCE_CRITERIA.md — 2026-11-27
- [x] Write README.md / CHANGELOG.md / TASKS.md — 2026-11-27
- [x] Independent audit corrections applied across requested Phase 0 documents — 2026-11-28
- [x] Correction report, exact 40-table inventory, scenario/target definitions and consistency audit added — 2026-11-28
- [ ] **GATE M0:** guide + team review revised package and resolve/accept D1–D12 — *awaiting explicit approval; Phase 1 not started*

## Phase 1 — Architecture & repository setup (W2–3)

- [ ] Monorepo skeleton `backend/ ml/ frontend/ scripts/ data/ docker/ .github/` (A)
- [ ] Python 3.12 venv + requirements.in/lock; Node toolchain + lockfile (A/C)
- [ ] Pin exact dependency versions (freeze from verified list; record ADR-8) (A)
- [ ] Docker Compose skeleton: postgres:17 + api health endpoint (A)
- [ ] CI: lint (ruff/black/eslint/prettier) → pytest → Vitest → build (A)
- [ ] pre-commit hooks + editorconfig + CONTRIBUTING note (D)
- [ ] `docs/TRACEABILITY.md` scaffold + license decision recorded (D)
- [ ] **GATE M1a:** CI green; compose up works

## Phase 2 — Python & DS foundation (W3–4) — parallel

- [ ] Pandas/numpy drills notebook on UCI raw file (B)
- [ ] sklearn Pipeline/ColumnTransformer exercise + mini practice model (marked as practice only) (B)
- [ ] Teach-back sessions ×4 (A: FastAPI DI; B: CV & leakage; C: typed client; D: Playwright) (all)
- [ ] Git/PR workflow exercise: each member opens & merges one PR (all)

## Phase 3 — Datasets (W4–5)

- [ ] Download UCI math/por with checksums; licence note (B)
- [ ] Ingest OULAD subset (2–3 presentations) (B)
- [ ] Synthetic generator v1: 2 institutions, ~600 students, 6 terms; seed 42; FK-valid (B/A)
- [ ] `docs/DATASET_CARDS.md` for DS-1/2/3 (D)
- [ ] **GATE M1b:** dataset cards + integrity tests green

## Phase 4 — Preprocessing & EDA (W5–8)

- [ ] `edumind_ml.data` loaders + versioning + sha256 manifest (B)
- [ ] Availability metadata + `LeakageError` validator + tests (B)
- [ ] Config-driven preprocessing factory (imputation/encoding/scaling) (B)
- [ ] Reproducibility test (same config+seed ⇒ identical output) (B/D)
- [ ] EDA suite: stats, correlations, attendance↔marks, prior↔future, internal↔final, trends (B)
- [ ] Thesis-quality figure set archived (≥8 figures) (B/D)
- [ ] **GATE M2:** leakage tests + reproducibility green

## Phase 5 — Core ML (W8–13)

- [ ] Task A regression: Linear/Ridge/Tree/RF/XGB across S1/S2/S3 (B)
- [ ] Task B pass/fail: Logistic/Tree/RF/XGB + calibration (B)
- [ ] Paired out-of-fold comparisons + paired bootstrap CIs; document split dependence and avoid inferential Wilcoxon across repeated-CV folds (B/D)
- [ ] Grouped-CV integrity for multi-row students + test (B)
- [ ] MLflow wiring; experiment logs; first model cards (B)
- [ ] Results table + honest discussion draft (expected modest S1) (B/D)
- [ ] **GATE M3:** frozen-test results with CIs; guide sign-off

## Phase 6 — Advanced ML & XAI (W13–16)

- [ ] Task C1 policy rule + backtest against actual outcomes (descriptive policy evaluation) (B)
- [ ] Task C2 outcome bands derived only from actual G3/final outcomes + supervised multiclass model (B)
- [ ] Task D: K-Means k-selection + stability + centroid labelling (+ hierarchical comparison) (B)
- [ ] Task E: KNN similarity + privacy contract test (B)
- [ ] SHAP global/local extraction + JSON contract + tests (B)
- [ ] What-if inference path (pure function + range clamps + tests) (B)
- [ ] PSI monitoring module + drift test (B)
- [ ] Forecasting baselines on sequences (guarded) (B)
- [ ] Fairness audit run (DS-1/DS-2) + report draft (B/D)
- [ ] **GATE M4:** five tasks versioned; XAI validated; backtest documented

## Phase 7 — Backend & PostgreSQL (W16–21)

- [ ] Alembic schema for all 40 inventoried tables + downgrade check (A)
- [ ] SQLAlchemy models + repositories (institution-scoped) (A)
- [ ] Auth: student-only public registration, login, refresh rotation/cookie/CSRF, logout, reset/rate-limit, immediate deactivation (A)
- [ ] RBAC dependencies + role matrix tests (A/D)
- [ ] Institutions/departments/courses/subjects/semesters/grading CRUD (A)
- [ ] Students/teachers/enrollments + search/pagination (A)
- [ ] Attendance engine (unique per enrollment/date/session, %, trends, thresholds→notifications) (A)
- [ ] Assessments/assignments/examinations + marks + aggregates (A)
- [ ] Import engine: upload→validate→map→stage→approve + quality reports (A)
- [ ] Audit logging middleware + viewer endpoints (A)
- [ ] Prediction serving (artifact load, scenario guard, SHAP, limitations) (A+B)
- [ ] Risk workflow (open→ack→resolve) + recommendations engine + interventions (A+B)
- [ ] Reports module: 7 PDF types via ReportLab (D)
- [ ] Model registry + monitoring endpoints (A+B)
- [ ] pytest suites per module + isolation parametrized suite (D+A)
- [ ] **GATE M5:** OpenAPI complete; isolation/auth tests green; import e2e green

## Phase 8 — Frontend & dashboards (W21–25)

- [ ] Design system primitives (Button/Card/DataTable/StatCard/EmptyState/ConfirmDialog…) (C)
- [ ] Typed API client generated from OpenAPI + auth interceptor (C)
- [ ] Auth screens + role-guarded router (C)
- [ ] Student portal (overview, predictions w/ explanations, recommendations, planner) (C)
- [ ] Teacher portal (risk board, mark/attendance entry, what-if, intervention tracker) (C)
- [ ] Institution admin (imports, analytics, monitoring, reports) (C)
- [ ] Super admin (institutions, users, registry, audit logs) (C)
- [ ] Charts (Recharts): trends, distributions, risk mix, drift (C+B)
- [ ] Vitest/RTL component tests incl. loading/empty/error states (C/D)
- [ ] Responsive pass at 360/768/1280 (C)
- [ ] **GATE M6:** portals live on compose; component tests green

## Phase 9 — Integration (W25–27)

- [ ] Scenario-strict predictions wired into dashboards (B+C)
- [ ] Acknowledgement workflow + notifications end-to-end (A+C)
- [ ] Recommendation → intervention → outcome measurement loop (A+C)
- [ ] PDF download UX + watermark logic (D+C)
- [ ] Playwright golden chain (enrol→enter→import→predict→risk→ack→recommend→intervene→report) (D)
- [ ] **GATE M7:** golden chain green on compose

## Phase 10 — QA & security (W27–28)

- [ ] Coverage report ≥70% core / 100% critical (D)
- [ ] OWASP checklist executed + signed (D+A)
- [ ] pip-audit + npm audit + fixes/justifications (A)
- [ ] Upload abuse tests (size/magic bytes/paths) (D)
- [ ] Log-scanner test (no PII in logs) (D)
- [ ] Backup/restore drill (A)
- [ ] **GATE M8a:** checklist signed; CI green

## Phase 11 — Deployment & monitoring (W28–29)

- [ ] Production compose profile (nginx TLS, volumes, backup cron) (A)
- [ ] Fresh-machine install from README recorded (A/D)
- [ ] Monitoring dashboard live with ≥1 real snapshot (B+A)
- [ ] Registry promote/archive demo (B+A)
- [ ] User manual + installation guide (D)
- [ ] **GATE M8b:** install + restore verified

## Phase 12 — Research paper & submission (W29–30)

- [ ] Thesis chapters 1–20 drafted from verified sources + MLflow-generated results tables (D+B)
- [ ] UML/use-case/activity/sequence/ER/DFD final figures (D)
- [ ] Fairness + limitations sections finalized (B+D)
- [ ] Viva Q&A pack (risk-label defence, leakage defence, fairness limits) (all)
- [ ] Demo rehearsal + video fallback (all)
- [ ] **GATE M9:** submission-ready

---

## Standing weekly tasks (every week)

- [ ] TASKS.md review + updates (all)
- [ ] Risk-register trigger check (all)
- [ ] CHANGELOG.md entries for user-visible changes (owner of change)
- [ ] One PR opened + one review given per member (all)
