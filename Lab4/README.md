# Lab 4 · Distance Measures, Scaling & Feature Engineering

Define nearest correctly: Minkowski/cosine/Mahalanobis distances from scratch, normalization and binning with histogram evidence, covariance/Pearson correlation, and a chi-squared independence test.

## Syllabus mapping

| Unit | Concepts from the syllabus |
| --- | --- |
| Unit 1 | Feature reduction context; covariance structure behind PCA |
| Lab list 5-7 | Box/histogram/heatmap/scatter plots; normalization & binning with inference; correlation (chi-square, Pearson) and covariance |

## Covers

- Minkowski L1/L2/L∞ and cosine distance from scratch, verified against SciPy
- Mahalanobis distance: covariance-aware, scale-invariant 
- Min-max vs z-score normalization on skewed income data, with histograms
- Equal-width vs quantile binning with count charts and group ranges

**Data:** `student.csv` (Lab 2 folder, reached via the repo root) for covariance/correlation/chi-square; seeded synthetic lognormal income and ages for scaling/binning demos.

**Run:** `conda activate DVPD`, open `main.ipynb` (repo root or this folder), run all cells. Needs numpy, pandas, matplotlib, scipy, scikit-learn (as used).
