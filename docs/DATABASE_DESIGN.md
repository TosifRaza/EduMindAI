# EduMind AI — Database Design

**Version:** 1.1 · **Date:** 2026-11-28 · **Engine:** PostgreSQL 17
**Conventions:** snake_case, plural table names, `id BIGINT GENERATED ALWAYS AS IDENTITY` primary keys, `created_at TIMESTAMPTZ NOT NULL DEFAULT now()` on persisted rows, and `updated_at` on mutable entities (omitted below for brevity). Immutable history/event tables such as audit logs need not have `updated_at`. FKs indexed, soft-deletes avoided (status columns instead), money-like values `NUMERIC(6,2)`, percentages `NUMERIC(5,2)`.

---

## 1. Design principles

1. **Normalized first (3NF):** marks stored once per assessment result; aggregates (attendance %, semester %) are computed in queries/materialized views, never hand-maintained columns that can drift.
2. **Institution isolation is structural:** every tenant-owned table carries `institution_id` FK (see §7). Cross-tenant joins are impossible through correctly-scoped repository queries, and enforced by tests.
3. **Immutability where truth matters:** uploaded dataset files, dataset versions, predictions, audit logs are append-only. Corrections happen as *new* rows with references, so history is reconstructible.
4. **Configurable policy:** grading bands, pass %, attendance thresholds live in configuration tables, not in code constants or CHECK assumptions.
5. **JSONB for honest snapshots:** prediction feature snapshots, SHAP values, quality reports, experiment configs — schema-flexible and historically faithful.
6. **No duplicate sources of truth:** e.g., `predictions` references `model_versions`; a report references the dataset version it was built from.

## 2. Entity groups and verified inventory

Counts below enumerate every distinct table name specified in this document. `study_habit_profiles` belongs to academic records and `study_planner_items` belongs to action/output.

- **A. Identity & tenancy (7):** institutions, users, roles, permissions, role_permissions, refresh_tokens, audit_logs
- **B. Academic structure (8):** departments, courses, semesters, subjects, grading_schemes, grading_bands, enrollments, teacher_subject_assignments
- **C. People (2):** students, teachers
- **D. Academic records (9):** attendance_records, assignments, assignment_submissions, assessments, assessment_results, examinations, examination_results, academic_history, study_habit_profiles
- **E. Data & ML (9):** datasets, dataset_versions, preprocessing_jobs, feature_configs, ml_experiments, model_versions, predictions, risk_assessments, model_monitoring_snapshots
- **F. Action & output (5):** recommendations, interventions, notifications, reports, study_planner_items

**Verified total: 40 tables (7 + 8 + 2 + 9 + 9 + 5).** This is a design inventory, not a claim that migrations already exist. ERD of the core relationships in §9; full DDL is deferred to implementation.

## 3. Group A — Identity & tenancy

**institutions** — `id PK`, `name`, `code UK`, `address`, `city`, `state`, `country`, `contact_email`, `academic_pattern` (enum: semester/annual/yearly2)
**users** — `id PK`, `email CITEXT UNIQUE`, `password_hash`, `full_name`, `role_id FK→roles`, `scope_kind` (platform/institution), `institution_id FK→institutions NULL` (NULL only for platform scope), `is_active BOOL DEFAULT true`, `auth_version INT NOT NULL DEFAULT 1`, `activated_at NULL`, `deactivated_at NULL`, `last_login_at NULL`, `failed_login_count`, `locked_until NULL`, `UNIQUE(institution_id, id)`, composite FK `(role_id, scope_kind)` → roles, CHECK `(scope_kind='platform' AND institution_id IS NULL) OR (scope_kind='institution' AND institution_id IS NOT NULL)`. Seed `super_admin` with platform scope and all other roles with institution scope. Public registration cannot choose a privileged role.
**roles** — `id PK`, `name UK` (super_admin, institution_admin, teacher, student), `scope_kind` (platform/institution), `description`, `UNIQUE(id, scope_kind)`
**permissions** — `id PK`, `code UK` (e.g., `attendance:write`, `model:promote`), `description`
**role_permissions** — `role_id FK`, `permission_id FK`, `PK(role_id, permission_id)`
**refresh_tokens** — `id PK`, `user_id FK`, `token_hash CHAR(64) UNIQUE` (SHA-256 hex), `family_id UUID` (rotation family), `expires_at`, `revoked_at`, `replaced_by_id FK→refresh_tokens`, `created_ip INET`
**audit_logs** — `id PK`, `actor_user_id FK NULL`, `institution_id FK NULL`, `action` (e.g., `auth.login.failed`, `risk.acknowledged`, `model.promoted`), `entity_type`, `entity_id BIGINT NULL`, `detail JSONB`, `ip_address INET`, `created_at` — **append-only; no UPDATE/DELETE grants in production role**

## 4. Group B — Academic structure

**departments** — `id PK`, `institution_id FK`, `name`, `code`, `UNIQUE(institution_id, id)`, `UNIQUE(institution_id, code)`
**courses** — `id PK`, `institution_id FK`, `department_id FK`, `name`, `code`, `degree_type` (ug/pg/diploma), `duration_semesters` (default 6 for MCA), `UNIQUE(institution_id, id)`, `UNIQUE(institution_id, department_id, code)`
**semesters** — `id PK`, `institution_id FK`, `course_id FK`, `academic_year` (e.g., 2026-27), `term_number` (1..duration), `start_date`, `end_date`, `status` (upcoming/active/completed), `UNIQUE(institution_id, id)`, `UNIQUE(institution_id, course_id, academic_year, term_number)`
**subjects** — `id PK`, `institution_id FK`, `department_id FK`, `code`, `name`, `credits`, `semester_number`, `subject_type` (theory/practical/combined), `grading_scheme_id FK NULL` (falls back to institution default), composite FK to department within institution, `UNIQUE(institution_id, id)`
**grading_schemes** — `id PK`, `institution_id FK`, `name`, `is_default BOOL`, `pass_percent NUMERIC(5,2) DEFAULT 40.00`, `cie_max`, `see_max`, `cie_weight_percent`, `late_counts_as_present BOOL DEFAULT false`, `UNIQUE(institution_id, id)`
**grading_bands** — `id PK`, `institution_id FK`, `scheme_id FK`, `grade` (A/B/C…), `min_percent`, `max_percent`, `grade_point NUMERIC(3,1)`, `is_pass BOOL`; composite FK `(institution_id, scheme_id)` → grading_schemes
**enrollments** — `id PK`, `institution_id FK`, `student_id FK`, `subject_id FK`, `semester_id FK`, `status` (enrolled/dropped/completed), `UNIQUE(institution_id, id)`, composite FKs to students, subjects and semesters using `(institution_id, entity_id)`, `UNIQUE(student_id, subject_id, semester_id)`
**teacher_subject_assignments** — `id PK`, `institution_id FK`, `teacher_id FK`, `subject_id FK`, `semester_id FK`, `role` (coordinator/instructor), composite FKs to teacher, subject and semester within the same institution, `UNIQUE(teacher_id, subject_id, semester_id)`

## 5. Group C — People

**students** — `id PK`, `institution_id FK`, `user_id FK UNIQUE`, `enrollment_number`, `department_id FK`, `course_id FK`, `current_term_number`, `admission_year`, `status` (active/dormant/graduated/left), `guardian_name NULL`, `guardian_contact NULL`, `parental_consent_status` (not_assessed/required_pending/verified/declined/not_applicable; review per applicable law/purpose), `dob DATE NULL`, `sex` NULL **(optional audit-only; excluded from production features)**, `UNIQUE(institution_id, id)`, `UNIQUE(institution_id, enrollment_number)`, composite FK to users ensures same institution
**teachers** — `id PK`, `institution_id FK`, `user_id FK UNIQUE`, `employee_code`, `department_id FK`, `designation`, `UNIQUE(institution_id, id)`, `UNIQUE(institution_id, employee_code)`, composite FK to users ensures same institution

## 6. Group D — Academic records

**attendance_records** — `id PK`, `institution_id FK`, `enrollment_id FK`, `held_on DATE`, `session_key` (institution-defined class-period/session identifier), `status` (present/absent/late/excused), `marked_by FK→users`, `updated_by FK→users NULL`, composite FK to enrollment, `UNIQUE(enrollment_id, held_on, session_key)` — one student may have multiple sessions on the same date; duplicate same-session marks are prevented
**assignments** — `id PK`, `institution_id FK`, `subject_id FK`, `semester_id FK`, `title`, `max_marks`, `weight_percent`, `due_date`, same-institution composite FKs
**assignment_submissions** — `id PK`, `institution_id FK`, `assignment_id FK`, `student_id FK`, `marks_obtained NUMERIC(6,2) NULL`, `submitted_at NULL`, `graded_by FK→users NULL`, `UNIQUE(assignment_id, student_id)`, same-institution composite FKs
**assessments** — `id PK`, `institution_id FK`, `subject_id FK`, `semester_id FK`, `assessment_type` (internal_1/internal_2/practical/quiz), `title`, `max_marks`, `weight_percent`, `conducted_on`, same-institution composite FKs
**assessment_results** — `id PK`, `institution_id FK`, `assessment_id FK`, `student_id FK`, `marks_obtained NUMERIC(6,2)`, `graded_by FK→users`, `UNIQUE(assessment_id, student_id)`, same-institution composite FKs
**examinations** — `id PK`, `institution_id FK`, `subject_id FK`, `semester_id FK`, `exam_type` (midterm/see/supplementary), `max_marks`, `exam_date`, same-institution composite FKs
**examination_results** — `id PK`, `institution_id FK`, `examination_id FK`, `student_id FK`, `marks_obtained NUMERIC(6,2)`, `UNIQUE(examination_id, student_id)`, same-institution composite FKs
**academic_history** — `id PK`, `institution_id FK`, `student_id FK`, `course_id FK`, `term_number`, `academic_year`, `term_percent NUMERIC(5,2)`, `result_status` (pass/fail/promoted), `backlogs INT`, `credits_earned`, `source` (manual/import), same-institution composite FKs, `UNIQUE(student_id, term_number, academic_year)`
**study_habit_profiles** — `id PK`, `institution_id FK`, `student_id FK`, `semester_id FK NULL`, `weekly_study_hours NUMERIC(4,1)`, `source` (self_report/survey/teacher_report), `collected_on DATE`, same-institution composite FKs

## 7. Group E — Data & ML

**datasets** — `id PK`, `institution_id FK NULL` (NULL = public research dataset), `name`, `source_type` (upload/uci/oulad/synthetic), `description`, `licence_note`, `contains_demographics BOOL`
**dataset_versions** — `id PK`, `dataset_id FK`, `version_label`, `storage_path`, `sha256 CHAR(64)`, `row_count`, `col_count`, `schema_snapshot JSONB`, `quality_report JSONB NULL`, `scenario_tags JSONB` (feature availability metadata), `uploaded_by FK→users NULL`, `derived_from_id FK→dataset_versions NULL` (for preprocessed outputs), `UNIQUE(dataset_id, version_label)`
**preprocessing_jobs** — `id PK`, `input_version_id FK`, `output_version_id FK NULL`, `config JSONB` (imputation/encoding/scaling spec), `config_hash CHAR(64)`, `status` (pending/running/succeeded/failed), `log TEXT`, `code_commit CHAR(40)`, `created_by FK`
**feature_configs** — `id PK`, `name`, `version`, `scenario` (S1/S2/S3/PROFILE/FORECAST), `feature_list JSONB` (ordered, with types + availability metadata), `hash CHAR(64)`, `notes`, `UNIQUE(id, scenario)`
**ml_experiments** — `id PK`, `dataset_version_id FK`, `feature_config_id FK`, `task_type` (regression/pass_fail/policy_risk_rule/supervised_outcome_risk/segmentation/similarity/forecast), `scenario` (S1/S2/S3/PROFILE/FORECAST; NOT NULL), `target_column`, `algorithm`, `hyperparams JSONB`, `random_seed INT`, `split_spec JSONB`, `metrics JSONB`, `mlflow_run_id`, `status` (running/completed/failed), `notes`, `created_by FK`, `UNIQUE(id, task_type, scenario, feature_config_id)`, composite FK `(feature_config_id, scenario)` to feature_configs
**model_versions** — `id PK`, `experiment_id FK`, `task_type`, `scenario` (S1/S2/S3/PROFILE/FORECAST; NOT NULL), `version_label`, `artifact_path`, `algorithm`, `feature_config_id FK`, `metrics JSONB`, `artifact_sha256 CHAR(64)`, `mlflow_run_id`, `status` (candidate/production/archived), `promoted_by FK→users NULL`, `promoted_at NULL`, `UNIQUE(experiment_id, version_label)`, composite FK `(experiment_id, task_type, scenario, feature_config_id)` to ml_experiments — **partial unique index on `(task_type, scenario) WHERE status='production'`**. PROFILE identifies non-time-window profile tasks and FORECAST identifies forecasting models. The stored task/scenario/config key must match the experiment and feature config, so the index and provenance are implementable.
**predictions** — `id PK`, `institution_id FK`, `output_source` (model/policy_rule), `model_version_id FK NULL`, `dataset_version_id FK NULL`, `policy_version TEXT NULL`, `student_id FK`, `subject_id FK NULL`, `semester_id FK NULL`, `prediction_type` (regression/pass_prob/risk/similarity/what_if), `scenario` (S1/S2/S3/what_if), `target_label` (e.g., `see_percent`), `predicted_value NUMERIC(10,4) NULL`, `predicted_label TEXT NULL`, `probabilities JSONB NULL`, `features_snapshot JSONB`, `shap_values JSONB NULL`, `limitations_note TEXT` (fixed disclaimer text version), `created_at` — same-institution FKs for student/subject/semester; CHECK `(output_source='model' AND model_version_id IS NOT NULL) OR (output_source='policy_rule' AND policy_version IS NOT NULL)`; a policy may also reference a model version if its rule consumed that model's probability; index `(student_id, created_at DESC)`
**risk_assessments** — `id PK`, `institution_id FK`, `prediction_id FK`, `student_id FK`, `semester_id FK`, `risk_level` (low/medium/high), `risk_score NUMERIC(5,2) NULL`, `contributing_factors JSONB`, `label_source` (policy_rule/supervised_outcome_model), `policy_version NULL`, `status` (open/acknowledged/resolved/dismissed), `acknowledged_by FK→users NULL`, `acknowledged_at NULL`, `acknowledgement_note NULL`, `resolution_note NULL`, same-institution composite FKs, index `(semester_id, status)`
**model_monitoring_snapshots** — `id PK`, `model_version_id FK`, `window_start`, `window_end`, `prediction_stats JSONB`, `drift_metrics JSONB` (per-feature PSI), `performance_metrics JSONB NULL` (when labels available), `created_at`

## 8. Group F — Action & output

**recommendations** — `id PK`, `institution_id FK`, `risk_assessment_id FK NULL`, `student_id FK`, `semester_id FK NULL`, `category` (attendance/assignment/subject_practice/mentoring/study_habits), `text`, `source_rule` (e.g., `ATT_BELOW_65`), `priority INT`, `status` (open/accepted/completed/dismissed), same-institution composite FKs
**interventions** — `id PK`, `institution_id FK`, `student_id FK`, `risk_assessment_id FK NULL`, `created_by FK→users`, `intervention_type` (mentoring/counselling/remedial_class/attendance_plan/parent_contact), `description`, `start_date`, `end_date NULL`, `status` (planned/ongoing/completed/cancelled), `outcome_note NULL`, `outcome_metrics JSONB NULL` (e.g., `{attendance_before: 58.2, attendance_after: 74.0, window_days: 30}`), `outcome_recorded_at NULL`, same-institution composite FKs
**notifications** — `id PK`, `institution_id FK`, `user_id FK`, `type`, `title`, `body`, `is_read BOOL DEFAULT false`, `related_entity JSONB`, `read_at NULL`, same-institution composite FK to user
**reports** — `id PK`, `report_type` (student_performance/student_risk/department_performance/semester_comparison/model_evaluation/dataset_quality/intervention_progress), `requested_by FK`, `institution_id FK NULL` (NULL only for platform-level report), `semester_id FK NULL`, `dataset_version_id FK NULL`, `model_version_id FK NULL`, `policy_version TEXT NULL`, `params JSONB`, `file_path NULL`, `status` (pending/ready/failed), `generated_at NULL`; provenance columns identify the source used where applicable. Institution report requester and semester use tenant-consistent composite FKs; public research dataset provenance is allowed where the report purpose permits it.
**study_planner_items** — `id PK`, `institution_id FK`, `student_id FK`, `title`, `subject_id FK NULL`, `due_date`, `status`, `source` (student/recommendation), composite FKs enforce same-institution student and subject

## 9. ERD (core relationships)

```mermaid
erDiagram
    institutions ||--o{ users : "employs"
    institutions ||--o{ departments : has
    institutions ||--o{ grading_schemes : configures
    departments ||--o{ courses : contains
    courses ||--o{ semesters : "runs"
    courses ||--o{ subjects : includes
    grading_schemes ||--o{ grading_bands : defines
    users ||--o| students : "is"
    users ||--o| teachers : "is"
    students ||--o{ enrollments : "enrolled in"
    subjects ||--o{ enrollments : "has"
    semesters ||--o{ enrollments : "during"
    enrollments ||--o{ attendance_records : "tracked by"
    subjects ||--o{ assessments : has
    assessments ||--o{ assessment_results : "scored by"
    subjects ||--o{ examinations : has
    examinations ||--o{ examination_results : "scored by"
    students ||--o{ academic_history : accumulates
    datasets ||--o{ dataset_versions : versions
    dataset_versions ||--o{ preprocessing_jobs : "input to"
    preprocessing_jobs ||--o| dataset_versions : "produces"
    dataset_versions ||--o{ ml_experiments : "trains on"
    ml_experiments ||--o{ model_versions : yields
    model_versions ||--o{ predictions : generates
    predictions ||--o| risk_assessments : triggers
    risk_assessments ||--o{ recommendations : "drives"
    students ||--o{ interventions : receives
    users ||--o{ audit_logs : "acts in"

    users { bigint id PK
            citext email UK
            bigint institution_id FK
            bigint role_id FK }
    students { bigint id PK
              bigint user_id FK
              bigint institution_id FK
              varchar enrollment_number
              int current_term_number
              varchar status }
    dataset_versions { bigint id PK
                       bigint dataset_id FK
                       varchar sha256
                       jsonb schema_snapshot
                       jsonb scenario_tags }
    ml_experiments { bigint id PK
                     bigint dataset_version_id FK
                     varchar task_type
                     varchar algorithm
                     int random_seed
                     jsonb metrics }
    model_versions { bigint id PK
                     bigint experiment_id FK
                     varchar status
                     jsonb metrics }
    predictions { bigint id PK
                  bigint model_version_id FK
                  bigint student_id FK
                  varchar scenario
                  jsonb features_snapshot
                  jsonb shap_values }
```

## 10. Indexing plan (beyond FK indexes)

| Table | Index | Serves |
|---|---|---|
| users | `UNIQUE(email)`; `idx_users_institution` | login, admin lists |
| students | `UNIQUE(institution_id, enrollment_number)`; `(institution_id, status)`; trigram `GIN(full_name)` for search | student search |
| attendance_records | `UNIQUE(enrollment_id, held_on, session_key)`; `(held_on)` | duplicate prevention per session, daily registers |
| examination_results | `UNIQUE(examination_id, student_id)` | idempotent mark entry |
| predictions | `(student_id, created_at DESC)`; `(model_version_id, created_at DESC)` | student timeline, monitoring windows |
| risk_assessments | `(semester_id, status)`; `(student_id, status)` | teacher risk board |
| audit_logs | `(institution_id, created_at DESC)`; `(action)` | audit viewer |
| dataset_versions | `UNIQUE(dataset_id, version_label)`; `(sha256)` | duplicate-upload rejection |
| model_versions | partial unique `(task_type, scenario) WHERE status='production'` | single production model guarantee |
| notifications | `(user_id, is_read, created_at DESC)` | notification centre |

## 11. Multi-tenant data isolation

- Tenant-owned academic and user rows store `institution_id`. Dependent records repeat it so PostgreSQL can enforce composite foreign keys such as `(institution_id, student_id) → students(institution_id, id)`, `(institution_id, subject_id) → subjects(institution_id, id)` and corresponding semester, teacher, assessment, assignment, actor-user and enrollment references. This prevents cross-tenant links even if an application query is faulty. For actor references that may be super-admin actions, use a separately audited platform-action path rather than weakening tenant FKs on ordinary tenant rows.
- `users` stores `scope_kind`; a CHECK couples scope to nullability of `institution_id`, and a composite FK to `roles(id, scope_kind)` makes the scope agree with the assigned role. The seeded role definitions designate only `super_admin` as platform scope. Public registration creates only student accounts through an institution-issued/invitation flow; privileged accounts are provisioned by authorized admins.
- Tables whose scope derives from a student (academic_history, predictions, risk assessments, recommendations, interventions, study_habit_profiles, study_planner_items) carry both `institution_id` and student reference, with composite FK. Research-wide model artifacts and public datasets may be platform-scoped; tenant uploaded datasets and their versions inherit and enforce their institution through composite keys.
- Reports store institution scope plus nullable semester/dataset-version/model-version provenance. A platform-level report may have NULL institution; student/semester reports must have a same-institution semester reference.
- Every tenant repository query still requires scope. `super_admin` cross-tenant reads use an explicit audited path. PostgreSQL RLS is an additional hardening option, not a substitute for composite FKs and service authorization.

## 12. Relationship and deletion rules

- Use `ON DELETE RESTRICT` for institutions, users, academic structure, source datasets, dataset versions, experiments, model versions and records referenced by audit/report/prediction history. These are deactivated/archived, not cascaded away.
- Use `ON DELETE CASCADE` only for pure dependent join/config detail rows such as role_permissions and grading_bands when their parent is removed under controlled administration. For academic records, prefer status transitions or retention workflows; do not cascade-delete marks, attendance, predictions or audit logs.
- Nullable references have explicit meanings: tenant `users.institution_id` is NULL only for super_admin; dataset institution is NULL only for public research data; dataset/model/semester provenance in reports is NULL only when that source does not apply; ungraded submissions may have NULL marks/submission/graded_by; refresh token replacement and audit actor may be NULL for initial/automated events.
- `audit_logs` remains append-only and records before/after state or a minimal change summary where appropriate. Retention and access to audit data need institution policy approval; sensitive values and credentials are never copied into audit details.

## 13. Migration & seeding strategy

- Alembic migrations, one logical change per revision, autogenerate + manual review; migrations forward-only, never edited after being applied to staging.
- Seed script `scripts/seed_demo.py` (idempotent): 2 institutions, grading schemes, departments/courses (MCA 6 terms), ~600 synthetic students, teachers, enrollments, a year of attendance, assessments + marks, academic history — all via the synthetic generator (seed 42).
- Seed data clearly flagged `source_type='synthetic'`; UI watermark applies.
- Fixtures for tests: minimal, factory-based (`factory_boy`), never shared mutable state.

## 14. Retention & privacy-by-design notes

- This design is not a legal compliance certification. Retention periods, lawful basis, consent/notice process and deletion exceptions require the institution and guide to approve after current law and institutional record rules are reviewed. Do not implement a blanket “active + 5 years” rule without that decision.
- `predictions.features_snapshot` omits direct identifiers, but feature combinations or internal IDs may still be linkable. It is pseudonymized/reduced data, not automatically anonymous. Access, retention and export controls apply.
- Optional demographic fields are purpose-limited and excluded from production features by default. Their collection, use for fairness analysis, and deletion need separate authorization and documented necessity.
- A deletion request workflow must identify related source rows, imports, derived data, cached reports, backups and model artifacts; determine what can be erased, restricted or retained under applicable rules; and log completion without retaining deleted personal data in the log. Re-training or artifact retirement may be required where trained artifacts retain personal information.
- Hashes are integrity tools, not anonymization. A hash-anchored record is not called anonymous unless a documented re-identification assessment supports that claim.
