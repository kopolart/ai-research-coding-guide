---
name: ml-anti-leakage-audit
description: Audit any machine learning codebase for data leakage, duplicate cross-fold overlap, label polarity bugs, and test-set contamination.
---

# Skill: ML Anti-Leakage Audit (`ml-anti-leakage-audit`)

Run this structured audit whenever reviewing, debugging, or finalizing an ML script or repository:

1. **Pre-Split Transformation Check:** Flag any `.fit()` / `.fit_transform()` of scalers, imputers, encoders, PCA, vectorizers, feature selectors, or SMOTE/resamplers executed **before** `train_test_split` or outside a CV `Pipeline`.
2. **Duplicate & Group Leakage Check:**
   - Count exact duplicate rows in the full dataset and overlapping feature vectors across `Train` / `Validation` / `Test` folds.
   - Check if repeated patient/user/device/time IDs require `GroupKFold` or `TimeSeriesSplit`.
3. **Target & Positive Label Polarity Check:**
   - Print `target_names` and class counts.
   - Explicitly verify `pos_label` passed to `precision_score`, `recall_score`, `f1_score`, and which probability column is passed to `roc_auc_score` *(e.g., in `load_breast_cancer`, `0 = malignant` so `y_true == 0` with `proba[:, 0]` is required!).*
4. **Locked Test-Set Hygiene:** Verify the final `Test` set is excluded from EDA decisions, cleaning comparisons, feature selection, and hyperparameter search. Recommend saving its `SHA-256` fingerprint.
5. **Minimal Automated Proof:** Add unit tests verifying (a) zero overlap between train and test feature vectors, (b) preprocessing lives inside `Pipeline`, and (c) `pos_label` produces exact expected values on a synthetic mini-fixture.
