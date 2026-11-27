# EduMind AI — ML Strategy (engineering specification)

**Version:** 1.1 · **Date:** 2026-11-28
**Relation to research:** `RESEARCH_METHODOLOGY.md` says *what must be scientifically true*; this document says *how the code makes it true* — package layout, pipeline contracts, artifact lifecycle, serving and monitoring.

---

## 1. Package layout

```
ml/
├── edumind_ml/
│   ├── data/            # loaders, dataset versioning, integrity (sha256), scenario tags
│   ├── features/        # feature builder + AVAILABILITY metadata + leakage validator
│   ├── preprocessing/   # sklearn ColumnTransformer factory from versioned config
│   ├── models/          # model factories (linear, tree, RF, XGB) + train/eval loops
│   ├── evaluation/      # metrics + bootstrap CIs + calibration + comparison tests
│   ├── xai/             # SHAP global/local extraction, JSON serializers
│   ├── segmentation/    # k-selection, profiles, labelling helpers
│   ├── monitoring/      # PSI, distribution stats, snapshot writer
│   └── registry/        # MLflow glue, model card generator, artifact I/O
├── pipelines/           # runnable scripts: eda.py, train.py, evaluate.py, backfill.py
├── notebooks/ → ../notebooks   # thesis EDA/experiments (read-only data access)
└── tests/               # ML unit tests (leakage, reproducibility, inference)
```

**Golden rule:** the API never trains. `pipelines/train.py` produces a candidate `model_version`; only admin approval flips `status` to `production` and changes what the app serves.

## 2. Feature engineering and the availability contract

`features/availability.py` is the enforcement point of the scenario protocol (SRS §3.8, RESEARCH §5.1):

```python
FEATURE_AVAILABILITY = {
  "attendance_pct_through_week4": ("S1", cutoff="end_teaching_week_4"),
  "prior_term_percent":          ("S1", cutoff="before_current_term"),
  "prior_failures":              ("S1", cutoff="before_current_term"),
  "first_assignment_result":     ("S2", cutoff="first_assignment_and_internal_released"),
  "first_internal_result":       ("S2", cutoff="first_assignment_and_internal_released"),
  "all_cie_midterm_results":     ("S3", cutoff="before_first_SEE_paper"),
  # target:
  "see_or_final_percent":       ("LABEL",),
}
def assert_features_allowed(names, scenario): ...  # raises LeakageError
```

- The feature builder **refuses** to emit a feature outside the requested scenario. Unit tests try to smuggle forbidden features in and assert `LeakageError`.
- Scenario cut-offs and allowed fields are specified in `RESEARCH_METHODOLOGY.md` §5.1. UCI event mapping is G3 prediction before G1 (S1), after G1 (S2), and after G2 (S3). UCI `absences` is excluded from primary comparisons because its within-year observation cutoff is undocumented. UCI columns are not application academic records: Indian app attendance-session, assignment, CIE, semester and SEE data are separate features governed by the application mapping. Dataset and feature provenance are stored with each experiment.
- Feature list, order, dtypes and config hash are frozen into the trained artifact — serving validates incoming vectors against this contract (shape, names, ranges) and rejects drift.

## 3. Task A — Regression (final / next-term marks)

- **Features:** scenario-strict per §2. **Target:** SEE % / final grade.
- **Models:** LinearRegression, Ridge (α grid), DecisionTreeRegressor, RandomForestRegressor, XGBRegressor.
- **Pipeline:** `ColumnTransformer(num: median-impute + StandardScaler | cat: mode-impute + OneHot) → estimator`, fit inside CV; joblib dump of the whole pipeline (no train/serve skew).
- **Metrics:** MAE, RMSE, R² + bootstrap 95% CI (1,000 resamples); residuals plotted and saved as artifacts.
- **Imbalance/robustness notes:** Huber loss option for outlier robustness; report performance separately on failing students (error asymmetry matters more there for our use case).

## 4. Task B — Pass/Fail classification

- **Target:** `final_percent >= scheme.pass_percent` (default 40; from grading scheme, not hardcoded).
- **Models:** LogisticRegression (class_weight='balanced'), DecisionTree, RandomForest, XGBClassifier (`scale_pos_weight` computed from training folds).
- **Metrics:** Accuracy, Precision, Recall, F1, ROC-AUC, PR-AUC, confusion matrix, Brier score; threshold chosen on validation fold (default 0.5, documented if changed); calibration via `CalibratedClassifierCV` (sigmoid for small n) — the pass probability shown to users must be *calibrated*, because risk rules (Task C) consume it.
- **SMOTE ablation:** optional, train-fold-only, reported as comparison row; not default.

## 5. Task C — policy triage and supervised outcome risk

Task C exposes two independent outputs; neither is trained from the other's predictions.

- **C1 policy risk:** `features/risk_policy.py` applies the institution-approved, versioned rule to currently available pass-probability/attendance/prior-failure inputs. It produces Low/Medium/High plus rule version and input-availability metadata. No supervised learner or macro-F1 is used to claim policy validity. Backtest the rule against actual later outcomes and report band prevalence and outcome rates separately.
- **C2 supervised outcome risk:** `features/outcome_bands.py` creates target classes directly from recorded future final outcomes using the approved grading thresholds. Train LogisticRegression, RandomForest and XGBoost against those actual outcome labels, within the availability scenario. UCI targets use G3-derived bands; Indian application records use institution-approved final outcomes. Record dataset, target definition, scenario, feature config and split provenance.
- **Metrics for C2:** Macro-F1, per-class precision/recall, confusion matrix and calibration against held-out actual outcomes. Threshold/decision tuning stays in validation folds. Report C1 backtest and C2 classifier metrics in separate tables.
- **Why not learn labels from model predictions:** a learner trained on pseudo-labels from a risk or pass/fail model imitates that model's boundary and inherits its mistakes and calibration. Evaluation against the same pseudo-label source only measures imitation, not prediction of actual academic outcomes. Such an experiment, if later approved, is named policy distillation and is excluded from the outcome-prediction claims.
- **Serving:** persist output source (`policy_rule` or `supervised_outcome_model`), policy/target version, model/dataset provenance where applicable, scenario and limitations. Risk rows remain advisory and require educator review (FR-MLS-02).

## 6. Task D — Segmentation (K-Means / Hierarchical)

- **Features:** standardized interpretable profile: cumulative attendance, assignment avg, internal avg, prior term %, trend slope (term % over terms), weekly study hours, prior failures.
- **k selection:** k ∈ [2..8]; silhouette (max), Davies-Bouldin (min), elbow; choose by consensus and report all curves (thesis figure).
- **Labelling:** centroid inspection table auto-generated (z-scores per dimension); names mapped only when interpretable (High Performing / Consistent / Average / Improving / At-Risk), else "Cluster k"; mapping table stored in `feature_configs`/experiment notes.
- **Stability:** ARI across 50 bootstrap resamples; hierarchical (Ward, correlation metric) reported as comparison.
- **Serving:** students mapped to current segment; segment profile page (aggregate stats only).

## 7. Task E — Similar students (KNN)

- **Features:** same profile vector as Task D, cosine or euclidean on standardized space; k=5.
- **Privacy contract (binding):** teacher-only endpoint; retrieval restricted to the same institution + same cohort (course + term). Responses contain aggregate neighbour-profile summaries and similarity traits only; no names, enrollment numbers, internal IDs or row-level matched-record identifiers. Student-facing view shows cohort percentile benchmarks only. Do not describe profile data as anonymous solely because direct identifiers are omitted.
- **Validation:** manual audit fixture — construct known-similar synthetic profiles and assert retrieval; similarity explanations displayed as *shared traits* (e.g., "similar attendance band, similar internal scores").

## 8. Explainable AI integration

- `xai/` wraps TreeExplainer (RF/XGBoost) and LinearExplainer/KernelExplainer (linear/small models) behind one interface: `explain(model, vector) → {base_value, contributions: [{feature, value, shap}]}`.
- **Global artifacts** per training run: mean|SHAP| table, beeswarm PNG (thesis), top-feature dependence plots — stored with the model version.
- **Local per-prediction:** top-k signed contributions serialized to `predictions.shap_values` (JSONB) at prediction time; UI renders base → f(x) style bar list with the fixed causation disclaimer (SRS NFR/ethics).
- **Consistency report:** RF vs XGBoost top-10 rank comparison (RQ2) generated in `pipelines/evaluate.py`.

## 9. What-if simulator

- Endpoint receives `{student context or raw feature dict, modifications: {attendance_pct_cumulative: 85, weekly_study_hours: 5}}`; service clamps to feasible ranges (0–100 %, 0–40 h), runs **real** inference on the modified vector with the production model, persists `prediction_type='what_if'`, returns delta vs current prediction.
- UI copy (fixed strings): "Hypothetical estimate from the model — not a guarantee. Changing one input in a simulation does not change real behaviour."

## 10. Temporal forecasting (guarded)

- Enabled only for datasets with genuine sequences (`min_sequence_length=3` completed terms for per-student trend; weekly windows for OULAD).
- Implementation: naive last-value + linear-trend baselines; then gradient boosting on lagged/rolling features if baselines beaten (expanding-window backtest, MAPE/MAE). No LSTM in v1 — insufficient data, documented limitation.
- Weekly early-warning features (engagement slope, days-inactive) follow the i-JET 2026 time-windowing protocol (L8) on OULAD.

## 11. Experiment tracking & registry

- **MLflow** local backend (`mlruns/`, PG optional): every run logs dataset sha256 + version id, feature config hash, git commit, seed, hyperparams, metrics (with CIs), artifacts (pipeline.joblib, metrics.json, model_card.md, SHAP figures).
- **model_versions** table = production truth (status lifecycle candidate → production → archived; a partial unique index on its stored `(task_type, scenario)` guarantees one production model per key. Composite foreign keys require that key to equal the referenced experiment and feature configuration.)
- **Model card** (auto-generated markdown): dataset, scenario, features, metrics + CIs, subgroup deltas, limitations, approved-by, approval date — attached to the registry row and shown in the admin UI.
- Promotion flow: candidate beats production baseline on the *frozen test protocol* → institution admin/super admin approves → audit log + notification; no auto-promotion ever (FR-MLS-06).

## 12. Monitoring

- **PSI per feature** (10-bin reference quantiles, ε-smoothing): <0.1 stable, 0.1–0.25 moderate, >0.25 significant → snapshot + notification to admins.
- **Prediction drift:** weekly histogram of predicted probabilities/values vs training reference (KS statistic reported).
- **Performance decay:** when labels arrive (results declared), windowed metrics computed vs training metrics; alert if ROC-AUC drop > 0.05 or MAE inflation > 20%.
- Snapshot rows in `model_monitoring_snapshots`; admin dashboard charts; retraining trigger is *advisory* — humans run `pipelines/train.py` and go through the approval flow.
- Retrain workflow: new dataset version approved → same feature config (or reviewed bump) → train candidates → compare on frozen test protocol → promote. Config drift beyond the recorded hash requires a new feature_config version + guide sign-off.

## 13. Reproducibility checklist (enforced by tests)

1. `pip freeze` locked (`requirements-lock.txt`); seeds recorded (42 default).
2. Same dataset version + config + seed ⇒ identical metrics within ±0.005 (test `test_reproducibility`).
3. Preprocessing derived from a config hash; re-run produces byte-identical processed file hash.
4. Every artifact carries provenance sidecar (`{dataset_sha, config_hash, seed, git_commit, created_at}`).
5. Leakage tests (RESEARCH §6.2) in CI, blocking merge.

## 14. Expected results framing (honesty clause)

No empirical result is available at Phase 0. The information-timing hypothesis is that later UCI grade events (G1/G2) may improve G3 prediction; this is a hypothesis to test, not a guaranteed result. On synthetic DS-3, metrics demonstrate plumbing only — every synthetic-data report carries a SYNTHETIC watermark and the sentence: *"These figures validate the system, not real-world predictive power."*

Do not treat an expected metric range as a result or acceptance threshold. Actual results are computed from recorded runs only; no performance number is filled in before experiments.
