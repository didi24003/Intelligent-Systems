# Intelligent Systems

This repository contains practical laboratory sessions and additional exercises for the **Intelligent Systems** course, focusing on foundational machine learning techniques, linear classification models, and hyperparameter optimization using Python and `scikit-learn`.

## Recommended Reading Order

To follow the coursework progressively, explore the notebooks in the following order:

1. **Practice 1, Session 1: Data and PCA** — Data handling and dimensionality reduction using Principal Component Analysis.
2. **Practice 1, Session 2: Derivatives and Gradient Descent** — Mathematical foundations of optimization and gradient descent.
3. **Practice 1, Session 3: Generative Linear Models** — Implementation and analysis of Gaussian Naive Bayes (GNB), Linear Discriminant Analysis (LDA), and Quadratic Discriminant Analysis (QDA) across the `iris`, `digits`, and `olivetti_faces` datasets. Includes hyperparameter tuning (`var_smoothing`, `tol`, `reg_param`) and synthetic data generation[cite: 37].
4. **Practice 1, Session 4: Discriminative Linear Models** — Theory and practice on discriminative linear classification models.

## Additional Exercises

* **Logistic Regression on OpenML** — An extra Google Colab notebook applying Logistic Regression to OpenML dataset `1480` (suite `99`, 583 samples, binary classification of liver disease). Includes a grid search over `solver`, `max_iter`, `C`, and `tol`, reducing test error from 29.9% to 26.5% (using `max_iter=20`, `solver='lbfgs'`, `C=0.1`, `tol=0.001`).

## Requirements

* Python 3.x
* Jupyter Notebook / Google Colab
* `numpy`, `scipy`, `matplotlib`, `scikit-learn`, `openml`[cite: 36, 37, 41]
