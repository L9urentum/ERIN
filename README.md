# MACHINE-LEARNING

This repository now includes a reproducible training and evaluation workflow for the checked-in diabetes datasets.

## What is reproducible

- Training from `data_law/diabetes_preprocessed.csv`
- Training from `data_law/pima_preprocessed.csv`
- Training from `data_law/cdc_preprocessed.csv`
- Holdout and cross-validation metrics
- Packaged model artifacts with feature-schema validation

## Current limitation

The original raw source datasets referenced in the notebook are not present in this repository, so the packaged artifacts expect already-preprocessed numeric features. End-to-end raw-data preprocessing is not bundled yet.

## Commands

Train and evaluate all models:

```bash
python3 tools/train_models.py
```

Run a prediction against one packaged artifact:

```bash
python3 tools/predict_model.py trained_models/pima_full.joblib --json '{"Pregnancies":0.64,"Glucose":0.86,"BloodPressure":-0.03,"SkinThickness":0.67,"Insulin":-0.18,"BMI":0.17,"DiabetesPedigreeFunction":0.47,"Age":1.43}'
```

Reports are written to `reports/` and trained artifacts are written to `trained_models/`.
