# Lab 10 · Convex Sets, Convex Functions & Convex Optimization

Define convexity for sets and functions, test it numerically, verify Lab 9's MSE bowl via Hessian eigenvalues, and solve ridge/LP/geometric programs that enjoy the global-optimum guarantee.

## Syllabus mapping

| Unit | Concepts from the syllabus |
| --- | --- |
| Unit 3 | Affine and convex sets; operations preserving convexity; convex functions and basic properties; convex optimization; linear optimization; geometric programming; convex vs non-convex ML problems |

## Covers

- Segment test for convex (disk) vs non-convex (annulus) sets; affine line Ax=b convex
- Preservation demos: intersection of disks, affine image of a disk
- Function convexity via second derivative: x², |x|, exp vs sin, x⁴−3x² plots
- MSE Hessian eigenvalues > 0 (strict convexity); ridge shifts spectrum by λ

**Data:** Seeded synthetic regression data (same generator as Lab 9); analytic sets/functions for the convexity tests.

**Run:** `conda activate DVPD`, open `main.ipynb` (repo root or this folder), run all cells. Needs numpy, pandas, matplotlib, scipy, scikit-learn (as used).
