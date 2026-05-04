# Chorus Discovered-Effects Ledger — Methodology

## What this ledger is

The Brier ledger (github.com/addie-conner/chorus-public-ledger) publishes resolved probability
predictions — "we said 78%, it happened, Brier score is 0.048." The discovered-effects ledger
publishes a different artifact: **feature combinations that produced measured causal lift on a
target outcome**, after surviving a formal validation harness.

Think of Brier as: "did we call the event correctly?"
Think of this ledger as: "which input signals actually move outcomes, and which ones died on contact
with the validation harness?"

The kill log is not a failure disclosure. It is the credibility move. Any system that publishes only
survivors is cherry-picking. Publishing every combination that was tested, with the gate it died at
and the reason, is what makes the survivor set trustworthy.

---

## The 8-gate harness

Every feature combination must pass all 8 gates sequentially. A combination that dies at gate N
is published in the kill log with the gate label and kill reason. It does not get to try gate N+1.

### Gate 1 — Significance
The measured lift must be statistically distinguishable from zero at the preset threshold
(typically p < 0.05 for directional associations, p < 0.01 for combination claims).
Combinations with p ≥ threshold are killed here with `kill_reason: "gate1_significance"`.

### Gate 2 — Stationarity
The effect must not reverse over sub-periods. We split the observation window and test whether
the lift direction holds in all sub-periods. Structural breaks or period-specific artifacts kill
the combination here. The most common kill: an effect that holds in one segment but reverses in
another is a targeting rule, not a generalizable feature.

### Gate 3 — Residualization
The lift must survive partialling out confounders. For creative/advocacy contexts: segment lean,
pre-existing bias, demographic composition. For ad-creative contexts: spend level, prior campaign
exposure. An effect that disappears after residualization was attributable to the confounder, not
the feature combination. Killed with `kill_reason: "gate3_residualization_<explanation>"`.

### Gate 4 — Walk-forward
The lift must replicate on held-out time windows. We use a rolling window: train on T-k…T, test
on T+1…T+m, roll forward. In-sample lift that does not survive walk-forward is overfitting. This
gate is most likely to kill combinations with small n or high variance.

### Gate 5 — Champion-challenger
The combination must outperform the current champion model on the same outcome metric. If the
existing system already produces this lift via a different combination, the new candidate is
redundant (not harmful, but not a discovery). Only combinations that add incremental lift survive.

### Gate 6 — T-test
The confidence interval must exclude zero. This is a stricter version of Gate 1 applied to the
CI of the estimated lift, not just the point estimate. Combinations where the CI straddles zero
(lift plausible but uncertain) are killed here. These often represent real-but-weak effects that
do not meet the publication threshold.

### Gate 7 — No-slice-regression
No individual sub-sample should drive the full result. We test whether removing any single
segment, district, or time slice eliminates the measured lift. If one slice is doing all the work,
the finding is segment-specific, not generalizable. Killed with
`kill_reason: "gate7_no_slice_regression"`.

### Gate 8 — SHA-commit
The discovery is hashed and committed before any production use. The SHA-256 hash of the
immutable fields (vertical, feature_combination, outcome_metric, lift_estimate, n_observations)
is computed and written to the ledger. This prevents retroactive editing and creates a
publicly-verifiable timestamp for priority claims.

---

## Lift methods and their strength ordering

Not all lift estimates are equal. The `lift_method` field describes the estimator used:

| Method | Strength | Description |
|--------|----------|-------------|
| `DoubleML` | Strongest | Double/debiased ML; controls for high-dimensional confounders via cross-fitting |
| `PSM` | Strong | Propensity score matching; balances observables between treatment/control |
| `SyntheticControl` | Strong | Synthetic counterfactual; best for aggregate-level interventions |
| `correlation_only` | Weakest | Measured association without causal controls; directional only |

The ranking metric (lift × confidence) does not adjust for method strength — that would require
calibrating method discount factors that aren't yet empirically established. The `lift_method`
field is shown explicitly so readers can apply their own discount.

Seeded entries (from the initial Colorado harness) use `correlation_only` because they were
derived from Shapley attribution and combinatoric analysis, not individual treatment-effect
estimation. They are real measurements. They are not causal estimates.

---

## Seeded vs daemon-written entries

The ledger is initialized with **seeded entries** derived from the Colorado phone-free campaign
8-gate harness (April 2026). These carry `warnings: ["seeded_from_aggregate_analysis"]`.

Seeded entries:
- Are real measurements from a formal experiment (n=13,500 total observations)
- Survived the Colorado 8-gate harness as implemented for that vertical
- Are aggregate-derived (Shapley attribution, combinatoric analysis) not individual
  treatment-effect estimates
- Will be upgraded or overwritten when the discovery daemon runs PSM/DoubleML on the same data

Daemon-written entries:
- Are written by the parallel discovery agent to `chorus/data/discovered_effects.jsonl`
- Are ingested by `scripts/discovered_effects_consolidate.py` at render time
- Will use proper causal estimators (PSM first, then DoubleML for high-signal candidates)
- Will supersede seeded entries for the same (vertical, feature_combination, outcome_metric) key

---

## What unlocks when the daemon runs

The daemon's first pass will:

1. Run PSM on the 14 seeded combinations using the same Colorado data, producing individual
   treatment-effect estimates instead of aggregate Shapley values. Lift estimates will change;
   some seeded survivors may be killed, some killed seeds may be reinstated.

2. Test new candidate combinations — feature axes × outcome metrics × segments not yet in the
   ledger. The 8-gate harness will run automatically; only survivors get published.

3. Cross-vertical testing — apply the Colorado survivor combinations to adology_creative,
   organic_virality, and sports_demofit verticals. The Shapley-winning combinations from
   Colorado are hypotheses about other verticals, not established findings.

---

## Verification

1. Each entry has a `sha256` field hashing the immutable fields.
2. The ledger file will be anchored to the Bitcoin blockchain via OpenTimestamps once the daemon
   makes its first write. The `.ots` file is a placeholder until then.
3. Feature combinations can be independently verified against their source data:
   - Colorado entries: `chorus/colorado/data/` (brier_sensitivity_analysis.json,
     shapley_attribution_full.json, combinatoric_analysis_full.json,
     corpus_generated_hook_scores.json)
   - Daemon entries: `chorus/data/discovered_effects.jsonl` (raw daemon output)
4. Entries with `warnings: ["seeded_from_aggregate_analysis"]` should be weighted accordingly
   by any reader using this data for production decisions. They are real but not causal.

---

## Relationship to the Brier ledger

| | Brier Ledger | Discovered-Effects Ledger |
|--|--|--|
| What it publishes | Resolved probability predictions | Feature combinations with measured lift |
| Lock mechanism | SHA-locked before resolution event | SHA-committed at discovery time |
| Key metric | Brier score (calibration) | Lift estimate + CI (effect size) |
| Kill log | Audit flags (overdue, no-OTS, duplicate) | Gate-level failure log with kill reason |
| Temporal class | FWD / BWD / AGG | Not applicable |
| Seeding | No — every entry is a live forward prediction | Yes — initial Colorado seeds are aggregate |

The two ledgers together form the Chorus public accountability surface:
one for "did we call events correctly," one for "do we know what drives outcomes."
