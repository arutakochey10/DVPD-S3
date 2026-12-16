# Lab 6 · K-Means Clustering

Cluster without labels: implement Lloyd's algorithm from scratch, compare with scikit-learn, study initialization sensitivity, choose k via elbow/silhouette, and see why scaling decides the clusters.

## Syllabus mapping

| Unit | Concepts from the syllabus |
| --- | --- |
| Unit 1/4 (context) | Distance-based modelling; optimization of inertia |
| Lab list 9 | Clustering libraries and their stepwise use |

## Covers

- Synthetic three-blob data with known truth for scoring (ARI)
- Lloyd's algorithm from scratch: assign/update loop, inertia history
- scikit-learn KMeans comparison (ARI, inertia, centroid agreement)
- Random init vs k-means++ initialization across 10 seeds

**Data:** Seeded synthetic Gaussian blobs (240 points, 2 features, 3 true clusters) — ground truth is known so ARI can score every method.

**Run:** `conda activate DVPD`, open `main.ipynb` (repo root or this folder), run all cells. Needs numpy, pandas, matplotlib, scipy, scikit-learn (as used).
