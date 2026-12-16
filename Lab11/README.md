# Lab 11 · Stochastic Optimization: Local vs Global, Random & Grid Search

Visualize rugged optimization surfaces, demonstrate premature convergence of gradient descent, compare random vs grid search under equal budgets, and study SGD noise floors vs decayed learning rates.

## Syllabus mapping

| Unit | Concepts from the syllabus |
| --- | --- |
| Unit 4 | Local vs global optimization; premature convergence; visualization for function optimization; stochastic optimization algorithms; random search and grid search; SGD introduction; convergence criteria and LR selection |

## Covers

- Rastrigin and Ackley contour maps with global minima marked
- Finite-difference gradient descent from 25 starts: endpoints map showing local-minimum trapping
- Random search vs grid search on Ackley with equal ~5000-evaluation budgets; best-so-far curves
- SGD on a quadratic bowl: constant vs decayed learning-rate loss curves (noise floor)

**Data:** Analytic test functions (Rastrigin, Ackley, quadratic bowl) evaluated in-notebook — the standard benchmarks for global optimization since no dataset is needed.

**Run:** `conda activate DVPD`, open `main.ipynb` (repo root or this folder), run all cells. Needs numpy, pandas, matplotlib, scipy, scikit-learn (as used).
