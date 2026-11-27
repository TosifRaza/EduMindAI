# Phase 0 Independent Audit Correction Report

**Revision:** 1.0 · **Date:** 2026-11-28 · **Status:** Revised documentation delivered; guide approval pending

This report records the independent-review issues, their original locations and the document changes made. It is a documentation audit record, not evidence that software has been implemented or tested. No backend, frontend, migration, database, or ML implementation code was created. Phase 1 has not started.

## 1. Corrections and original locations

| Issue | Original location(s) | Resolution and checked destination(s) |
|---|---|---|
| Policy-based risk labels and supervised outcome predictions were conflated | `RESEARCH_METHODOLOGY.md` §§5.3, 6.3–6.4; `ML_STRATEGY.md` §5; SRS FR-MLS-01; TASKS Phase 6 | Defined C1 as an institution-configurable advisory policy rule and C2 as a supervised model trained only on recorded future outcomes. They have distinct target provenance, validation and reporting. See Research §§5.3, 6.4 and ML Strategy §5. |
| Classifier trained on another model's predicted labels could be mistaken for future-outcome prediction | Research §5.3; ML Strategy §5 | Explained that pseudo-label training imitates the source model and inherits its errors; agreement with pseudo-labels is not outcome validation. Any optional future imitation experiment must be explicitly named policy distillation and excluded from outcome claims. |
| UCI feature set and application field mapping were underspecified | Research §§3.1, 5.1; ML Strategy §2; SRS §6; README | Listed all 33 UCI columns, mapped G1/G2/G3 to event-based benchmark scenarios, excluded `absences` from primary comparison due to unclear observation timing, and distinguished the school benchmark from Indian university CIE/SEE/attendance data. |
| S2/S3 timing was ambiguous | Research §5.1; ML Strategy §2; SRS §1.3 | Defined S1 at end of teaching week 4 before graded assessments; S2 after first assignment and first internal results release and before the next assessment; S3 after all CIE/midterm results release and before the first SEE paper. UCI analogues are before G1, after G1, and after G2 respectively. |
| Repeated cross-validation fold scores were treated as independent for Wilcoxon testing | Research §§5.2, 6.3; Roadmap Phase 5; TASKS Phase 5; Acceptance Phase 5 | Replaced inferential Wilcoxon-on-folds with the same locked test students, paired predictions, student-level paired bootstrap CIs and explicit dependence limits. CV folds are for selection/descriptive stability only. Any Wilcoxon test is exploratory only. |
| KNN similarity was framed as intervention matching/effectiveness evidence | Research §10; ML Strategy §7; SRS FR-RIN-02; acceptance criteria; risk register | Reframed KNN as descriptive profile retrieval. Added baseline/follow-up observations and confounders; explicitly states similarity is not causal matching and does not prove effectiveness. |
| Synthetic data could be confused with evidence | Charter §§4, 7, 11; Research §§3.3, 11; ML Strategy §14; SRS FR-REP-02; README | Preserved synthetic data for end-to-end application demonstrations with visible watermark and explicit statement that metrics validate plumbing only. No synthetic metric is evidence of real-world predictive effectiveness. |
| Database table total and group assignments were incorrect | `DATABASE_DESIGN.md` §§2, 4–8; README; Roadmap Phase 7; TASKS Phase 7; Acceptance Phase 7 | Recounted the enumerated tables: A 7 + B 8 + C 2 + D 9 + E 9 + F 5 = **40 tables**. `study_habit_profiles` is academic records; `study_planner_items` is action/output. This is the design inventory, not an implemented schema. |
| Production uniqueness referenced a nonexistent task/scenario key | Database §§7, 10; ML Strategy §11; Acceptance §3 | Added stored `task_type` and `scenario` to model versions, constrained to the referenced experiment and feature configuration by composite FKs; partial unique index is now implementable on `(task_type, scenario) WHERE status='production'`. |
| Tenant isolation depended too heavily on application queries | Database §§3–8, 11–12; System Architecture §§6, 9; SRS NFR-05; Acceptance Phase 7 | Added institution scope columns, composite FK requirements, role/scope constraint, cross-tenant invalid-reference acceptance checks, and restrictive deletion rules. Service-level scoping and audit remain required. |
| Attendance uniqueness prevented multiple same-day sessions | SRS FR-ATT-01; Database §§6, 10; Acceptance §3; TASKS Phase 7 | Uniqueness is now `(enrollment_id, held_on, session_key)`, permitting multiple sessions on a date while preventing duplicate marks for the same session. |
| Reports lacked explicit provenance | Database §8; SRS FR-REP-02; Acceptance §3 | Reports now include nullable `semester_id`, `dataset_version_id`, `model_version_id` and `policy_version`; tenant requester/semester references are constrained. Output shows applicable dataset/model/policy/semester provenance and limitations. |
| Nullable relationships/deletion/audit design needed clarification | Database §§3–8, 12, 14 | Documented nullable-field meanings, same-tenant relationship expectations, RESTRICT vs limited CASCADE policy, append-only audit constraints, and that audit details must not retain credentials or unnecessary sensitive values. |
| Immediate deactivation conflicted with 30-minute access JWT | SRS FR-AUTH-02/07; System Architecture §§4.1, 9; Acceptance Phase 7 | Access token remains 30 minutes, but each request checks current active status, role, institution and `auth_version`. Deactivation or role/scope change increments the version, invalidating existing tokens on their next request. |
| Refresh cookie and CSRF behaviour was vague | SRS FR-AUTH-02–04; System Architecture §§4.1, 9 | Refresh token is HttpOnly, Secure, SameSite=Strict, path-scoped and rotated; access token is held in SPA memory. Refresh/logout require CSRF custom-header token and Origin/Referer validation. |
| Public registration could assign privileged roles | SRS FR-AUTH-01/09; System Architecture §9; Database §3; Acceptance Phase 7 | Public registration is limited to student accounts through an institution-issued/invitation flow; role and institution are server-derived. Staff roles are provisioned by admins; super-admin is platform-provisioned. |
| Authorization rules by role were only summarized | SRS §§1.4–1.6; System Architecture §9.1; Acceptance role matrix | Documented resource-level ownership, subject assignment, tenant scope, administration and cross-tenant audit checks for student, teacher, institution admin and super admin. UI guards are not authorization. |
| Blanket under-18 consent statement and compliance certainty were too broad | Charter C5; SRS §1.5/NFR-12; Research §11; Database §14; Risk Register | Replaced with context-specific review language. Noted that the Act has phased commencement and child provisions include prescribed classes/purposes/conditions; no blanket consent or blanket exemption conclusion is asserted. Documents are privacy-by-design planning, not legal certification. |
| DPDP commencement, corrigendum, 2026 order and child/research exemptions were not recorded | Charter C5; SRS §1.5; Research §11; Risk Register | Added the phased dates from G.S.R. 843(E)/846(E), noted G.S.R. 892(E) and S.O. 5458(E), and documented that child/research exceptions are provision-, date-, purpose- and condition-specific. The educational-institution child exemption is noted as limited to specified tracking/monitoring for educational activities or safety; applicability is not assumed. Primary-source links and review date are in Research §11.1. Recheck before real-data use. |
| Retention/deletion/anonymization claims were unsupported | Database §14; Research §11; README; Risk Register | Removed fixed “active + 5 years” and automatic “hash-anchored anonymous” claims. Added approval-dependent retention/deletion workflow spanning derived data, reports, backups and artifacts. Hashing is explicitly not anonymization; identifiers removed from snapshots do not guarantee anonymity. |
| Requirement traceability and acceptance tests reflected old assumptions | SRS §7; Acceptance §§1–5; TASKS; Roadmap | Added an FR/NFR group-level mapping across all current requirement IDs to phase tasks, acceptance evidence and design sources; updated M0 and the corrected role/security/privacy/ML/database criteria. Phase 1 will expand test names and evidence links; no implementation is implied. |

## 2. Database inventory (verified by enumerating documented table definitions)

| Group | Tables | Count |
|---|---|---:|
| A. Identity & tenancy | institutions, users, roles, permissions, role_permissions, refresh_tokens, audit_logs | 7 |
| B. Academic structure | departments, courses, semesters, subjects, grading_schemes, grading_bands, enrollments, teacher_subject_assignments | 8 |
| C. People | students, teachers | 2 |
| D. Academic records | attendance_records, assignments, assignment_submissions, assessments, assessment_results, examinations, examination_results, academic_history, study_habit_profiles | 9 |
| E. Data & ML | datasets, dataset_versions, preprocessing_jobs, feature_configs, ml_experiments, model_versions, predictions, risk_assessments, model_monitoring_snapshots | 9 |
| F. Action & output | recommendations, interventions, notifications, reports, study_planner_items | 5 |
| **Total** |  | **40** |

## 3. Research scenario and target definitions

| Scenario/track | Cut-off or label source | Prediction/evaluation target |
|---|---|---|
| Application S1 | End of teaching week 4, before first graded assignment/internal; attendance recorded through week 4 plus pre-term history/context | Current-term final/SEE result |
| Application S2 | First assignment and first internal results released; before the next assessment | Current-term final/SEE result |
| Application S3 | All CIE/midterm results released; before first SEE paper | Current-term final/SEE result |
| UCI S1 | Before G1; non-grade survey/context fields only; exclude ambiguously timed `absences` | G3 |
| UCI S2 | After G1, before G2 | G3 |
| UCI S3 | After G2 | G3 |
| C1 policy risk | Versioned institution rule over available indicators, currently candidate thresholds | Policy band and later-outcome rates (descriptive; not model accuracy) |
| C2 supervised outcome risk | Actual recorded future outcome; never another model's prediction | UCI: G3 <10/20 = High risk, 10–<12 = Medium, ≥12 = Low; Indian data: below pass = High, pass to <10 percentage points above pass = Medium, otherwise Low. Thresholds require guide approval and sensitivity analysis. |

## 4. Requirement traceability and acceptance coverage

| Requirement area | Revised acceptance evidence |
|---|---|
| Research scenario / targets | Acceptance Phase 5–6 and §3 criteria for cut-off leakage, actual target lineage, separate C1/C2 reporting |
| Database and tenant isolation | Acceptance Phase 7 for 40-table count, composite-FK cross-tenant rejection, session uniqueness and implementable registry key |
| Security / authorization | Acceptance Phase 7 for student-only registration, refresh CSRF, next-request revocation, complete role matrix and object scope |
| Privacy and reports | Acceptance §§3–4 for provenance, deletion/retention review, synthetic watermark and non-anonymization language |
| Task mapping | `SRS.md` §7 identifies corrected FR mappings; `TASKS.md` and `DEVELOPMENT_ROADMAP.md` have matching Phase 5–7 work items |

## 5. Unresolved decisions requiring guide or institution approval

1. D1: real-data authorization, data minimization and whether any proposed extract is sufficiently protected for the approved purpose.
2. D2–D3: institution grading and attendance rules.
3. D7: team identities and skills.
4. D8: approve C1 policy thresholds and behaviour when pass probability is unavailable.
5. D9: approve C2 outcome bands and sensitivity-analysis plan.
6. D10: confirm the proposed S1/S2/S3 event cut-offs against the pilot institution's calendar and assessment order.
7. D11: dated privacy review of applicable provisions, lawful basis/notice/consent route, age handling, retention and deletion exceptions before real-data processing.
8. D12: approve report/model provenance, audit access and retention policies.

D4–D6 remain recorded in `PROJECT_CHARTER.md` with their prior defaults. These decisions do not authorize Phase 1. The guide must explicitly approve the revised Phase 0 package before Phase 1 begins.

## 6. Final consistency audit

Cross-document checks on 2026-11-28 confirmed the requested 13 documents now agree on: (a) C1 policy versus C2 actual-outcome targets; (b) application and UCI event cut-offs; (c) paired evaluation limitations; (d) KNN's non-causal role; (e) synthetic-data honesty; (f) 40-table inventory; (g) tenant constraints and role authorization; (h) session-level attendance uniqueness; (i) report provenance; and (j) phased DPDP/privacy-by-design wording. Matching tasks and acceptance criteria are updated. The guide approval and D8–D12 decisions remain open. No implementation or empirical model result is claimed.
