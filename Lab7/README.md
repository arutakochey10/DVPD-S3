# Lab 7 · Decision Trees

Follow a tree by hand, measure node impurity (Gini/entropy), grow a CART-style classifier from scratch, then train, inspect, prune and evaluate scikit-learn classification and regression trees. (Moved here from the original Lab 5 notebook; content unchanged apart from numbering.)

## Syllabus mapping

| Unit | Concepts from the syllabus |
| --- | --- |
| Unit 2 (context) | Tree induction as greedy loss (impurity) minimization |
| Lab list 9–10 | Classification/regression libraries used stepwise; preprocessing pipelines |

## Covers

- Tracing a row through hand-drawn trees; deterministic tie-breaking
- Gini impurity, entropy, information gain — computed by hand and in code
- From-scratch recursive CART classifier (incl. the XOR limit of greedy splits)
- scikit-learn trees on Iris: `fit`/`predict`/`predict_proba`, text rules, decision paths, decision regions

**Data:** Built into the notebook: an 8-row hours/pass toy set, scikit-learn's Iris (petal features), a noisy sine regression, and a tiny mixed-type table for the preprocessing demo. No external files needed.

**Run:** `conda activate DVPD`, open `main.ipynb` (repo root or this folder), run all cells. Needs numpy, pandas, matplotlib, scipy, scikit-learn (as used).
