---
name: paper-plot-style
description: Generate crisp, consistent 300-DPI PNG and PDF figures ready for academic papers and theses.
---

# Skill: Publication-Ready ML Figures (`paper-plot-style`)

Whenever generating charts, curves, confusion matrices, or comparison plots:

1. **Dual High-Resolution Export:** Save every figure at **`300 DPI`** in both `.png` and `.pdf` inside `results/figures/` with descriptive filenames (e.g., `k_vs_score.png`, `confusion_matrix_roc.png`, `dedup_impact.png`).
2. **Colorblind- & Print-Safe Palette:** Default to `#1B365D` (Navy), `#0D9488` (Teal), `#B45309` (Warm Amber), and neutral grays `#4B5563` / `#CBD5E1`. Distinguish series by line style/markers as well as color.
3. **Zero Overlap & Readable Typography:**
   - Explicit axis labels with units, clear title, clean legend positioned without covering data.
   - Place bar value annotations **above error bars**, never inside them.
   - Use subtle background gridlines (`alpha=0.25`) and remove unnecessary chartjunk.
4. **English Plot Labels (RTL Safety):** When embedding plots inside RTL Persian documents/slides, keep matplotlib axis/legend labels in English unless Persian reshaping (`arabic-reshaper` + `python-bidi`) is explicitly configured and visually verified.
5. **Visual Verification:** Inspect every generated PNG visually after saving to catch clipped axes, overlapping text, or cramped margins.
