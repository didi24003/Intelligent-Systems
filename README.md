# Intelligent-Systems- (SIN)

Intelligent Systems lab assignment featuring **Logistic Regression** experiments applied to OpenML using `scikit-learn`.

## Contents

- **`openml_RL_hepático.ipynb`** — Binary classification of liver patients (OpenML `data_id=1480`, suite `99`, 583 samples) and hyperparameter tuning (`solver`, `max_iter`, `C`, `tol`).
  - **Baseline model:** 29.9% test error (26.6% train).
  - **Best result:** ~26.5% test error with `max_iter=20`, `solver='lbfgs'`, `C=0.1`, and `tol=0.001`.

## Requirements

```bash
pip install openml scikit-learn numpy
