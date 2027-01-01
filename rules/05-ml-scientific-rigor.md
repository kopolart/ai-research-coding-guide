# Rule 05 — ML & Scientific Research Rigor (دقت علمی در یادگیری ماشین)

## Core Rules
1. **Audit data before modeling:** Check exact dimensions, schema, class balance, missing values, **duplicate rows**, and **domain-impossible values** (e.g., `cholesterol == 0`, `resting_bp_s == 0`).
2. **Deduplicate before splitting:** Always remove duplicate rows *before* `train_test_split` or cross-validation to prevent exact-sample leakage between training and validation/test folds.
3. **Lock the final Test set:** Hold out the test split once, record its cryptographic fingerprint (`SHA-256`), and keep it untouched during EDA, cleaning comparisons, feature engineering, and hyperparameter tuning. Use CV on `Train` only for comparisons.
4. **Zero preprocessing leakage:** Wrap imputers, scalers, encoders, feature selectors, and samplers inside `sklearn.pipeline.Pipeline` (or `imblearn.pipeline.Pipeline`) so parameters fit strictly on each training fold.
5. **Verify positive class polarity:** Explicitly check target encoding (`target_names`). For example, in `sklearn.datasets.load_breast_cancer`, `0 = malignant` and `1 = benign`, so medical `Recall`/`F1`/`ROC-AUC` must evaluate class `0` (`pos_label=0`).
6. **Full reproducibility:** Pin `random_state`, externalize hyperparameters in `config.yaml`, record library versions, and detect/log local hardware (`OS`, `CPU`, `RAM`, `GPU`).
7. **Report full distributions, not single lucky runs:** Use `StratifiedKFold` CV (`mean ± std`) alongside single final test evaluation and confusion matrix error analysis (especially `False Negatives` in medical/safety tasks).
