# Changelog

All notable changes to EduMind AI are documented here. Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versioning follows SemVer while the application skeleton exists, then CalVer-style phase tags if the guide prefers.

> The 0.1.0 entry below is the original dated Phase 0 record. Where it conflicts with 0.1.1, the revised documents and 0.1.1 corrections supersede it; the earlier entry is retained as history.

## [0.1.1] — 2026-11-28 · Phase 0 independent audit corrections

### Changed
- Revised all 13 requested Phase 0 documents: PROJECT_CHARTER, SRS, RESEARCH_METHODOLOGY, ML_STRATEGY, DATABASE_DESIGN, SYSTEM_ARCHITECTURE, ACCEPTANCE_CRITERIA, DEVELOPMENT_ROADMAP, TEAM_RESPONSIBILITIES, RISK_REGISTER, TASKS, README and CHANGELOG.
- Separated policy-rule risk triage from supervised future-outcome prediction; specified UCI's 33 fields and its benchmark-only mapping; fixed application and UCI S1/S2/S3 event cut-offs.
- Replaced inferential Wilcoxon testing on dependent repeated-CV folds with paired evaluation guidance and documented uncertainty limits. Reframed KNN as descriptive similarity retrieval, not causal matching.
- Recounted the schema as 40 planned tables and updated tenant constraints, session-level attendance uniqueness, model key constraints, nullable/deletion guidance and report provenance.
- Specified immediate account-state checks, refresh-cookie/CSRF behavior, student-only public registration and resource-level authorization rules.
- Replaced blanket DPDP/under-18 statements and unsupported retention/anonymization claims with phased-commencement and privacy-by-design language.
- Added [PHASE0_CORRECTION_REPORT.md](docs/PHASE0_CORRECTION_REPORT.md) with original locations, resolutions, inventory, scenario/target table, traceability, unresolved decisions and final consistency audit.

### Status
- Revised Phase 0 documentation package is awaiting guide approval. Phase 1 remains unstarted. No application code, migrations, or ML implementation/results were created as part of these corrections.

### Sources checked
- Official DPDP Act commencement notification G.S.R. 843(E), Rules notification G.S.R. 846(E), corrigendum G.S.R. 892(E), Removal of Difficulties Order S.O. 5458(E), and DPDP Act 2023 text. See `docs/RESEARCH_METHODOLOGY.md` §11.1 for direct links and the recorded phase dates.

## [0.1.0] — 2026-11-27 · Phase 0: Research & Planning

### Added
- Planning documentation set (`docs/`):
  - `PROJECT_CHARTER.md` — vision, scope (in/out), constraints, assumptions, decision log D1–D7, ethical position.
  - `SRS.md` — functional requirements FR-AUTH…FR-ADM with priorities + 12 NFRs + use cases.
  - `SYSTEM_ARCHITECTURE.md` — modular-monolith design, auth/prediction/import sequence diagrams, DFD L0/L1, technology rationale (versions verified 2026-11-27), ADR-1…ADR-7.
  - `RESEARCH_METHODOLOGY.md` — RQ1–RQ6 + hypotheses, verified literature review (L1–L9: Cortez & Silva 2008; Kuzilek et al. 2017; Yağcı 2022; Islam et al. 2025; Baker & Hawn 2022; Lundberg & Lee 2017; Chen & Guestrin 2016; i-JET 2026 EWS; DPDP Act 2023 + Rules), dataset strategy (UCI-320 / OULAD / synthetic), scenario protocol S1–S3, risk-label operational definition + backtest, fairness audit, threats to validity.
  - `DATABASE_DESIGN.md` — 38-table normalized PostgreSQL 17 schema, core ERD, indexes, multi-tenant isolation, migration/seed strategy, retention notes.
  - `ML_STRATEGY.md` — engineering spec for Tasks A–E: availability contract + LeakageError, pipeline contracts, calibration, SHAP integration, what-if, guarded forecasting, PSI monitoring, registry/promotion governance, reproducibility checklist, honesty clause.
  - `DEVELOPMENT_ROADMAP.md` — 30-week week-by-week plan, milestones M0–M9, buffer + de-scope ladder.
  - `TEAM_RESPONSIBILITIES.md` — RACI, working agreements, per-member learning plan.
  - `RISK_REGISTER.md` — 17 risks with probability/impact, mitigations, contingencies, triggers, escalation.
  - `ACCEPTANCE_CRITERIA.md` — phase gates + module-level verifiable criteria + evidence index plan.
- `README.md` — project overview, principles, docs index, status table.
- `TASKS.md` — live task tracker (Phase 0 marked complete with dates).

### Researched (sources actually retrieved 2026-11-27)
- UCI Student Performance dataset page (archive.ics.uci.edu/dataset/320) — confirmed 33 attributes, math 395 / Portuguese 649.
- OULAD — Scientific Data 4:170171 (nature.com) — confirmed 32,593 students, 22 courses, 10.6M clickstream rows.
- Initial DPDP note was recorded in 0.1.0; its blanket under-18 wording is superseded by the phased-commencement and purpose-specific review in 0.1.1 / `docs/RESEARCH_METHODOLOGY.md` §11.1.
- AICTE/UGC 75% attendance practice; 2025 UGC regulations leave minimums to institutions → thresholds configurable.
- Baker & Hawn (2022) IJAIED 32:1222–1266 (DOI 10.1007/s40593-021-00285-9); Yağcı (2022) Smart Learning Environments 9:11; recent XAI-EWS literature (i-JET 2026; Islam et al. 2025).

### Decisions
- ADR-1 modular monolith; ADR-2 offline training + human-gated promotion; ADR-3 service-layer RBAC; ADR-4 opaque hashed refresh tokens; ADR-5 JSONB snapshots; ADR-6 Recharts in app + Matplotlib/Seaborn in notebooks; ADR-7 TypeScript 5.9 pin (D6).
- Dependency targets pinned from live registry checks (FastAPI 0.165.x, SQLAlchemy 2.x, scikit-learn 1.9.x, XGBoost 3.4.x, SHAP 0.54.x, MLflow 3.18.x, React 19.3.x, Vite 8.x, Tailwind 4.3.x, Recharts 3.11.x; exact pins in Phase 1 lock files).

### Deliberately not started
- Application code, migrations, model training — Phase 1+ per approved plan (no premature implementation).
