---
name: scientific-code-review
description: Perform a minimal-diff scientific and engineering code review, fix root causes, measure the effect of each fix, and write an honest audit report.
---

# Skill: Scientific Code Review & Minimal-Diff Fix (`scientific-code-review`)

Use this skill when debugging or reviewing an existing research script without rewriting it unnecessarily:

1. **Baseline First (Preserve Original):** Keep the original script untouched (`buggy_ml.py` or a git commit) and run it multiple times to observe variance or failure modes.
2. **Systematic Issue Table:** Categorize every finding by severity (`Critical Scientific`, `Reproducibility`, `Evaluation`, `Engineering/Testing`), file/line, and *why* it invalidates conclusions.
3. **Minimal, Focused Fix:** Fix only the root causes in a clean copy or minimal diff. Do not silently change hyperparameters, datasets, or problem scope unless asked.
4. **Quantify the Effect of Each Fix:** Write a small comparison script measuring what changed (e.g., leakage inflation delta, `pos_label` Recall gap, run-to-run volatility range).
5. **Add Concise Verification Tests:** Cover every critical fix with fast automated tests (`unittest` or `pytest`). Watch tests catch subtle traps (such as inverted `ROC-AUC` on label `0`).
6. **Write an Honest Report:** Document real results, what improved reliability (even if the numeric score went *down*!), and remaining limitations (e.g., small sample size, untuned hyperparameters, unexecuted runs).
