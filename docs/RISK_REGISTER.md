# EduMind AI — Risk Register

**Version:** 1.1 · **Date:** 2026-11-28 · **Review cadence:** weekly team review + every milestone gate
Scoring: Probability (L/M/H) × Impact (L/M/H) → Priority. "Trigger" = early indicator that the risk is materializing; check triggers at every weekly review.

---

| ID | Risk | Category | P | I | Priority | Mitigation (built into plan) | Contingency if it happens | Owner | Trigger |
|---|---|---|---|---|---|---|---|---|---|
| R-01 | Small UCI sample (n=395/649) and dependent CV splits make estimates unstable | ML | H | H | **High** | Locked paired test students; paired student-level bootstrap CIs; small search; OULAD only as a separate domain check; no treating CV folds as independent | Report uncertainty and limits; prefer simpler models; do not make significance claims unsupported by independent samples | B | large split-to-split variation or wide paired CIs |
| R-02 | Ambiguous cut-offs or G1/G2 leakage inflate results | ML integrity | M | H | **High** | Event-based S1/S2/S3 contract, feature availability metadata, UCI `absences` exclusion, automated LeakageError tests, three-scenario reporting | Re-run affected experiments with corrected cut-offs; annotate prior result as invalid | B | feature lacks source timestamp/event or scenario tag |
| R-03 | Synthetic demo data mistaken for evidence of real-world effectiveness | Research integrity | M | H | **High** | SYNTHETIC watermark on data/UI/reports; fixed honesty clause in ML_STRATEGY §14; guide review of all claims | Retract/annotate the claim; re-run on authorized real data if D1 resolves | D | any synthetic metric quoted without the clause |
| R-04 | Team unfamiliar with FastAPI/React/Docker → integration stalls | People/process | H | M | **High** | Phase 2 training block; teach-back sessions; ADR-7 style documented patterns; pair A↔C on contract | Shift scope to simpler patterns (server-rendered admin pages temporarily) | A | Phase 7 tasks slipping > 1 week |
| R-05 | Scope creep (SaaS features, extra models, mobile UI) | Process | H | M | **High** | Charter §4.2 out-of-scope list; phase gates; de-scope ladder in roadmap §3 | Defer to `docs/BACKLOG.md`; requires guide approval to pull in | A | any new "should we also…" item in weekly review |
| R-06 | API/UI contract drift breaks integration | Integration | M | M | **Medium** | OpenAPI-first; frontend types generated from schema; typed client lint in CI | Freeze contract for the sprint; regenerate + fix consumer | C | hand-written fetches appearing in UI code |
| R-07 | Institution-isolation bug or cross-tenant foreign-key link leaks data | Security | M | H | **High** | Required query scope, composite tenant foreign keys, role/scope constraints, parametrized isolation and invalid-cross-tenant relationship tests; audit logs | Patch constraints and authorization; regression tests across all affected relationships/endpoints | A | any tenant reference without institution consistency constraint |
| R-08 | MLflow/infra overhead eats time | DevOps | L | L | **Low** | Local file backend only; no server UI dependency in v1 | Drop to JSON run manifests (registry table remains source of truth) | B | > 3 days spent on tracking tooling |
| R-09 | Policy thresholds or outcome bands are mistaken for natural/validated classes | Research | M | H | **High** | Keep C1 policy output separate from C2 actual-outcome target; document provisional thresholds and sensitivity analysis; guide approval; separate evaluation tables | Reframe claims, rerun target sensitivity analysis, or defer Task C publication | B | any metric compares the model only to C1 pseudo-labels |
| R-10 | Ethical misuse (risk labels treated as verdicts) | Ethics | M | H | **High** | Advisory-only workflow with acknowledgement; fixed disclaimers; no automated adverse decisions; ethics charter §11 binding | Disable prediction UI feature-flag; hold team session; guide review | D | any UI copy implying certainty/punishment |
| R-11 | Deployment target weak (college lab hardware) | DevOps | M | L | **Low** | Compose profile tuned to small resources; no GPU requirement (tree models only) | Demo from laptop; record video fallback | A | memory/cpu limits on demo machine |
| R-12 | Timeline slippage across phases | Process | H | M | **High** | Weekly TASKS.md review; 2 buffer weeks; de-scope ladder pre-agreed | Invoke ladder; notify guide with revised dates | A | milestone slip > 1 week at gate review |
| R-13 | Dependency/version conflicts (fast-moving stack) | Tooling | M | M | **Medium** | Lock files; pinned versions verified 2026-11-27; CI builds from lock | Upgrade only at phase boundaries; document ADR | A | CI failing on dependency resolution |
| R-14 | Security misconfiguration (CORS, secrets, headers) | Security | M | H | **High** | Phase 10 OWASP checklist; secrets via env only; security headers in nginx config; pip-audit/npm audit in CI | Fix + re-run checklist; post-mortem note in CHANGELOG | D | checklist item failing at W27 review |
| R-15 | Academic-integrity issue (uncited sources, templated text) | Research | M | H | **High** | Verified-citations-only policy (L1–L9 process); original writing; Zotero from Phase 1 | Rewrite offending section; re-verify references | D | any reference without a retrieved URL |
| R-16 | Manual marks/attendance entry errors corrupt training data | Data quality | H | M | **High** | Range validation, per-session duplicate constraints, audit trail, import quality reports, outlier flags before commit | Quarantine affected dataset version; re-import; document correction | A | outlier flags > 2% of rows in a batch |
| R-17 | SHAP outputs misread as causal proof | XAI integrity | M | M | **Medium** | Fixed disclaimer strings shipped with every explanation; XAI review item in acceptance criteria; thesis wording constraints | Correct copy; re-render surfaces | B | any explanation surface without disclaimer |
| R-18 | Supervised learner trained on another model's predictions is misreported as future-outcome prediction | Research integrity | M | H | **High** | C2 targets come only from recorded future outcomes; explicit policy-distillation naming for any later imitation study; provenance checks | Remove pseudo-label run from outcome evidence; rerun using observed outcomes if available | B | target lineage points to prediction output rather than observed result |
| R-19 | DPDP phased commencement, exemptions or institutional retention rules are misread as blanket consent/deletion conclusions | Privacy | M | H | **High** | Official notifications linked; privacy-by-design wording; qualified review and institution decision before real data; no fixed retention/anonymization claim | Pause real-data use; obtain review; revise collection/retention/deletion plan | D | real personal data proposed without dated privacy decision |
| R-20 | KNN similarity or pre/post intervention changes are presented as causal effectiveness evidence | Research integrity | M | M | **Medium** | Record descriptive baseline/follow-up windows and confounders; state KNN is retrieval only; no causal wording without approved design | Correct report/thesis claims; suppress unsupported comparison | B | any “matched control” or “effective” claim from nearest neighbours alone |

## Escalation process

1. A triggered risk gets an owner-note in TASKS.md the same week (what happened, immediate action).
2. High-priority risks active for 2+ consecutive reviews escalate to the faculty guide with a written mitigation plan.
3. Every gate review re-scores active risks; resolved risks move to a "closed" appendix with the evidence.

## Top 3 standing risks (watchlist order)

1. **R-01/R-02 pair** — small data + leakage is *the* classic way student ML projects collapse; both have automated defences.
2. **R-04** — learning-curve friction; mitigated by the earliest-possible training block.
3. **R-12** — the schedule; mitigated by the pre-agreed de-scope ladder rather than last-minute panic cuts.
