# Intelligent-Systems- (SIN)

Práctica de Sistemas Inteligentes con experimentos de **Regresión Logística** aplicados a OpenML usando `scikit-learn`.

## Contenido

* **`openml_RL_hepático.ipynb`** — Clasificación binaria de pacientes hepáticos (OpenML `data_id=1480`, suite `99`, 583 muestras) y búsqueda de hiperparámetros (`solver`, `max_iter`, `C`, `tol`).
  * **Modelo base:** 29.9% error de test (26.6% train).
  * **Mejor resultado:** ~26.5% error de test con `max_iter=20`, `solver='lbfgs'`, `C=0.1` y `tol=0.001`.

## Requisitos

```bash
pip install openml scikit-learn numpy
