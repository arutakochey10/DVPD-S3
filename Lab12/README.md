# Lab 12 · Metaheuristics Capstone — Genetic Algorithms & Simulated Annealing

Implement GA and SA from scratch, race them at equal evaluation budgets on a rugged surface across seeds, apply a binary GA to feature selection, and summarize on a dashboard. DE/PSO are named but, per scope, not implemented.

## Syllabus mapping

| Unit | Concepts from the syllabus |
| --- | --- |
| Unit 5 | Heuristic vs metaheuristic optimization; genetic algorithms; simulated annealing (DE & PSO named in syllabus, out of scope here) |
| Unit 4 (context) | Global optimization beyond gradient methods |
| Lab list 11 | Dashboard presentation of results |

## Covers

- Generic real-coded GA from scratch: tournament-style parent pool, blend crossover, decaying Gaussian mutation, elitism
- Problem A: GA fits y = wx + b by MSE (convergence curve + fitted line)
- Simulated annealing from scratch: geometric cooling, Metropolis acceptance, best-tracking
- Problem B: GA vs SA on Rastrigin at equal 20k-evaluation budgets × 3 seeds (medians printed)

**Data:** Seeded synthetic regression (Problem A, true w=3, b=7), the analytic Rastrigin function (Problem B), and a `make_classification` dataset (12 features, 4 informative) for feature selection.

**Run:** `conda activate DVPD`, open `main.ipynb` (repo root or this folder), run all cells. Needs numpy, pandas, matplotlib, scipy, scikit-learn (as used).
