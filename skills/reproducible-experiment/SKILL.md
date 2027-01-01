---
name: reproducible-experiment
description: Structure an ML or simulation experiment for full reproducibility with hardware logging, config.yaml, fixed seeds, wall-clock timing, and SHA-256 test fingerprints.
---

# Skill: Reproducible Experiment Setup (`reproducible-experiment`)

Apply this skill when scaffolding a new research codebase or preparing code for GitHub publication:

1. **Auto-Detect Local Hardware:** Detect `OS`, `CPU model`, logical cores, `RAM (GB)`, `GPU` (via `nvidia-smi` / PyTorch if present, gracefully recording `"not detected"`), and `Python` version → save to `results/hardware_info.json`.
2. **Externalize Configuration:** Move all seeds (`random_state: 42`), split ratios, CV folds, hyperparameter grids, and paths into `config.yaml` (with a lightweight stdlib fallback parser if `PyYAML` is unavailable offline).
3. **Phase Timing Instrumentation:** Wrap each logical phase with `time.perf_counter()` and write per-phase + total wall-clock seconds (plus UTC timestamp) to `results/execution_time.json`.
4. **Test-Set Integrity Fingerprint:** Compute and save the `SHA-256` hash of the locked test indices/rows (`test_fingerprint_sha256`) during splitting and assert it matches at final evaluation.
5. **Deterministic Re-Run Check:** Include a unit test confirming identical outputs across repeated runs under the same config.
6. **Pin Dependencies:** Write `requirements.txt` listing core packages and observed versions.
