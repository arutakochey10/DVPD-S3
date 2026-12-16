# Lab 3 · Eigenvalues, SVD & PCA

Understand eigen-decomposition, build SVD and low-rank approximation by hand, expose kernel/range, and implement PCA from scratch verified against scikit-learn.

## Syllabus mapping

| Unit | Concepts from the syllabus |
| --- | --- |
| Unit 1 | Eigenvalues and eigenvectors; matrix factorizations; SVD; kernel and range; dimensionality reduction; eigenvectors/values in PCA; PCA in preprocessing |

## Covers

- Eigenvalues/eigenvectors: hand example, `np.linalg.eig`, trace/determinant identities
- Power iteration from scratch for the dominant eigenvector
- SVD reconstruction, singular values, rank reveal
- Low-rank approximation error vs rank (true rank-3 matrix + noise)

**Data:** scikit-learn's bundled Iris dataset (150 flowers, 4 features) for PCA; seeded synthetic matrices for SVD/low-rank/kernel demos; Lab 2's `student.csv` scores for the practice PCA.

**Run:** `conda activate DVPD`, open `main.ipynb` (repo root or this folder), run all cells. Needs numpy, pandas, matplotlib, scipy, scikit-learn (as used).
