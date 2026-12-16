# Lab 2 · Matrix Operations & Linear Algebra Foundations

Build fluency with vectors and matrices — addition, multiplication, transpose, inverse, norms — and see a dataset treated as a matrix, preparing for eigen-decomposition, SVD and PCA.

## Syllabus mapping

| Unit | Concepts from the syllabus |
| --- | --- |
| Unit 1 | Vectors and matrices; matrix operations: addition, subtraction, multiplication; linear transformations and subspaces (intro) |

## Covers

- Vector addition, scaling, dot product (from scratch and NumPy)
- Matrix multiplication: shape rules, triple-loop implementation, shape-mismatch errors
- Transpose, identity, inverse, determinant, solving Ax = b
- L1/L2/L∞ norms and cosine angle between vectors

**Data:** `student.csv` (in this folder): 1000 students with gender, demographics and math/reading/writing scores. The three score columns form the working matrix.

**Run:** `conda activate DVPD`, open `main.ipynb` (repo root or this folder), run all cells. Needs numpy, pandas, matplotlib, scipy, scikit-learn (as used).
