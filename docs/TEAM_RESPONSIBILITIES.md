# EduMind AI — Team Responsibilities Matrix

**Version:** 1.1 · **Date:** 2026-11-28
Team size 3–4 members (placeholder identities A–D until charter decision D7 resolves). Every member writes code, tests and documentation; the matrix defines *ownership and accountability*, not exclusivity. RACI: **R** responsible, **A** accountable (one per row), **C** consulted, **I** informed.

---

## 1. Roles

| Member | Role title | Owns | Core new skills to acquire (Phase 2 training block) |
|---|---|---|---|
| **A** | Team Lead · Backend & Data Engineer | Architecture, auth/RBAC, academic+attendance modules, import engine, DB/migrations, DevOps/CI | FastAPI dependency injection, SQLAlchemy 2.x, Alembic, Docker Compose, pytest fixtures |
| **B** | ML Engineer · Data Scientist | Data pipeline, EDA, Tasks A–E, XAI, MLflow, monitoring, fairness audit | sklearn Pipelines (fit-on-train-only), XGBoost tuning, SHAP, bootstrap CIs, MLflow |
| **C** | Frontend Lead · UI/UX | Design system, all four portals, dashboards/visuals, API integration, accessibility | TypeScript strict, React 19 patterns, React Hook Form + Zod, Recharts, RTL tests |
| **D** | QA Lead · Research & Documentation Specialist | Test strategy, e2e suites, security checklist, PDF report templates, thesis chapters, references, user manual | Playwright, pytest parametrization, ReportLab, academic writing + citation management |
| **All** | Weekly review, TASKS.md upkeep, pair-debugging, demo prep | — | Git discipline (PR + review), OpenAPI-first API design |

Faculty guide: reviews all gates, approves the C1 policy rule and C2 target bands, confirms the scenario calendar mapping, reviews fairness claims and thesis conclusions. The guide/institution also approves privacy decisions before any real student data is processed; team members do not make legal determinations.

## 2. RACI — major deliverables

| Deliverable | A | B | C | D |
|---|---|---|---|---|
| Planning docs (Phase 0) | A/R | R | C | R |
| Phase 0 correction package and cross-document check | R | R (ML/research) | C | A/R (traceability/edit review) |
| C1 policy / C2 outcome target definitions and paired comparison protocol | C | R | I | R (research wording) |
| Privacy review and D8–D12 guide decisions | C | C | I | R (record decision); Guide/Institution approves |
| Repo skeleton, CI, Docker | A/R | C | C | I |
| Dataset cards + synthetic generator | C | A/R | I | C |
| Preprocessing + leakage validator + tests | C | A/R | I | R (test review) |
| EDA notebooks + figures | I | A/R | I | R (thesis write-up) |
| Tasks A/B models + experiments | C | A/R | I | C |
| Tasks C/D/E + XAI + monitoring | C | A/R | C | C |
| DB schema + migrations | A/R | C | I | C |
| Auth + RBAC + academic/attendance/import APIs | A/R | C | C | R (tests) |
| Prediction/risk/recommendation/report APIs | A/R (integration) | R (serving) | C | R (reports) |
| Design system + portals + dashboards | C | I | A/R | C |
| Golden-chain e2e suite | C | C | C | A/R |
| Security checklist + backup drill | R | C | C | A/R |
| Thesis + viva pack | C | R (results) | C | A/R |
| CHANGELOG / TASKS upkeep | A | R | R | R |

## 3. Working agreements

1. **Branches:** `feature/<task-id>` → PR → one peer review → merge to `main` (CI must pass). Direct commits to `main` only for docs typos.
2. **Weekly review (fixed slot):** walk TASKS.md; update estimates; every gate gets an explicit pass/fail note with evidence (test output link, screenshot, MLflow run id).
3. **Definition of a finished task:** code + tests + doc/API reference updated + TASKS.md checkbox ticked with date. A task without tests is not finished.
4. **Decision log:** any technical choice not in the docs gets an ADR entry before implementation, however small.
5. **Evidence and privacy:** do not convert policy outputs or model predictions into outcome labels; synthetic metrics demonstrate plumbing only; hashing is not called anonymization. Real-data collection remains paused until institutional review and authorization are recorded.
6. **Learning plan (per member, tracked in TASKS.md Phase 2):** each member delivers one 20-minute teach-back session to the others (A: FastAPI DI; B: leakage & paired evaluation; C: typed API client generation; D: Playwright fixtures). Teaching the topic is the completion criterion.

## 4. Onboarding path for a Python+basic-ML student team (plain language)

- **Week 1–2:** run the repo, read SYSTEM_ARCHITECTURE §1 (the "four people in one office" model), complete Git+PR exercise.
- **Backend track:** Pydantic → SQLAlchemy → service tests → auth flow → import engine.
- **ML track:** numpy/pandas drills → sklearn Pipeline → CV discipline → XGBoost → SHAP → MLflow.
- **Frontend track:** TS basics → component contracts → Recharts on real API payloads → forms with Zod.
- **QA track:** pytest patterns → API tests → Playwright → security checklist literacy.

## 5. Availability & escalation

- Minimum 12–15 h/week/member; escalate slippage > 1 week to the guide via RISK_REGISTER (R-12 process).
- Pair the newest skill owners: A↔C on API contract, B↔D on experiment/claim verification, so no single point of failure exists for either integration seam.
