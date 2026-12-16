# Lab 8 · ML Pipeline Toolkit: EDA, Time Series, Models & Dashboard

Assemble the full workflow — import, clean, explore, split, pipeline, evaluate — compare classifiers and regressors, and present everything on a dashboard.

## Syllabus mapping

| Unit | Concepts from the syllabus |
| --- | --- |
| Unit 2 (context) | Optimization and machine learning: models as loss minimizers |
| Lab list 3,4,8,9,10,11 | Dataset import & cleaning procedure; EDA; time-series & treemap; clustering/classification libraries stepwise; dashboard |

## Covers

- Stepwise import/clean/EDA procedure on a frame with injected missing values
- Time series: trend + weekly seasonality, 7-day rolling mean, lag-1 autocorrelation
- Slice-and-dice treemap with matplotlib patches (area ∝ sales), interpreted
- Classification bake-off (dummy, logistic, kNN, tree, forest, SVM) with CV + held-out test via pipelines

**Data:** Seeded synthetic data throughout: a noisy-rule frame for cleaning, a 180-day sales series, a fixed sales catalogue for the treemap, `make_classification` (600×5) and a nonlinear synthetic regression.

**Run:** `conda activate DVPD`, open `main.ipynb` (repo root or this folder), run all cells. Needs numpy, pandas, matplotlib, scipy, scikit-learn (as used).
