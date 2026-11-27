# EduMind AI — 30-Week Development Roadmap

**Version:** 1.1 · **Date:** 2026-11-28
Cadence: weekly team review (TASKS.md updated every week, no exceptions). Each phase ends in a **gate** — the matching section of `ACCEPTANCE_CRITERIA.md` must pass before the next phase starts.

---

## 1. Milestone map

| Milestone | End of week | Phase | Gate name |
|---|---|---|---|
| M0 | W1 | 0 | Planning approved |
| M1 | W5 | 1–3 | Repo ready + datasets documented |
| M2 | W8 | 4 | Data pipeline + EDA complete |
| M3 | W13 | 5 | Core models validated |
| M4 | W16 | 6 | Advanced ML + XAI complete |
| M5 | W21 | 7 | Backend + DB complete |
| M6 | W25 | 8 | Frontend + dashboards complete |
| M7 | W27 | 9 | Full integration working |
| M8 | W29 | 10–11 | QA, security, deployment |
| M9 | W30 | 12 | Research pack + viva ready |

## 2. Week-by-week plan

### Phase 0 — Research & requirements (W1; correction review pending)
- Existing docs audited and revised on 2026-11-28; correction report and cross-document consistency check are deliverables. No Phase 1 implementation work is authorized by this correction pass.
- Research defines three named cut-off events, a separate policy/outcome-risk protocol, paired evaluation limits, and the UCI/application data boundary.
- **Gate M0:** guide reviews the revised package and resolves or explicitly accepts D8–D12 alongside D1–D7. Phase 1 starts only after explicit approval.

### Phase 1 — Architecture & repository setup (W2–3)
- Monorepo skeleton (`backend/ ml/ frontend/ scripts/ docker/ docs/`), Python 3.12 venv, Node 24 toolchain, pre-commit (ruff, black, mypy-lite hooks, eslint, prettier).
- Docker Compose skeleton (db + api), CI pipeline (lint → test → build) on GitHub Actions.
- Pin dependency lock files (versions verified 2026-11-27; see SYSTEM_ARCHITECTURE §5).
- ADR-8…: record environment decisions; `docs/TRACEABILITY.md` scaffold.
- **Gate:** CI green on hello-world test suites; compose brings up DB + API health endpoint.

### Phase 2 — Python & data-science foundation (W3–4) *(parallel with P1)*
- Training block: pandas/numpy drills on UCI raw file; sklearn Pipeline/ColumnTransformer exercise; notebook standards; git flow workshop.
- Deliverable: `notebooks/00_foundation.ipynb` — clean-load, summarize, plot, and a mini pipeline predicting G3 *for practice only* (clearly marked as training artefact, not a project result).

### Phase 3 — Dataset collection & documentation (W4–5)
- Download + checksum DS-1 (UCI math/por), DS-2 (OULAD, subset); licence notes; `docs/DATASET_CARDS.md`.
- Build + test the synthetic generator (DS-3, seed 42, 2 institutions, ~600 students, 6 terms); schema matches `DATABASE_DESIGN.md`.
- **Gate (M1):** dataset cards complete; generator produces referentially valid data; checksums recorded.

### Phase 4 — Preprocessing & EDA (W5–8)
- `edumind_ml.data`: loaders + versioning + sha256; `edumind_ml.preprocessing`: config-driven ColumnTransformer factory.
- Leakage validator + availability metadata (ML_STRATEGY §2) **with tests**.
- EDA notebook suite + `pipelines/eda.py`: descriptive stats, correlations, attendance↔marks, prior↔future, internal↔final, trends; thesis-quality Matplotlib/Seaborn figures.
- **Gate (M2):** reproducibility test passes (re-run = same output hash); leakage tests green; EDA figures archived with run ids.

### Phase 5 — Core ML (W8–13)
- Tasks A + B across S1/S2/S3; baseline-first comparison with paired predictions, paired bootstrap CIs and dependence limitations (no inferential Wilcoxon on repeated-CV folds).
- Calibration for Task B; threshold selection protocol; grouped-CV integrity for multi-row students.
- MLflow wiring; experiment logging; first model cards.
- **Gate (M3):** frozen test-set results reported with CIs; reproducibility test green; results honestly discussed (expected modest S1 numbers accepted).

### Phase 6 — Advanced ML & XAI (W13–16)
- Task C1 policy rule backtest and separate C2 actual-outcome multiclass model; no pseudo-label training; Task D clustering + stability; Task E KNN retrieval + privacy fixture (not causal matching).
- SHAP global/local; consistency report (RF vs XGB); what-if inference path (pure function + tests).
- Monitoring module (PSI, distributions); forecasting baselines on OULAD/synthetic sequences.
- Fairness audit run on DS-1/DS-2; audit report drafted.
- **Gate (M4):** all five tasks produce versioned artifacts; XAI outputs validated in tests; risk-label backtest documented.

### Phase 7 — Backend & PostgreSQL (W16–21)
- Alembic schema (40-table inventory), SQLAlchemy models, auth (JWT + rotation + CSRF + immediate revocation + rate limit), RBAC dependencies and composite tenant constraints.
- Academic CRUD, attendance engine (with duplicate protection + percentages), assessments/marks, import engine (upload→validate→map→stage→approve), audit logging.
- Prediction serving from artifacts; risk workflow; recommendations engine; interventions; notifications; reports (ReportLab, 7 types); monitoring + model registry endpoints.
- pytest suites per module + institution-isolation parametrized suite.
- **Gate (M5):** OpenAPI complete for v1; isolation + auth tests green; import pipeline validated end-to-end on synthetic CSV.

### Phase 8 — Frontend & dashboards (W21–25)
- Design system primitives; typed API client generated from OpenAPI; auth screens; role-guarded router.
- Student dashboard, teacher dashboard (risk board, mark entry, what-if), institution admin dashboards (imports, analytics, monitoring), super admin (registry, audit).
- Empty/loading/error states everywhere; responsive ≥360px; Vitest/RTL component tests.
- **Gate (M6):** all four portals navigable with real API; component tests green; no console errors on golden paths.

### Phase 9 — ML ↔ application integration (W25–27)
- Wire scenario-strict predictions into dashboards; acknowledgement workflow; recommendation → intervention → outcome loop; notifications; PDF downloads.
- E2E Playwright: student registration → teacher data entry → import → prediction → risk → recommendation → report (the golden chain).
- **Gate (M7):** golden-chain e2e green on compose environment.

### Phase 10 — Testing & security validation (W27–28)
- Coverage report (target ≥70% core modules); OWASP checklist; dependency audit (pip-audit, npm audit); upload fuzzing basics; rate-limit verification; backup/restore drill.
- **Gate (M8a):** security checklist signed; all critical tests green in CI.

### Phase 11 — Deployment & monitoring (W28–29)
- Production compose profile (nginx TLS, volumes, backups cron), restore runbook, monitoring dashboard live, model registry demo (promote/archive), user manual + installation guide.
- **Gate (M8b):** fresh-machine install from README succeeds; monitoring snapshots generated; backup restored successfully once.

### Phase 12 — Research paper & submission (W29–30)
- Thesis chapters per master-brief §15; results tables from MLflow (no hand-typed numbers); figures archived; UML/use-case/activity/sequence/ER/DFD diagrams finalized; viva Q&A pack; demo script.
- **Gate (M9):** all 20 thesis sections present; reference list = verified sources only; demo rehearsal passed.

## 3. Buffer & de-scope ladder

Weeks 29–30 include slack. If milestones slip, cut in this order (each cut documented in CHANGELOG + TASKS):
1. Hierarchical clustering comparison (keep K-Means).
2. OULAD forecasting experiments (keep scenario protocol on DS-1/DS-3).
3. Attendance register PDF & subject result exports (S items).
4. Calendar module (dates stay in DB; UI calendar view drops).
Never cut: leakage tests, isolation/composite-FK tests, auth/CSRF, the golden chain, separate policy/outcome targets, privacy review, risk-label documentation, ethics surfaces.

## 4. Definition of phase completion

A phase is complete when (a) its gate criteria pass, (b) TASKS.md checkboxes are updated with dates, (c) CHANGELOG.md records notable changes, (d) any new decision is appended to the charter's decision log. Phases are never marked complete "on plan".
