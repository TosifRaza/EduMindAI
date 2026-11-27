# EduMind AI — Project Charter

**Version:** 1.1 · **Date:** 2026-11-28 · **Status:** Revised Phase 0 package; guide approval pending
**Project:** EduMind AI — Intelligent Student Performance Prediction, Explainable Academic Risk Analysis and Personalized Intervention Platform
**Category:** MCA Final Year Major Research Project (6+ months, 3–4 members)

---

## 1. Vision Statement

EduMind AI is an academic analytics platform that ingests a student's academic history (attendance, assignments, internal assessments, prior results), trains and serves machine learning models on that data, and converts model output into *explainable* and *actionable* insight for educators: who is likely to struggle, why (in terms of measurable factors), and what to do next. It is simultaneously (a) a working full-stack application, (b) a scientifically defensible research project with reproducible experiments, and (c) the foundation of a future commercial SaaS product.

**Core product promise:** *Every number the platform shows is traceable to real data and a validated, versioned model — never invented, never hardcoded.*

## 2. Problem Statement

Educational institutions collect large volumes of academic records (attendance registers, internal marks, examination results) but use them mostly for compliance and reporting rather than for early, individualized academic support. By the time a student fails, the warning signals — falling attendance, missed assignments, weak internal scores, declining trend — were visible months earlier, scattered across registers nobody aggregated.

Three specific gaps motivate this project:

1. **Timing gap:** risk is discovered *after* results are declared, when intervention is no longer useful.
2. **Explainability gap:** when predictive tools are used, they usually output a score without justification, which educators rightly distrust.
3. **Action gap:** even a correct prediction does not tell a teacher what to do next, or whether what they did actually worked.

## 3. Objectives

| # | Objective | Success signal |
|---|-----------|----------------|
| O1 | Build a working multi-role platform (student, teacher, institution admin, super admin) with real persistence and RBAC | All Phase 7–8 acceptance criteria pass |
| O2 | Train, evaluate and version 5 ML tasks, keeping policy-based risk triage separate from supervised future-outcome bands | Reproducible metrics with 95% CIs; no pseudo-label outcome claims or leakage |
| O3 | Produce SHAP-based explanations at global and individual level | Per-prediction contribution values stored and rendered; disclaimer enforced |
| O4 | Generate rule-based, transparent intervention recommendations and track their outcomes | Recommendation → intervention → outcome loop works end-to-end |
| O5 | Implement an early-warning workflow that is *advisory only* and human-reviewed | Risk alerts require educator acknowledgement; no automated punitive action |
| O6 | Ensure multi-tenant data isolation and DPDP-aware privacy design | Institution-isolation test suite passes; audit logging in place |
| O7 | Produce research-grade documentation (thesis-ready chapters, verified references) | All 20 thesis sections drafted; every citation verified against a real source |

## 4. Scope

### 4.1 In scope (v1)

- Multi-institution data model with role-based access (4 roles).
- Academic management: institutions, departments, courses, subjects, semesters, grading schemes, examinations, assignments, internal assessments.
- Attendance management with per-subject percentages, trends and duplicate protection.
- CSV/Excel data import with column mapping, validation reports and immutable raw storage.
- Exploratory data analysis engine (server-computed statistics and chart data).
- ML Tasks A–E (see `ML_STRATEGY.md`): mark regression, pass/fail classification, policy-based risk triage plus separate supervised future-outcome risk prediction, K-means segmentation, KNN similar-student lookup.
- SHAP explainability (global + per-prediction), what-if simulator, early warning system, rule-based recommendation engine, intervention tracking with outcome measurement.
- Model registry, MLflow experiment tracking, drift monitoring snapshots, governed retraining workflow.
- Fairness audit (subgroup error analysis) as a reported artifact, not a production filter.
- PDF reporting (7 report types) with methodology and limitations sections.
- Docker Compose deployment; CI on GitHub Actions; automated test suites (pytest, Vitest/RTL, Playwright).

### 4.2 Out of scope (v1 — deferred, not silently dropped)

- Billing, subscription plans, payment integration (SaaS phase 2).
- LMS/ERP integrations (Moodle, etc.), mobile applications, WhatsApp/SMS gateways.
- Live e-mail delivery in v1 (password-reset links surface in logs/console in dev; SMTP adapter is a documented plug-in point).
- Deep sequence models (LSTM/Transformers) — only justified if temporal data volume proves sufficient (see `ML_STRATEGY.md` §9).
- AI-generated narrative advice (LLM-assisted phrasing) — explicitly deferred; recommendations stay rule-based in v1.

## 5. Stakeholders

| Stakeholder | Interest | How the project serves them |
|---|---|---|
| Students | See own progress, predictions, recommendations | Own dashboard, privacy-first (never sees other students' identities) |
| Teachers | Find struggling students early, act, verify effect | Class risk view, explanations, intervention tracker |
| Institution administrators | Cohort health, department comparison, data import | Admin dashboards, reports, import engine |
| Super administrators | Platform health, model registry, audit | Governance views, model approval workflow |
| MCA evaluation committee | Research rigour + working software | Reproducible experiments, thesis documentation, viva pack |

## 6. Success Criteria (project level)

1. A demonstrator runs from `docker compose up` following the documented quickstart.
2. All five ML tasks have trained, versioned models with reproducible evaluation results and published limitations.
3. No data leakage: automated feature-availability tests pass; S1/S2/S3 cut-offs and targets are clearly separated in research protocol, code and UI.
4. Critical-path automated tests pass: auth, RBAC, institution isolation, attendance arithmetic, import validation, prediction endpoints.
5. All Phase 12 research documents complete with verified references only.
6. Ethical guardrails visible in the product: advisory-only risk alerts, fixed interpretation disclaimers, no automated punitive decisions.

## 7. Constraints

- **C1 Team:** 3–4 MCA students, part-time; Python + basic ML known; FastAPI/React/Docker are new → Phase 2 training block included.
- **C2 Data:** no authorized real institutional data yet. Development uses public datasets (UCI Student Performance, OULAD) plus a *clearly labelled synthetic* Indian-context generator. Synthetic data validates plumbing only; it never evidences real-world model effectiveness (Principle 18 of the master brief).
- **C3 Timeline:** 30-week roadmap (calendar-aligned to 6 months + buffer).
- **C4 Budget:** ₹0 infrastructure target — Docker Compose on a local machine; free-tier CI.
- **C5 Privacy design:** DPDP Act 2023 and Rules 2025 have phased commencement. The package is a privacy-by-design plan, not a legal compliance certification. Child-related requirements and specific exemptions depend on the provision, date, purpose and conditions; no blanket consent or exemption conclusion is made. The dated status, including the 2025 Rules corrigendum and 2026 Removal of Difficulties Order, is recorded in `RESEARCH_METHODOLOGY.md` §11.1. Before real personal data is used, the institution must review the provisions then in force, purpose, notices/consent or other applicable basis, exemptions, retention and safeguards with qualified guidance. Minimize fields; fairness-audit demographics are separately governed and excluded from production features by default.
- **C6 Academic integrity:** all research writing original; every citation verified; no fabricated results.

## 8. Assumptions

- A1 Each participating institution can supply its grading scheme (pass %, internal/external weightage) as configuration.
- A2 Attendance and marks may be entered manually or imported from CSV/Excel; paper-to-digital entry effort is acceptable for a pilot institution.
- A3 The default 75% attendance eligibility norm (AICTE/UGC practice) is configurable, not hardcoded, because regulations leave the minimum to institutional policy.
- A4 One pilot institution (real or simulated) is available for demonstration by Phase 11.

## 9. Unresolved Decisions (guide / institution approval required)

| # | Decision | Owner | Needed by | Default if unresolved |
|---|----------|-------|-----------|----------------------|
| D1 | Real institutional data authorization and approved minimized extract (do not assume pseudonymized data is anonymous) | Team + institution | Before any real-data handling | Proceed with public + synthetic data only |
| D2 | Default grading scheme template (university 40% pass vs school board 33%) | Member A + guide | Phase 7 | University semester pattern, 40% pass, CIE 30 / SEE 70 weightage, configurable |
| D3 | Attendance rules (late counts as present? condonation %) | Member A | Phase 7 | Late ≠ present; 75% norm; no condonation logic in v1 |
| D4 | Deployment target (local demo vs college server vs free cloud) | Team lead | Phase 11 | Docker Compose on demo laptop; cloud optional |
| D5 | UI language (English-only vs bilingual labels) | Member C | Phase 8 | English-only |
| D6 | TypeScript compiler version (5.9.x stable vs 7.x native port) | Member C | Phase 1 | Pin 5.9.x; revisit when plugin ecosystem catches up |
| D7 | Team member names and individual skill levels | Team | Phase 1 | Placeholder roles A–D |
| D8 | Approve C1 policy risk thresholds and whether pass probability is required when unavailable | Guide + pilot institution | Before Phase 6 | Candidate rule in RESEARCH §5.3, clearly configurable and unvalidated |
| D9 | Approve supervised outcome-risk bands and UCI threshold sensitivity analysis | Guide | Before Phase 5 | Candidate thresholds are explicit provisional research definitions; publish sensitivity results |
| D10 | Confirm S1/S2/S3 event schedule matches pilot institution's term calendar and assessment order | Guide + institution | Before Phase 4 | Use event definitions in RESEARCH §5.1; revise/version scenario map if schedule differs |
| D11 | Approve institutional privacy review, lawful basis/consent route, age handling, retention periods and deletion exceptions before any real-data processing | Guide + institution | Before Phase 3 real data | Public datasets and labelled synthetic data only until approval |
| D12 | Approve report/model provenance and access-retention policy for audit and deletion requests | Guide + institution | Before Phase 7 | Least data necessary, restrict access, no unsupported anonymization claims |

## 10. Phase Gates

Phases 0–12 (see `DEVELOPMENT_ROADMAP.md`) each end in a gate: acceptance criteria in `ACCEPTANCE_CRITERIA.md` must pass and TASKS.md must be updated before work continues. This revised Phase 0 package is delivered for review; Phase 1 remains unapproved and must not begin until the guide explicitly approves the package and open decisions.

## 11. Ethical Position (binding for all phases)

1. Risk outputs distinguish policy-based triage from supervised predictions of future outcomes; both are advisory and require human review, never automated disciplinary, admission or expulsion decisions.
2. SHAP contributions are **evidence of model association, not proof of causation**; fixed disclaimers appear wherever explanations render.
3. Predictions are **probabilistic estimates with uncertainty**, not verdicts; every prediction surface carries target/source, model or policy version, scenario and limitations.
4. Student privacy: role-scoped access, institution isolation, no cross-student identity exposure via similarity, audit logging of sensitive reads, and no real-data use before institutional review.
5. Fairness: subgroup error disparities are measured and reported; protected attributes are excluded from production feature sets by default.
6. Intervention reporting is descriptive. Similarity search and before/after changes do not prove intervention effectiveness or causality.
7. Synthetic data demonstrates application plumbing only; no synthetic metric is represented as evidence of real-world predictive performance.
