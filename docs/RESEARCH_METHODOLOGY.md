# EduMind AI — Research Methodology

**Version:** 1.1 · **Date:** 2026-11-28
This document defines the *scientific* layer of the project: research questions, datasets, experimental protocol, evaluation and ethics. The engineering translation of these methods lives in `ML_STRATEGY.md`.

---

## 1. Research questions

| # | Research question | Answered by |
|---|---|---|
| RQ1 | How accurately can future examination performance be predicted at defined academic events (S1/S2/S3), and how does performance change as evidence becomes available? | Tasks A/B under scenario protocol (§5) |
| RQ2 | Which measurable academic-behavioural indicators (attendance, internal scores, study time, prior failures, support factors) are the strongest contributors to predicted outcomes, and how stable are those contributions across models? | SHAP global/local analysis (§7) |
| RQ3 | How do transparent policy triage rules compare with supervised models trained to predict future academic outcome bands, without conflating the two targets? | Task C (§5.3) + policy description and outcome-model evaluation (§6.4) |
| RQ4 | Do students naturally separate into interpretable performance segments, and are these segments stable? | Task D clustering + stability analysis (§5.4) |
| RQ5 | What error disparities exist across student subgroups (sex, urban/rural, school), and does excluding protected attributes degrade utility? | Fairness audit (§8) |
| RQ6 | Can intervention effects be measured honestly with observational in-platform data (before/after deltas), given the absence of randomized assignment? | Intervention outcome tracking design (§9) |

**Hypotheses (pre-registered before Phase 5 experiments):**
- H1: Tree ensembles (Random Forest, XGBoost) outperform linear baselines on S1 by ≥ 0.05 R² / ≥ 0.03 ROC-AUC on held-out data.
- H2: S3 (midterm available) accuracy is substantially higher than S1 for every model family — quantifying *how much* is a headline research contribution.
- H3: Attendance and prior failures are top-5 SHAP contributors in S1; current-term internal scores dominate in S2/S3.
- H4: Class-wise recall for the High-risk class ≥ 0.75 at an operating threshold chosen on validation data — the recall-vs-precision trade-off is documented, not hidden.
- H1–H4 are hypotheses to be *tested*, not claims; the results section will report whatever the data shows.

## 2. Literature review (verified sources)

Only sources the team actually retrieved and read are listed; bibliographic details were verified during Phase 0 (search date 2026-11-27). URLs recorded in the reference manager (Zotero) in Phase 1.

| # | Reference (as cited in thesis) | Verified via | Relevance |
|---|---|---|---|
| L1 | Cortez, P., & Silva, A. (2008). *Using data mining to predict secondary school student performance.* EUROSIS-AT. | dataset page + citing literature | Source of the primary UCI Student Performance dataset; baseline for two-grade prediction |
| L2 | Kuzilek, J., Hlosta, M., & Zdrahal, Z. (2017). *Open University Learning Analytics dataset.* Scientific Data, 4, 170171. | nature.com/articles/sdata2017171 | Large-scale VLE data enabling temporal/engagement features (32,593 students, 22 courses, 10.6M clickstream rows) |
| L3 | Yağcı, M. (2022). *Educational data mining: prediction of students' academic performance using machine learning algorithms.* Smart Learning Environments, 9, 11. | publisher metadata | Modern single-institution benchmark comparing ML algorithms on final grades |
| L4 | Islam, M. M., et al. (2025). *The integration of explainable AI in Educational Data Mining for student academic performance prediction and support system.* (ScienceDirect, openly indexed). | publisher page | XAI-integrated EDM support systems; shapes our explanation-surface design |
| L5 | Baker, R. S., & Hawn, A. (2022). *Algorithmic Bias in Education.* International Journal of Artificial Intelligence in Education, 32, 1222–1266. | Springer DOI 10.1007/s40593-021-00285-9 | Taxonomy of bias sources in educational ML; grounds the fairness audit |
| L6 | Lundberg, S. M., & Lee, S.-I. (2017). *A unified approach to interpreting model predictions.* NeurIPS 30. | NeurIPS proceedings | SHAP formalization |
| L7 | Chen, T., & Guestrin, C. (2016). *XGBoost: A scalable tree boosting system.* KDD '16. | ACM DL | XGBoost algorithm + regularized objective |
| L8 | Kuzilek et al.-adjacent recent EWS work: *An Explainable Early Warning System for Student Academic Risk Prediction Based on Time-Windowing and SHAP* (i-JET, 2026). | journal page | Confirms current best practice: XGBoost + SHAP + strict time-windowing on OULAD — validates our scenario protocol |
| L9 | India, Ministry of Electronics & IT. *The Digital Personal Data Protection Act, 2023 (No. 22 of 2023)* and DPDP Rules (2025). | Official Act and Gazette notifications; see §11.1 | Privacy-by-design context; phased commencement and provisions relevant to children, subject to applicable rules/exemptions |

**Research gap** (thesis §7, drafted): Most accessible studies either (a) report impressive accuracy by feeding final-adjacent marks (G2) into the model without framing it as a different prediction *time-point*, or (b) present risk labels as given without operational definitions or backtesting against real outcomes, or (c) stop at the prediction with no explanation, recommendation or intervention loop. EduMind AI's contribution is the **full, honest chain**: scenario-strict prediction → explained outputs → governed risk triage → human intervention → measured outcome — plus the engineering to run it in a real multi-tenant institution setting.

## 3. Datasets

### 3.1 DS-1 · UCI Student Performance (secondary-school benchmark)
- **Provenance:** Cortez & Silva (2008), UCI ML Repository, dataset id 320 (https://archive.ics.uci.edu/dataset/320/student+performance). Two files: Mathematics (n=395), Portuguese (n=649), 33 attributes; grades G1, G2, G3 (0–20).
- **Licence/terms:** academic use with citation (per repository page). Stored verbatim under `data/raw/uci_student_performance/` with checksums; never modified in place.
- **Available columns (33):** `school`, `sex`, `age`, `address`, `famsize`, `Pstatus`, `Medu`, `Fedu`, `Mjob`, `Fjob`, `reason`, `guardian`, `traveltime`, `studytime`, `failures`, `schoolsup`, `famsup`, `paid`, `activities`, `nursery`, `higher`, `internet`, `romantic`, `famrel`, `freetime`, `goout`, `Dalc`, `Walc`, `health`, `absences`, `G1`, `G2`, `G3`. `G1`, `G2`, `G3` are period grades; `G3` is the final-grade outcome. These are UCI's secondary-school survey and grade fields, not Indian university records.
- **Use:** primary scenario benchmark for Tasks A/B and a separately defined supervised outcome-band Task C. `G1/G2` are historical period grades used as scenario-specific evidence below. `absences` has no sufficiently precise within-year time boundary in the dataset description, so it is excluded from the primary S1/S2/S3 comparison. The remaining UCI columns are baseline survey/context fields only where allowed by dataset documentation and the research protocol.
- **Known characteristics we must respect (documented, not discovered later):** small n → wide confidence intervals (bootstrap CIs mandatory); class imbalance in pass/fail at typical thresholds; correlated family/behavioural features.

### 3.2 DS-2 · OULAD (secondary)
- **Provenance:** Kuzilek et al. (2017), Scientific Data 4:170171; CC BY 4.0. 32,593 students, 22 module presentations, assessment results, demographic info, 10.6M VLE clickstream rows; final outcome ∈ {withdrawn, fail, pass, distinction}.
- **Use:** scale validation of Tasks B/C; temporal forecasting experiments with genuine weekly engagement data; fairness audit at larger n. We analyze 2–3 module presentations first (storage/effort control), then extend if needed.

### 3.3 DS-3 · Synthetic Indian-context generator (application demo)
- **Purpose:** exercise the *application* end-to-end (multi-institution, semesters, attendance, interventions) without personal data. **It must never be used to claim real-world model effectiveness** (master brief principle 18).
- **Design:** seeded (numpy default_rng(42)) generative model with documented assumptions: 6-semester MCA course, CIE 30/SEE 70, 40% pass mark, 75% attendance norm; latent student "ability" + behaviour factors drive attendance/internals/SEE with realistic noise; 2 pilot institutions, ~600 students, 4 departments. Generator code lives in `scripts/generate_synthetic_data.py` with an assumptions docstring; every table seeded from it carries `source_type='synthetic'`.
- **Documentation:** a dataset card (generator version, seed, assumptions, known deviations from reality) ships in `docs/DATASET_CARDS.md` (Phase 3).

### 3.4 Dataset governance
Raw data immutable (SHA-256 manifest); every derived dataset version records its transformation config; a `DATASET_CARDS.md` entry per dataset/version: provenance, licence, demographics present?, intended use, prohibited use and (for real data) the institution-approved privacy review outcome. A consent or other processing basis is determined for the specific purpose and applicable date; a database flag alone is not evidence of a valid basis.

### 3.5 Dataset boundary: benchmark vs application data

UCI has school-level survey/context fields, period grades G1/G2, final grade G3 and absences. It does **not** contain Indian university semester IDs, CIE/SEE components, institutional attendance-session logs, assignment records, subject enrollments, or intervention records. Those belong to the application's separately governed Indian university data model. No UCI column is silently renamed into an application field that it does not measure. Synthetic Indian-context records exercise application flows only and do not bridge this domain gap.

## 4. Data preprocessing methodology (research view)

1. **Audit before change:** type coercion errors, missing-value table (counts + % per column + missingness pattern), duplicates (exact rows, duplicate student-semester records), outliers flagged by IQR rule (reported, not auto-deleted).
2. **Missing values:** tree models handle NaN (XGBoost native); linear models/KNN/K-means require imputation — median for numeric (skewed), mode for categorical, with an explicit `was_imputed` boolean column retained so imputation influence can be audited.
3. **Encoding:** one-hot for nominal (school, address), ordinal mapping where domain meaning exists (parent education), binary passthrough. Encodings fit on train folds only (sklearn Pipeline).
4. **Scaling:** StandardScaler for linear/KNN/K-means; none for trees.
5. **Feature availability tagging:** every derived feature gets metadata `(scenario ∈ {S1,S2,S3}, availability_offset_days)`; the leakage validator (§6.2) enforces scenario rules mechanically.
6. **Reproducibility:** preprocessing config serialized (JSON) + code commit hash + random seed stored with every derived version; unit test re-runs the config against the same input hash and asserts identical output.

## 5. Experimental protocol

### 5.1 Scenarios and exact prediction cut-offs

Scenarios are fixed by observable events, not vague labels such as “early” or “interim.” For the application, the cut-off is the instant immediately after all listed source data is entered/released and before the next listed assessment begins. Where an institution's event order differs, that scenario is unavailable until its feature map is reviewed and versioned.

| Scenario | Application cut-off event | Available current-term data | Excluded current-term data | Future target |
|---|---|---|---|---|
| **S1** | Close of teaching week 4, before the first graded assignment or internal assessment is conducted | Attendance sessions recorded through the end of week 4; prior completed-term history; pre-term/context fields and current-term study-habit report collected by cut-off | Any assignment, internal, midterm, or SEE score | Current-term SEE/overall final result |
| **S2** | Immediately after results for the first scheduled graded assignment and first internal assessment are released, and before the second internal/midterm assessment begins | S1 + those released assignment/internal results through this event | Later assignments/internals, midterm, SEE | Current-term SEE/overall final result |
| **S3** | Immediately after all CIE and midterm results are released, before the first SEE paper begins | S2 + all released CIE/midterm results | SEE marks/results and any later outcome | Current-term SEE/overall final result |

For UCI, the dataset has no term dates, so the comparable cut-offs are grade events: **UCI-S1** uses the non-grade survey/context fields and predicts G3 before G1; **UCI-S2** adds G1 and predicts G3 after period 1; **UCI-S3** adds G1 and G2 and predicts G3 after period 2. G1 is not mapped to an Indian internal mark, nor G2 to SEE. UCI `absences` is excluded from these primary scenarios because its observation window is not defined precisely enough for the stated cut-offs. UCI experiments are a benchmark domain; app feature mappings and evaluations are separate.

### 5.2 Splitting and resampling
- For the UCI benchmark, reserve one stratified 20% test set before model selection, locked until final reporting. Use a single stratified 5-fold CV on the remaining 80% for tuning/selection; do not repeat folds and then treat the resulting scores as independent observations.
- For multi-row student records, split by student. For a question about generalization to unseen module presentations, split by presentation instead and state that estimand. No student or group may cross train/test boundaries for the same experiment.
- Fixed seeds (42) for splits and model initialization; record the exact split membership/procedure per experiment.
- Bootstrap 95% CIs (1,000 resamples) for headline test metrics and paired model differences, resampling independent student IDs (not rows/folds). With small n, report wide intervals and treat them as conditional on the observed sample and chosen test split.
- Class imbalance: `class_weight='balanced'` / `scale_pos_weight` as primary; SMOTE only as an *ablation*, fit inside each training fold only, with an honest note about synthetic-sample risks (L5 bias concerns).

### 5.3 Task C separates two targets

Task C has two linked but distinct tracks; metrics and database labels must identify which track produced a result.

1. **C1 policy-based risk classification (no supervised classifier):** an institution-configurable rule maps current observable indicators to Low/Medium/High advisory triage. Initial candidate rule, subject to guide/institution approval: High if calibrated predicted pass probability <0.50 OR attendance <60% OR at least two prior failures; otherwise Medium if pass probability <0.75 OR attendance <75% OR one prior failure; otherwise Low. If pass probability is unavailable, the rule uses only the remaining configured signals and records that fact. This is a policy output, not a ground-truth label and not a psychometric class. Evaluate policy coverage and association with later actual outcomes as described in §6.4; do not call agreement with the rule “classifier accuracy.”
2. **C2 supervised future-outcome prediction:** target labels are derived directly from the eventual outcome, never from C1 predictions. For Indian application data, use institution-approved final-result bands: High outcome risk = final result below the configured pass threshold; Medium outcome risk = pass result within the next 10 percentage points above that threshold; Low outcome risk = pass result more than 10 points above it. For UCI, use G3: High outcome risk = G3 below the documented pass threshold of 10/20; Medium = G3 from 10 through <12; Low = G3 ≥12. Threshold choice is an operational research target and must be sensitivity-tested; it is not an inferred natural taxonomy. Predict these eventual bands from features available at each scenario cut-off. Report the actual target definition and dataset alongside every score.

**Predicted-label training limitation:** generating training targets by applying C1 to another model's predictions teaches a classifier to imitate that model and its errors, calibration, feature access, and policy assumptions. It does not create independent outcome evidence, cannot establish that risk bands correspond to future failure, and can inflate apparent agreement if evaluation also uses those pseudo-labels. Therefore C2 training labels come only from recorded outcomes. Any later rule-imitation experiment must be explicitly exploratory, called policy-distillation, evaluated against the frozen policy output (not actual outcome), and excluded from claims about outcome prediction.

### 5.4 Task D labelling discipline
Cluster profiles are inspected *after* fitting; segment names (High Performing, Consistent, Average, Improving, At-Risk) are assigned by reading centroid values on interpretable dimensions (attendance, internal avg, trend slope, failures). If a cluster has no clear human-readable identity, it is reported as "Cluster k" with its profile — never force-named. Stability: silhouette/Davies-Bouldin/inertia for k ∈ [2..8] + Adjusted Rand Index across bootstrap subsamples.

## 6. Evaluation methodology

### 6.1 Metrics
- **Task A:** MAE, RMSE, R² (grade points / percentage points as units — always stated).
- **Task B:** Accuracy, Precision, Recall, F1, ROC-AUC, PR-AUC, confusion matrix, Brier score.
- **Task C2:** Macro-F1 (imbalance-robust), per-class precision/recall, confusion matrix, and calibration against actual held-out outcome bands. C1 is a policy rule and is assessed separately under §6.4, not by classifier accuracy.
- **Task D:** Silhouette, Davies-Bouldin, ARI stability.
- **Task E:** qualitative validation (profile overlap review) + retrieval sanity checks — no fake "accuracy" for an unsupervised lookup.

### 6.2 Leakage tests (automated, blocking)
1. Feature-scenario validator: training feature builder refuses any feature whose availability metadata exceeds the scenario cutoff.
2. Group-integrity test: assert no student appears in both train and test folds (grouped experiments).
3. Pipeline-fit test: preprocessors fitted inside CV loops only (assert scaler statistics differ across folds → proves fit-on-train-only).
4. Time-order test for forecasting experiments: train window strictly precedes test window.

### 6.3 Model comparison discipline

Baseline-first table (Linear/Ridge/Logistic) → interpretable models (Decision Tree) → ensembles (RF, XGBoost). All candidate models use the same locked test students and paired predictions. The primary comparison is the per-student difference in the preselected metric, with paired student-level bootstrap CI; fold-level CV results are for selection/stability and are shown descriptively. For multi-row application/OULAD data, split by student (or module presentation when the question is generalization to new presentations) and aggregate each held-out student's prediction once before computing differences. Hyperparameter selection and preprocessing stay inside training folds. The locked test set is used once only.

Do not run Wilcoxon signed-rank on CV fold scores as though folds were independent: training sets overlap, and only five folds provide too few independent units for a reliable significance test. Wilcoxon is not the primary inferential procedure. If a guide requests it, label it exploratory and document dependence. The paired bootstrap CI describes uncertainty conditional on observed test students and split protocol; it does not solve small-sample uncertainty, dataset shift, or the lack of independent institutions. Avoid unsupported significance claims. Report effect size, CI, all tested models, and split definitions.

### 6.4 Policy and outcome evaluation
For C1, report the share of students assigned each policy band and later outcome rates `P(fail | policy band)` with paired/student-level bootstrap CIs where sample size permits. This assesses the policy's association/triage yield, not causal impact or classifier accuracy. For C2, report macro-F1, per-class precision/recall, confusion matrix, calibration and outcome-band prevalence against actual held-out outcomes. Publish separate tables and state the target provenance. Do not compare C2 predictions to C1 policy labels as evidence of future-outcome performance.

## 7. Explainable AI methodology
- **Global:** mean |SHAP| feature importance per scenario + SHAP summary beeswarm (thesis figures) + dependence plots for top features.
- **Local:** per-prediction top-k signed contributions (base value → f(x)) rendered as the student explanation panel; stored as JSONB on the prediction row.
- **Cross-model consistency:** compare RF vs XGBoost top-10 rankings (RQ2 stability); disagreements reported, not hidden.
- **Honesty constraints (binding UI strings):** "Contributions show what the model relied on — an association in this dataset, not proof that changing the factor alone will change the outcome." Where a factor is plausibly causal, the thesis discusses evidence quality; the UI never claims causation.

## 8. Fairness & responsible-AI methodology
- **Audit attributes (DS-1/DS-2 only):** sex, age band, urban/rural, school/module. Production models exclude protected attributes; the audit trains a parallel configuration *with* them solely to measure disparity.
- **Metrics per subgroup:** MAE gap (regression), FPR/FNR and recall gap (classification), selection rates for risk labels; reported with CIs; flagged when beyond ±2× the metric's standard error across groups.
- **Governance:** the audit is an *analysis artifact* (report + thesis section), not a production filter; documented risk that removing demographic proxies (e.g., school support flags correlated with income) does not guarantee fairness (L5).
- **Prohibited uses (binding):** automated disciplinary/admission/expulsion decisions; punitive labelling without human review; use of protected attributes to advantage/disadvantage students.

## 9. Temporal forecasting methodology
Used only where genuine sequences exist (OULAD weekly engagement; our synthetic 6-semester histories; DS-1 has only 2-3 time points and is therefore *not* a forecasting dataset — this honesty rule prevents pseudo-time-series abuse):
- Baselines first: naive last-value, linear trend per student; success = beating naive on backtested MAPE/MAE with expanding-window splits.
- Only if baselines are beaten convincingly do we add a stronger model (e.g., gradient boosting on lagged features), framed as *feature-based forecasting*, not deep sequence modelling (data volume insufficient to justify LSTM; stated as a limitation).
- Weekly early-warning features from OULAD (engagement slope, days-since-last-activity) evaluated with strict time-windowing (L8 protocol).

## 10. Intervention outcome measurement (descriptive, not causal)
In-platform interventions are not randomized. Record baseline and follow-up measures at predeclared windows (e.g., attendance and internal scores in the 30 days before and after the recorded intervention dates), exposure, missingness, concurrent supports and cohort/calendar context. Report within-student changes and counts with uncertainty where useful. KNN may retrieve descriptive profile-neighbour examples for exploration, but similarity is not causal matching: it does not balance unobserved confounders, create exchangeability, or justify a treatment-effect estimate. Do not present nearest-neighbour comparisons as matched controls or as proof of effectiveness. Causal claims require a separately approved design and suitable data; otherwise wording is limited to observed change and its confounding limits.

## 11. Ethics & data protection checklist (applies to every phase)
1. DPDP Act 2023 and DPDP Rules 2025 have phased commencement; assess the provisions in force at the time of any real-data processing. As of 2026-11-28, Act sections 3–17 (including sections 9 and 17) are scheduled to commence on 2027-05-13; Rule 4 and Act section 6(9) commenced on 2026-11-13. Once section 9 is in force, section 9(1), as textually corrected by S.O. 5458(E), provides for verifiable parent consent before processing a child's personal data, subject to prescribed exemptions. Rule 12 and Fourth Schedule exemptions are also scheduled for 2027-05-13 and are limited to specified classes/purposes and conditions. One listed class is an educational institution, but only for processing restricted to tracking and behavioural monitoring for its educational activities or children's safety; this is not a general exemption for educational analytics or prediction, and the project must not assume it applies. Section 17(2)(b)'s research/statistics exemption is subject to standards; Rule 16 and its standards are scheduled for 2027-05-13. Do not assume this student risk/intervention product qualifies for a child or research exemption, or that the DPDP schedule resolves duties under any other applicable law. This is a privacy-by-design plan, not legal advice or a compliance certification; the institution must obtain qualified review before real personal data is used.
2. Public data: licence respected; re-identification risk assessed (UCI school/age aggregation considered before any public release of figures).
3. Synthetic labelling: every synthetic dataset/prediction/report carries SYNTHETIC markers.
4. Human-in-the-loop: risk alerts require acknowledgement; no automated adverse action.
5. Research integrity: no fabricated results; negative results reported; every claim traceable to an experiment id in MLflow.

### 11.1 Commencement record (checked 2026-11-28)

The Act's section 1(2) allows different provisions to commence on different dates. Government notification G.S.R. 843(E), dated 13 November 2025, commenced the provisions listed in its clause (a) on publication; clause (b) schedules section 6(9) and section 27(1)(d) one year later (13 November 2026); clause (c) schedules sections 3–5, most of section 6, sections 7–17 and the other listed provisions eighteen months later (13 May 2027). The Rules notification G.S.R. 846(E), dated 13 November 2025, brought Rules 1, 2 and 17–21 into force on publication, Rule 4 after one year (13 November 2026), and Rules 3, 5–16, 22 and 23 after eighteen months (13 May 2027). The Rules corrigendum G.S.R. 892(E), published 11 December 2025, corrects text including Rule 1's commencement wording; it does not change the stated intervals. Removal of Difficulties Order S.O. 5458(E), published 6 October 2026, corrects the wording in Act sections 9(1) and 10(2)(c)(ii); it does not change the commencement notification. These dates are recorded from the notifications and should be rechecked before processing real data; they do not by themselves decide the project's legal duties or any exemption.

Official primary sources: [DPDP Act commencement notification G.S.R. 843(E)](https://www.meity.gov.in/static/uploads/2025/11/c56ceae6c383460ca69577428d36828b.pdf), [DPDP Rules 2025 notification G.S.R. 846(E)](https://www.meity.gov.in/static/uploads/2025/11/53450e6e5dc0bfa85ebd78686cadad39.pdf), [DPDP Rules corrigendum G.S.R. 892(E)](https://www.meity.gov.in/static/uploads/2025/12/3c7ebbae0e5456f493f486e6845df86b.pdf), [DPDP Removal of Difficulties Order S.O. 5458(E), eGazette](https://egazette.gov.in/WriteReadData/2026/276885.pdf), [DPDP Act 2023 text](https://egazette.gov.in/WriteReadData/2023/248045.pdf).

## 12. Threats to validity (pre-declared)
- **Internal:** leakage (mitigated §6.2), small-n variance (CIs), label noise in manual marks (validation pipeline), confounded intervention effects (§10 wording).
- **External:** secondary-school UCI and UK distance-learning OULAD are not Indian university academic data; generalization is unproven. Synthetic demo explicitly does not fix this; stated as the key limitation and as motivation for authorized real-data phase (D1).
- **Construct:** "risk" as policy-defined triage; attendance/study-hours as self-reported/observed proxies.
- **Statistical:** multiple comparisons across many models/scenarios — we report all tested configurations, not only winners.
