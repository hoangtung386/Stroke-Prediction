# Related-Work Notes (from `references/*.pdf`)

Auto-drafted reading notes for the 7 papers in `references/`. Every quoted number is
transcribed from the PDF text itself (page-level extraction); **nothing here was
generated from memory**. These notes are *summaries of claims made by the authors*,
NOT verified benchmarks. Per `AGENTS.md`, human verification is still required before
any of these numbers enter `results/related_work_TEMPLATE.csv` or a manuscript table.

Provenance: extracted with `pypdf` from the files in `references/` on 2026-11-29.

---

## Summary table (as claimed by each paper)

| # | Paper (file) | Venue / Year | Dataset | Best model / method | Headline metric(s) as printed | Leakage/protocol notes |
|---|---|---|---|---|---|---|
| 1 | Alqahtani et al., *CVD Detection using Ensemble Learning* (`Cardiovascular_Disease_Detection.pdf`) | Hindawi Comput. Intell. Neurosci., 2022 | Kaggle sulianova cardio, ~70k | ML ensemble (majority voting) + DNN; stacked ML+DL classifier | Acc 88.70%, P/R/F1 ≈ 88.0%, "ROC-AUC 93" (Table 4); stacked classifier "ROC-ACU of 99" (implausible, see caveats) | Single train/test split reported; no calibration/UQ; preprocessing details thin |
| 2 | Sadr et al., *CVD diagnosis: holistic ML+DL* (`Cardiovascular_disease_diagnosis.pdf`) | Eur. J. Med. Res., 2024 (29:455) | Dataset I = sulianova 70k → 62,267 after dropping dupes+extreme outliers; Dataset II = mexwell 1190 → 918; Dataset III = local 600 → 577 | CNN+LSTM+KNN+XGB with weighted majority voting | Reported per-dataset ensembles beat components; oversampling applied inside CV folds only (their claim) | Explicitly discusses fold-safe oversampling — closest thing to leakage awareness in this set; BP converted to binary normal/abnormal |
| 3 | Das et al., *CVD prediction using variational recurrent autoencoders with uncertainty estimation* (`Cardiovascular_disease_prediction.pdf`) | Sci. Rep., 2026 (16:32980) | Heart Failure (918) + Cardiovascular Disease (70,000) | VRAE (GRU encoder + variational latent + MC dropout) on synthetic noise-augmented pseudo-sequences | Acc 96.1% / F1 96.0% on CVD dataset; Brier 0.059–0.061; ECE/MCE/calibration slope reported; SHAP case analysis | Only paper in the folder that reports calibration diagnostics & selective prediction; still no conformal prediction sets; pseudo-sequence trick on static tabular data is questionable |
| 4 | Bhatt et al., *Effective Heart Disease Prediction Using ML Techniques* (`Effective_Heart_Disease_Prediction.pdf`) | Algorithms (MDPI), 2023 (16, 88) | Multiple heart datasets incl. Kaggle 70k | Ensemble/voting comparisons across LR, RF, DT, NB, KNN, SVM, MLP | Baseline cited inside: MLP 87.23%; GA-ANN 73.43% (Arroyo & Delima) | Accuracy-only reporting; classic overfitting-prone protocol |
| 5 | Gupta et al., *HyCARD-Net* (`HyCARD-Net.pdf`) | Conf./preprint-style, ~2024–25 | Two public Kaggle datasets | CNN+LSTM+KNN+XGB voting ensemble | Acc 82.30% on Dataset I, 97.10% on Dataset II | Large cross-dataset spread suggests different difficulty; no UQ |
| 6 | Gupta et al., *Hybrid quantum–classical ensemble* (`Hybrid_quantum.pdf`) | Discover Computing, 2026 (29:236) | sulianova Kaggle CVD (~70k records) | Classical ensemble + quantum SVR | Balanced acc 0.7376, F1 0.7221, ROC-AUC 0.8012; gains ≤ ~3.7pp AUC vs LR/SVM | The ONLY paper here whose headline AUC (~0.80) is consistent with a leakage-free ceiling estimate on this dataset |
| 7 | Yu et al., *Interpretable ML (FDDL)* (`Interpretable_machine_learning.pdf`) | BMC Public Health, 2025 (25:3639) | Kaggle CVD, 68,205 respondents | FDDL + SHAP | Acc 75.52%, precision 78.14%, recall 71.68%, F1 0.7522, AUC-ROC 0.7643 | Cleaned cohort (68,205 rows) and honest-looking AUC ≈ 0.76–0.80; age & BP identified as top SHAP features |

---

## Cross-paper synthesis

1. **Reported accuracy cluster:** 82–89% on the 70k Kaggle dataset when measured by
   accuracy (papers 1, 2, 4, 5). Papers 3's 96.1% is an outlier among the group.
2. **Reported AUC cluster splits in two:** inflated/near-perfect values (0.92–0.93,
   and the clearly corrupt "ROC-ACU 99%" in paper 1) vs. realistic values around
   **0.76–0.80** (papers 6 and 7). This gap is exactly the phenomenon goal **C1**
   ("honest ceiling" + pitfall audit) is designed to explain: duplicate rows across
   train/test, splitting after preprocessing, SMOTE-before-split, and tuning on test.
3. **Uncertainty quantification is nearly absent.** Only paper 3 reports Brier/ECE/
   reliability/selective prediction; none report conformal prediction sets or
   Mondrian/group-conditional coverage. Goal **C2** therefore has clear novelty space.
4. **Explainability:** papers 3 and 7 use SHAP; both name **age** and **blood
   pressure** as dominant predictors — useful clinical sanity-check anchor for P7.
5. **Preprocessing heterogeneity:** row counts post-clean differ across papers
   (70,000 → 62,267 [2]; 68,205 [7]; unreported elsewhere), so cross-paper metric
   comparison is apples-to-oranges unless the variant convention (RAW/CLEAN) is
   pinned down — which this repo does via `configs/clean_thresholds.yaml`.

## Gaps our benchmark targets (the "new ideas" direction)

- No reference paper establishes a **leakage-free ceiling with confidence intervals**
  (repeated stratified CV × ≥5 seeds, paired significance tests) on this dataset.
- None provide **finite-sample coverage guarantees**: split/Mondrian conformal at
  90% target coverage with group-conditional coverage gap < 2pp is untouched.
- None quantify **metric inflation per pitfall** (split-after-preprocess, SMOTE
  before split, duplicate bleed-through) as an explicit table (P2).
- Candidate C3 novel ideas, ranked by expected payoff given the above:
  (a) **noise-aware conformal scores** — down-weight likely label-noise/duplicate
  points when forming nonconformity scores (directly exploits C1 findings);
  (b) **monotonic-constrained GBDT** with clinically-motivated features (BMI, MAP,
  pulse pressure, BP stage already in `src/features/engineering.py`).

## Caveats / TODO for human verification

- [ ] Verify paper 1's "ROC-AUC 99" claim against the published version of record —
      likely a typo (93?) or a leaky evaluation; do not cite until resolved.
- [ ] Confirm exact preprocessing/split protocol of papers 6 & 7 (they bracket the
      plausible honest ceiling at AUC ≈ 0.76–0.80).
- [ ] Fill `results/related_work_TEMPLATE.csv` rows only after the above checks
      (integrity rule: template stays TODO until human-verified).
