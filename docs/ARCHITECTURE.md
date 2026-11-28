# ARCHITECTURE

> Gate 0 status: P0 complete (see `README.md` Phase Status). Reading of all seven
> papers in `references/` is done; distilled notes and the derived research plan
> live in [`RELATED_WORK_NOTES.md`](RELATED_WORK_NOTES.md). This file defines the
> system architecture for phases P1–P8 and the new ideas built on top of the
> related-work gap analysis.

## 1. Design principles (inherited from AGENTS.md)

1. **Leakage-first**: deduplicate → lock 85/15 holdout manifest → every transform
   inside a sklearn `Pipeline` fitted on training folds only. Enforced by unit tests.
2. **Provenance everywhere**: every artifact under `results/` carries seed + git hash
   (`src/utils/io.py`). No number enters a table without an executed run behind it.
3. **Two variants side by side**: RAW vs CLEAN (`src/data/variants.py`,
   `configs/clean_thresholds.yaml`) — reported together in every phase.
4. **Phase gates**: each phase ends with a report (what ran, key tables, anomalies,
   decision needed). STOP before proceeding.

## 2. Component architecture (target module map)

```
src/
├── data/            [P0 done] loader, RAW/CLEAN variants, grouped splitter,
│                    audit, Data Card
├── features/        [P0 done] stateless clinical features (BMI, MAP, pulse
│                    pressure, BP stage) + fold-safe Pipeline builders
├── models/          [P1] factory registry: LR, RF, ExtraTrees, XGB, LGBM,
│                    CatBoost, MLP (+ optional FT-Transformer/TabPFN if free-tier
│                    feasible); uniform Optuna budget on inner CV only
├── eval/            [P1] metrics: AUC, acc, F1, sens, spec, Brier, log-loss,
│                    adaptive-bin ECE, train/infer time; mean±std + 95% CI over
│                    stratified 5-fold CV × ≥5 seeds; Nadeau–Bengio corrected
│                    paired t-test / Wilcoxon comparisons
├── pitfalls/        [P2] deliberately leaky pipeline constructors + inflation
│                    table generator (pitfall → Δmetric vs clean protocol)
├── calibration/     [P3] Platt, isotonic, beta, temperature; reliability plots
│                    overall + per subgroup
├── conformal/       [P4] from-scratch split conformal (LAC, APS) + Mondrian by
│                    sex / age band / BP group; marginal+conditional coverage,
│                    set size, singleton rate; cross-checked against MAPIE
├── methods/         [P5] C3 candidates: noise-aware conformal scores (primary),
│                    monotonic-constrained GBDT (secondary); ablations +
│                    significance tests; negative results reported as-is
├── fairness/        [P6] equalized-odds gap, calibration-by-group,
│                    coverage-fairness vs set-size trade-off
├── explain/         [P7] SHAP global importance, stability across seeds,
│                    direction sanity-check vs clinical expectation
│                    (anchor: age & BP are top drivers in refs #3, #7)
├── reporting/       [P0 done] 300-dpi plotting; [P8] LaTeX table emitters
└── cli.py           one entrypoint per phase: `python -m src.cli p1 ... p8`;
                     `make all` reproduces everything end-to-end
```

Data flow: `loader → variants(RAW|CLEAN) → splitter(holdout manifest) →
features(Pipeline) → models → {eval | calibration → conformal} → reporting`,
with `pitfalls/` branching off at the splitter to build intentionally-leaky
control pipelines.

## 3. New ideas (grounded in the references gap analysis)

**Empirical anchor from `references/`:** reported performance on this dataset splits
into inflated values (acc ~88–96%, "AUC" up to 0.93–0.99) vs. honest-looking values
(AUC ≈ 0.76–0.80, balanced acc ≈ 0.74). No paper provides leakage-free ceiling CIs,
conformal coverage guarantees, or per-pitfall inflation quantification.

1. **C1 — Honest ceiling + pitfall inflation table (P1+P2).** The benchmark itself is
   the contribution: first study on sulianova cardio to pair locked-holdout repeated
   CV with an explicit "pitfall → metric inflation" table. Expected result: most
   published accuracies above ~85% are reproducible only via duplicate bleed-through
   or preprocess-before-split.
2. **C3a (primary) — Noise-aware conformal scores.** Weight nonconformity scores by
   per-instance label-noise/duplication risk estimated via confident- learning-style
   out-of-bag probabilities on the training folds. Hypothesis: at fixed 90% marginal
   coverage, reduces average set size (especially among likely-mislabeled points)
   without degrading Mondrian group coverage below the 2pp gap target. Directly
   extends the C1 noise findings — no reference paper attempts this.
3. **C3b (secondary) — Monotonic-constrained GBDT.** LightGBM/XGBoost with clinical
   monotone constraints (age↑→risk↑, BMI↑→risk↑, ap_hi↑→risk↑, active↓→risk↑) using
   the engineered features already in `src/features/engineering.py`. Hypothesis:
   negligible AUC cost, better calibration slope and more stable SHAP directions.
4. Ablation discipline: both ideas get honest ablations; if either yields no gain,
   it is reported as a negative result (AGENTS.md C3 rule).

## 4. Gates & artifacts per phase

| Gate | Produces (under `results/`) | Decision expected from human |
|---|---|---|
| G1 (P1) | baseline table RAW/CLEAN, CV×seeds CIs | accept ceiling estimate & model shortlist |
| G2 (P2) | pitfall-inflation CSV | which pitfalls to cite in paper |
| G3 (P3) | ECE before/after per calibrator | pick default calibrator |
| G4 (P4) | coverage/set-size tables, MAPIE cross-check | approve conformal variant for P5 |
| G5 (P5) | C3 ablation + significance tests | keep/drop each novel idea |
| G6–G8 | fairness, SHAP, paper assets | final claims list |

## 5. Integrity reminders (blocking rules)

- `results/related_work_TEMPLATE.csv` stays TODO until a human verifies each value
  against the version of record (see open caveats in RELATED_WORK_NOTES.md, e.g.
  ref #1's implausible "ROC-AUC 99").
- Final holdout touched once, at P8 evaluation only.
- Fixed seeds, type hints, logging, small commits throughout.

