# EduMind AI

**Intelligent Student Performance Prediction, Explainable Academic Risk Analysis and Personalized Intervention Platform**

MCA Final Year Major Research Project · Started 2026-11-27 · 3–4 members · 30-week plan

---

## What it is

EduMind AI ingests academic records (attendance, assignments, internal assessments, prior results), trains and versions machine learning models on them, and turns predictions into **explainable, human-reviewed action**. Policy-based risk triage is separate from supervised prediction of actual future academic outcomes. Intervention records support descriptive follow-up; they do not establish causal effectiveness. The UCI school dataset is a benchmark, distinct from the application's Indian university academic data.

**Non-negotiable principles** (see [docs/PROJECT_CHARTER.md](docs/PROJECT_CHARTER.md) §11):

- Every prediction comes from a real, validated, versioned model — never hardcoded, never invented.
- Predictions use documented S1/S2/S3 academic-event cut-offs and are leakage-tested; see [RESEARCH_METHODOLOGY.md](docs/RESEARCH_METHODOLOGY.md) §5.1.
- Risk alerts are advisory triage for educators — never automated punishment, never shown as verdicts.
- Explanations (SHAP) show what the model relied on — an association, not proof of causation; disclaimers are part of the contract.
- Synthetic demo data is clearly watermarked and never presented as evidence of real-world effectiveness.
- DPDP notes are a privacy-by-design plan, not a legal compliance certification; no real student data is used before institutional review and authorization.

## Architecture at a glance

Modular monolith: **React SPA → Nginx → FastAPI (api → services → repositories) → PostgreSQL**; an **offline ML pipeline** (scikit-learn / XGBoost / SHAP / MLflow) trains candidate models, writes artifacts, and only human-approved `model_version` rows are ever served. Details and diagrams: [docs/SYSTEM_ARCHITECTURE.md](docs/SYSTEM_ARCHITECTURE.md).

## Repository layout (target — built phase by phase)

```
├── docs/            # planning & research documentation (start here)
├── backend/         # FastAPI application, Alembic migrations, pytest suites      [Phase 7]
├── ml/              # edumind_ml package: data, features, models, xai, monitoring [Phases 4–6]
├── frontend/        # React 19 + TypeScript + Tailwind SPA                        [Phase 8]
├── notebooks/       # EDA & experiments (thesis figures)
├── scripts/         # dataset loaders, synthetic generator, seeds, utilities
├── data/            # raw / processed / uploads (raw is gitignored, checksummed)
├── docker/          # compose files, nginx config
└── .github/         # CI workflows
```

Directories marked with a phase are **not yet implemented** — the revised Phase 0 package is awaiting guide approval; Phase 1 has not started. See [TASKS.md](TASKS.md) for the tracker.

## Documentation index

| Document | Purpose |
|---|---|
| [docs/PROJECT_CHARTER.md](docs/PROJECT_CHARTER.md) | Vision, scope, constraints, decisions, ethics |
| [docs/SRS.md](docs/SRS.md) | Functional + non-functional requirements with stable IDs |
| [docs/SYSTEM_ARCHITECTURE.md](docs/SYSTEM_ARCHITECTURE.md) | Layers, flows, tech rationale, deployment, ADRs |
| [docs/RESEARCH_METHODOLOGY.md](docs/RESEARCH_METHODOLOGY.md) | Research questions, datasets, protocol, fairness, ethics |
| [docs/DATABASE_DESIGN.md](docs/DATABASE_DESIGN.md) | 40-table inventory, ERD, tenant constraints, privacy-by-design notes |
| [docs/ML_STRATEGY.md](docs/ML_STRATEGY.md) | Task A–E engineering spec, leakage contract, serving, monitoring |
| [docs/DEVELOPMENT_ROADMAP.md](docs/DEVELOPMENT_ROADMAP.md) | 30-week plan, milestones, de-scope ladder |
| [docs/TEAM_RESPONSIBILITIES.md](docs/TEAM_RESPONSIBILITIES.md) | RACI, working agreements, learning plan |
| [docs/RISK_REGISTER.md](docs/RISK_REGISTER.md) | 20 tracked risks with triggers and owners |
| [docs/ACCEPTANCE_CRITERIA.md](docs/ACCEPTANCE_CRITERIA.md) | Gate criteria + module-level checkables |
| [docs/PHASE0_CORRECTION_REPORT.md](docs/PHASE0_CORRECTION_REPORT.md) | Audit corrections, unresolved decisions and consistency audit |
| [docs/CHANGELOG.md](CHANGELOG.md) · [TASKS.md](TASKS.md) | Change history · live task tracker |

## Quickstart

Not yet available — the stack is scaffolded starting Phase 1. Planned: `cp .env.example .env && docker compose up`, then http://localhost. Until then, docs are the deliverable.

## Datasets

1. **UCI Student Performance** (Cortez & Silva 2008, math n=395 / Portuguese n=649, G1–G3) — secondary-school benchmark, not Indian university academic data. https://archive.ics.uci.edu/dataset/320/student+performance
2. **OULAD** (Kuzilek et al. 2017, 32,593 students, 22 courses, VLE clickstream) — scale + temporal experiments. https://archive.ics.uci.edu/dataset/349/open+university+learning+analytics+dataset
3. **Synthetic Indian-context generator** (seeded, documented assumptions) — application demo only, always watermarked; never effectiveness evidence.

## Status

| Phase | Description | Status |
|---|---|---|
| 0 | Research, requirements, audit corrections | ⏳ guide approval pending |
| 1 | Repo, CI, Docker skeleton | not started |
| 2–12 | Foundation → datasets → EDA → ML → XAI → backend → frontend → integration → QA → deploy → thesis | planned |

License: TBD with the institution (academic default: MIT for code, CC BY-SA for docs) — recorded in Phase 1.

No empirical model result has been produced in Phase 0. The scenario cut-offs, dataset-specific target definitions and DPDP commencement notes are recorded in the linked research methodology.
