# Lab 9 · Optimization Foundations, Least Squares & Gradient Descent

Frame modelling as loss minimisation: visualise the least-squares surface, solve it in closed form, then implement batch GD, SGD and mini-batch GD with a learning-rate sweep and convergence test, plus a linear program.

## Syllabus mapping

| Unit | Concepts from the syllabus |
| --- | --- |
| Unit 2 | Mathematical optimization; least squares & linear programming; optimization and ML; choosing an algorithm |
| Unit 4 | Gradients and their role; batch/stochastic/mini-batch descent; convergence criteria; learning-rate selection |

## Covers

- MSE loss surface contour for y = wx + b with true/start markers
- Closed-form least squares via normal equations/`lstsq`; analytic gradient vs finite differences
- Batch GD from scratch reaching the closed-form optimum
- SGD and mini-batch (32) from scratch; three-path contour comparison

**Data:** Seeded synthetic regression data (200 points, y = 3x + 7 + N(0, 1.5)) generated in-notebook; the LP is a two-variable profit maximisation.

**Run:** `conda activate DVPD`, open `main.ipynb` (repo root or this folder), run all cells. Needs numpy, pandas, matplotlib, scipy, scikit-learn (as used).
