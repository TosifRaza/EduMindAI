# EduMind AI — Acceptance Criteria

**Version:** 1.1 · **Date:** 2026-11-28
Every criterion is a checkable statement. Gate reviews walk this list item by item with evidence (test output, screenshot, MLflow run id, checklist signature). "Test" names follow `test_<module>_<behaviour>` conventions so this document, TASKS.md and the test suite stay traceable.

---

## 1. Global definition of done (applies to every feature)

1. Implementation merged via reviewed PR; CI green (lint + tests + build).
2. Tests exist for the behaviour — happy path + at least one failure path.
3. OpenAPI schema updated (backend) or component contract test added (frontend).
4. Audit log emitted for any state change marked "audited" in the SRS.
5. TASKS.md checkbox ticked with date; CHANGELOG.md entry when user-visible.
6. No placeholder code (`TODO`, `pass  # later`, mock data) in the merged feature.
7. Documentation touched wherever behaviour contradicts an existing doc.

## 2. Phase gate criteria

### Phase 0 — Planning (revised package delivered; guide gate pending)
- [x] Existing Phase 0 documentation inspected before correction; no application/backend/frontend/migration/ML implementation created.
- [x] Research protocol separates policy rule outputs from actual-outcome supervised targets; scenario cut-offs and UCI/app data boundary are stated consistently.
- [x] Statistical comparison limitations, descriptive intervention measurement, privacy design limits, and task/target provenance are documented.
- [x] Database inventory is enumerated and recounted as 40; corrected relationship/security and report provenance decisions are documented.
- [x] DPDP commencement schedule and qualified-review caveat are documented from official notifications; no compliance certification is claimed.
- [x] D1–D12 decisions and approvals needed are listed in PROJECT_CHARTER.md and correction report.
- [ ] **M0 guide approval:** review correction report, provisional outcome thresholds, policy thresholds, scenario event mapping, privacy review plan, and open decisions before Phase 1 begins.

### Phase 1 — Repo & CI
- [ ] `docker compose up` starts db + api; `/health` returns 200 with db connectivity.
- [ ] CI on GitHub Actions: ruff/black, eslint/prettier, pytest, Vitest, build jobs all green on a trivial commit.
- [ ] Lock files committed; versions match the verified list (SYSTEM_ARCHITECTURE §5).
- [ ] `docs/TRACEABILITY.md` scaffold created.

### Phase 2 — Foundation
- [ ] Each member completed the teach-back session (A: FastAPI DI, B: CV/leakage, C: typed client, D: Playwright).
- [ ] `notebooks/00_foundation.ipynb` runs top-to-bottom, clearly marked as practice.

### Phase 3 — Datasets
- [ ] DS-1 files present with SHA-256 recorded; licence note in dataset card.
- [ ] OULAD subset ingested (2–3 presentations) with card.
- [ ] Synthetic generator: `pytest test_generator_referential_integrity` green (FKs valid, no orphan rows, ranges sane, seed-stable).

### Phase 4 — Preprocessing & EDA
- [ ] `test_leakage_s1_forbids_current_marks`, `test_leakage_group_integrity`, `test_pipeline_fit_on_train_only` green.
- [ ] `test_preprocessing_reproducible` green (same input hash + config ⇒ identical output hash).
- [ ] EDA figure set (≥8 figures) archived with dataset version + run ids.

### Phase 5 — Core ML
- [ ] Tasks A + B trained across S1/S2/S3 using the documented event cut-offs with baseline-first table including paired CIs.
- [ ] Model comparison uses the same locked test students and paired predictions; paired student-level bootstrap CI reported; CV folds are descriptive only and no inferential Wilcoxon test treats folds as independent.
- [ ] `test_reproducibility` green (same seed/config/dataset ⇒ metrics within ±0.005).
- [ ] Calibration report exists for Task B (Brier + reliability curve artifact).
- [ ] Results honestly discussed incl. modest S1 expectation (guide sign-off).

### Phase 6 — Advanced ML & XAI
- [ ] Task C1 policy backtest reports band prevalence and later-outcome rates with uncertainty, explicitly without calling rule agreement classifier accuracy.
- [ ] Task C2 classifier target is derived from recorded G3/final outcomes; macro-F1, per-class precision/recall, calibration and confusion matrix are evaluated against held-out outcomes; no pseudo-label targets.
- [ ] Task D: k-selection curves + stability ARI + centroid table; labels mapped by profile inspection.
- [ ] Task E: privacy fixture test green (no identity fields in response contract).
- [ ] SHAP global + local artifacts generated per production-candidate model; `test_explanation_contract` green (schema, ordering, disclaimer present).
- [ ] PSI monitoring module produces a snapshot from synthetic drift data (`test_psi_flags_drift`).

### Phase 7 — Backend
- [ ] 40-table schema migrated via Alembic; table count matches `DATABASE_DESIGN.md` inventory; `alembic upgrade head` from empty DB succeeds; `downgrade -1` works.
- [ ] Auth: `test_login_success`, `test_refresh_rotation_revokes_family_on_reuse`, `test_deactivated_user_rejected`, `test_login_rate_limited_429` green.
- [ ] `test_public_registration_cannot_assign_privileged_role`, `test_refresh_cookie_csrf_required`, and `test_deactivation_invalidates_existing_access_token` green.
- [ ] RBAC: parametrized `test_role_matrix[role][endpoint]` green (student/teacher/admin/super-admin matrix from SRS §§1.6 and 3.1).
- [ ] Isolation: `test_institution_isolation[<every list endpoint>]` green — zero cross-tenant rows.
- [ ] Composite-FK tests reject cross-institution student/course/subject/semester/teacher/assessment references, including valid IDs from another tenant.
- [ ] Attendance: `test_attendance_duplicate_rejected`, `test_attendance_percentage_math` (present/late config matrix) green.
- [ ] Import: upload→validate→map→stage→approve e2e test on synthetic CSV; duplicate-hash upload rejected; quality report has no silent mutations.
- [ ] Prediction serving returns contract-complete response (model version, scenario, probabilities, SHAP top-k, limitations string).

### Phase 8 — Frontend
- [ ] All four portals render with real API data on the compose environment.
- [ ] Every data view has loading, empty and error states (component tests assert them).
- [ ] Forms validate via Zod with server-mirrored rules; inline errors shown.
- [ ] Responsive check at 360/768/1280 px — no horizontal overflow on golden pages.
- [ ] Vitest suite green; no console errors on golden paths.

### Phase 9 — Integration
- [ ] Playwright golden chain green: enrol → enter data → import → predict → risk alert → acknowledge → recommend → intervene → outcome → PDF report.
- [ ] What-if endpoint labelled hypothetical in UI; simulation rows persisted as `what_if`.
- [ ] Reports contain methodology + limitations + SYNTHETIC watermark when applicable.

### Phase 10 — QA & security
- [ ] Coverage ≥ 70% on core modules (auth, services, ML pipeline); critical-path coverage 100%.
- [ ] OWASP checklist signed (injection, authN/Z, upload, headers, CORS, rate limits, error disclosure).
- [ ] pip-audit + npm audit run; high-severity findings fixed or accepted with written justification.
- [ ] Backup/restore drill: restore a `pg_dump` + artifacts into a fresh container successfully.

### Phase 11 — Deployment
- [ ] Fresh-machine install following README only succeeds (recorded).
- [ ] Monitoring dashboard shows ≥ 1 real snapshot; registry promote/archive works with audit entries.
- [ ] User manual + installation guide delivered (screenshots match UI).

### Phase 12 — Research pack
- [ ] All 20 thesis sections present; results tables generated from MLflow exports (no hand-typed numbers).
- [ ] Reference list = verified sources only; every in-text citation resolvable.
- [ ] Viva pack (Q&A incl. risk-label defence, leakage defence, fairness limits) + demo rehearsal passed.

## 3. Module-level acceptance criteria (critical subset)

| Module | Criterion (verifiable) |
|---|---|
| Auth | Unknown-email and wrong-password return identical generic 401 (no enumeration) |
| Auth | Refresh reuse → family revoked; audit entry `auth.refresh.reuse_detected` |
| RBAC | Student cannot fetch another student's prediction (404, not 403 — no existence leak) |
| Isolation | Creating subject B in institution 2 is invisible to institution 1 queries |
| Attendance | Multiple sessions on one date can be stored; duplicate `(enrollment, date, session_key)` rejected; percentage uses distinct held sessions and late policy |
| Assessments | Marks > max rejected; edit writes before/after audit row |
| Import | 10 MB limit, wrong magic bytes, bad header each produce precise, user-readable errors |
| Predictions | Response includes `model_version`, `scenario`, `limitations_note`; UI renders them |
| Risk provenance | Policy-rule output stores `policy_version` without requiring a fictitious model; model output requires `model_version`; either may record applicable dataset and semester provenance |
| Risk workflow | Alert created as `open`; cannot auto-resolve without acknowledgement; student never sees peer risk rows |
| Similarity | Response schema has no name, enrollment, internal ID or row-level matched-record fields (schema test) |
| Registry | Second production model for same `(task_type, scenario)` blocked by partial unique index; composite FK rejects model key inconsistent with its experiment |
| Monitoring | PSI > 0.25 produces notification + snapshot row with model/dataset provenance |
| Reports | Every PDF: period, generated-at, semester/dataset/model/policy provenance where applicable, methodology, limitations sections present (parse test) |
| ML | `LeakageError` raised when S1 builder receives assignment/internal features |
| ML | UCI feature contract includes documented 33 columns; `absences` excluded from primary scenario comparisons; UCI fields cannot be relabelled as Indian university attendance/CIE data |
| ML | C2 outcome target comes from actual final outcome labels; no training/evaluation target generated from a model's prediction |
| ML | KNN similarity may retrieve profiles but APIs/reports contain no causal-matching or effectiveness claim |
| Privacy | Hashing/pseudonymization is not described as anonymization; deletion/retention claims follow an approved policy and include derived artifacts |

## 4. Non-functional acceptance

- P95 latencies measured in CI smoke run (NFR-01/02 thresholds) with seeded demo data.
- Accessibility spot-check: forms have labels, focus visible, contrast ≥ WCAG AA on key screens (axe scan of golden paths).
- Logs: structured JSON with request id; no PII values (student names/marks) in log lines — asserted by a log-scanner test.

## 5. Evidence index (maintained from Phase 5)

`docs/EVIDENCE_INDEX.md` maps every criterion above → concrete evidence artifact (test id, CI job link, screenshot path, MLflow run id, checklist signature). Updated at every gate review.
