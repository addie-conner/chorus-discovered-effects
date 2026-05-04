# Chorus Discovered-Effects Ledger

Feature combinations that survived the Chorus 8-gate validation harness with measured causal lift — plus the kill log of combinations that died at each gate.

**Live ledger:** [index.html](index.html) · **Audit detail:** [audit.html](audit.html) · **Methodology:** [methodology.md](methodology.md)

---

## What this is

A companion to the [Chorus public Brier ledger](https://github.com/addie-conner/chorus-public-ledger).

| | Brier Ledger | This Ledger |
|--|--|--|
| What it publishes | Resolved probability predictions | Feature combinations with measured lift |
| Key metric | Brier score (calibration) | Lift estimate + CI (effect size) |
| Kill log | Audit flags | Gate-level failure log with kill reason |

The Brier ledger answers: "did we call events correctly?"
This ledger answers: "which input signals reliably move outcomes, and which ones died on contact with the harness?"

---

## The 8 gates

Every combination must survive all 8 gates sequentially:

1. **Significance** — p-value below threshold
2. **Stationarity** — effect doesn't reverse over sub-periods
3. **Residualization** — lift survives partialling out confounders
4. **Walk-forward** — lift replicates on held-out windows
5. **Champion-challenger** — combination beats the current champion
6. **T-test** — confidence interval excludes zero
7. **No-slice-regression** — no single sub-sample drives the full result
8. **SHA-commit** — hashed and committed before production use

The kill log (in audit.html and ledger_canonical.json) shows exactly which gate each combination died at and why. Publishing the kills is the credibility move.

---

## Files

| File | Description |
|------|-------------|
| `index.html` | Headline view: top 10 survivors ranked by lift × (1 − p-value) |
| `audit.html` | Full breakdown: all combinations including kills, sorted by gate |
| `ledger_canonical.json` | Full data, one entry per feature combination |
| `ledger_summary.json` | Aggregate stats, gate funnel, top-10 ranked list |
| `ledger_canonical.json.ots` | OpenTimestamps anchor (placeholder — populated on first daemon run) |
| `methodology.md` | Full methodology: 8 gates, lift methods, seeded vs daemon entries |

---

## Current state (seeded ledger)

All 14 current entries were derived from the **Colorado phone-free campaign** 8-gate harness (April 2026, n=13,500 observations). They carry `warnings: ["seeded_from_aggregate_analysis"]` — real measurements, not individual treatment-effect estimates.

The discovery daemon has not yet run. When it does, entries will be upgraded with proper PSM/DoubleML lift estimates, and new candidate combinations will be tested across additional verticals.

**Headline numbers:**
- 10 combinations survived all 8 gates (CI excludes zero)
- 4 killed by gate failures (gates 1–6 funnel)
- Top survivor: Rule-2 × Rule-3 × Rule-5 hook construction → 58% relative lift on MS-06 conservative-parent segment

---

## Regenerate

```bash
# Consolidate discovered_effects.jsonl + seed → ledger_canonical.json + ledger_summary.json
python3 ~/chorus/scripts/discovered_effects_consolidate.py --write

# Render HTML
python3 ~/chorus/scripts/discovered_effects_render_html.py
```

---

## Related

- [chorus-public-ledger](https://github.com/addie-conner/chorus-public-ledger) — Brier prediction ledger
- `~/chorus/data/discovered_effects.jsonl` — daemon output (the input to the consolidator)
- `~/chorus/data/discovered_effects_seed.json` — curated initial seeds
