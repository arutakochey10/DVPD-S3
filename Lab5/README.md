# Lab 5 · k-Nearest Neighbors

Predict a label (or a number) from the k most similar labeled observations: build KNN from scratch — distances, voting, weighting, regression — study what k and the metric do to the decision boundary, and choose them by cross-validation.

## Syllabus mapping

| Unit | Concepts from the syllabus |
| --- | --- |
| Unit 1 | Vectors, norms and distances (Lab 4 groundwork) |
| Lab list 9–10 | Classification libraries used stepwise; scaling before distance-based models |

## Covers

- Hand-worked k-DNN votes: uniform vs distance-weighted, tie handling
- Minkowski metrics (Manhattan/Euclidean), scaling effects on neighbours
- From-scratch `knn_classify` / `knn_regress` with NumPy
- Decision-boundary shape vs k (1, 9, 95) on interlocking classes

**Data:** Seeded synthetic two-class data (interlocking curves, 200 points, one feature on a 100× scale), plus a 5-point hand example.

**Run:** `conda activate DVPD`, open `main.ipynb` (repo root or this folder), run all cells. Needs numpy, pandas, matplotlib, scipy, scikit-learn (as used).
