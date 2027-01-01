---
name: dataset-quality-audit
description: Perform a systematic scientific data quality audit (EDA) covering schema, duplicates, impossible clinical values, missingness, and class balance.
---

# Skill: Dataset Quality Audit (`dataset-quality-audit`)

Use this skill at the start of every tabular or scientific ML project before modeling:

1. **Schema & Shape Summary:** Record row count, feature count, numeric vs. categorical columns, data source/version/ID, and save to `results/data_audit.json`.
2. **Exact & Near-Duplicate Inspection:** Count exact duplicate rows across all columns and across feature-only columns (detect conflicting labels on identical features!).
3. **Domain-Impossible Values:** Inspect summary statistics (`min`, `max`, quantiles) for impossible entries such as:
   - `cholesterol == 0` or `resting_bp_s == 0` in medical datasets
   - Negative ages, prices, durations, or counts
   - Placeholder sentinel values (`-1`, `999`, `"?"`, `"N/A"`)
   Convert confirmed invalid values to `NaN` so imputers handle them inside the CV `Pipeline`.
4. **Missingness & Class Balance:** Report missing count/percentage per column and exact target class counts/ratios. Flag imbalanced targets so appropriate metrics (`F1`, `PR-AUC`, `Recall`) and `stratify=y` are used.
5. **Visual Audit Figure:** Generate a compact multi-panel `eda_overview.png` (`300 DPI`) showing class balance, invalid zeros/missingness, and key suspicious distributions.
6. **Confirm Cleaning Strategy:** Present findings and ask the user to confirm drop vs. impute decisions before locking the dataset.
