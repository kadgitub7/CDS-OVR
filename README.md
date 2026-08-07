# CDS-OVR: Cognitive Dynamic System with One-vs-Rest Decomposition

Brain-inspired arrhythmia classifier using Haykin's Perception-Action Cycle architecture, evaluated on the UCI Arrhythmia dataset (452 patients, 279 features, 8 classes).

## Repository Structure

```
.
├── cds_ovr.py                # main algorithm
├── reproduce_results.ipynb   # jupyter notebook reproducing all paper results
└── data/
    └── arrhythmia.data       # UCI Arrhythmia dataset
```

## Requirements

Python 3.9+ with the following packages:

```bash
pip install numpy matplotlib scipy
```

## Usage

### Quick test from the command line

```bash
python cds_ovr.py          # runs 10-fold CV with seed 13
python cds_ovr.py 76       # runs 10-fold CV with seed 76
```

### Reproducing all paper results

Open `reproduce_results.ipynb` in Jupyter and run the cells. The notebook is split into 10 sections:

| Section | Output | Est. Time |
|---------|--------|-----------|
| 1 | Data overview and class distribution | instant |
| 2 | Table 3 - 10-fold CV per seed | ~45 min |
| 3 | Table 4 - AUC-ROC analysis | ~10 min |
| 4 | Table 5 - per-class precision/recall/F1 | instant |
| 5 | Table 6 - all 8 protocols (binary + multiclass) | ~90 min |
| 6 | Figures - confusion matrix, per-class AUC, accuracy trace | instant |
| 7 | Tables 7-8 - stratified evaluation + significance testing | ~60 min |
| 8 | Table 9 - component ablation study (11 tests) | ~8 hrs |
| 9 | Table 10 - computational cost and memory | ~5 min |
| 10 | Figure - PAC trajectory example | ~5 min |

Total runtime for all sections is roughly 11 hours on a modern laptop. Sections can be run independently, except sections 4 and 6 which depend on earlier results being in memory.

## Algorithm Overview

The classifier uses a three-component architecture:

- **Perceptor** - evaluates features sequentially via bin lookup and posterior computation
- **Executive** - selects feature evaluation order by Fisher discriminant ranking
- **PAC** - sequential perception-action cycle with early stopping when evidence exceeds a threshold

Key design choices:
- Supervised chi-squared binning (not equal-width)
- Fisher discriminant weighting for feature importance
- Correlation-based feature filtering (threshold 0.8)
- Sex-based tree branching for population stratification
- Per-class decision thresholds tuned to class difficulty
- Laplace smoothing on bin posteriors
- Separate against-scale parameters for rare vs common classes

## Dataset

The UCI Arrhythmia dataset is included in `data/arrhythmia.data`. After filtering patients with missing class labels, 416 patients remain across 8 classes:

| Class | Description | Count |
|-------|-------------|-------|
| 1 | Normal | 245 |
| 2 | Ischemic | 44 |
| 3 | Old Anterior MI | 15 |
| 4 | Old Inferior MI | 15 |
| 5 | Sinus Tachycardia | 13 |
| 6 | Sinus Bradycardia | 25 |
| 9 | Left Bundle Branch Block | 9 |
| 10 | Right Bundle Branch Block | 50 |

## Evaluation

10 random seeds are used throughout: `[13, 20, 27, 34, 41, 48, 55, 62, 69, 76]`

8 evaluation protocols: 50/50, 60/40, 70/30, 75/25, 80/20, 85/15, 90/10 train/test splits and 10-fold cross-validation.
