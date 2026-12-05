# Breast Cancer Wisconsin (Diagnostic) — Data Analysis Project

## Selected source
Kaggle: [Breast Cancer Wisconsin (Diagnostic) Data Set](https://www.kaggle.com/datasets/uciml/breast-cancer-wisconsin-data), UCI ML.

The dataset contains 569 samples, 30 numeric features, and a `diagnosis` target (`B` = benign, `M` = malignant). Feature names follow the Kaggle convention: `radius_mean`, `radius_se`, `radius_worst`, etc.

## Files
- `Breast_Cancer_Wisconsin_Excel_Summary.xlsx` — workbook with raw/clean analysis data, summary, dictionary, and QA checks.
- `Breast_Cancer_Wisconsin_Kaggle_Exercises.ipynb` — exercises that load the Kaggle CSV and use the exact Kaggle column names.
- `breast_cancer_wisconsin_diagnostic_cleaned.csv` — analysis-ready copy with diagnosis + 30 measurements.

## Important alignment note
The analysis-ready CSV omits the Kaggle `id` field because it is an identifier, not a measurement. It also omits `Unnamed: 32`, an entirely empty export artifact present in some copies. It does **not** invent replacement IDs. The feature values and labels are from the standard WDBC data mirrored in scikit-learn, with column names aligned to the Kaggle schema. To practise using the exact Kaggle input file, add the original Kaggle dataset to the notebook and set `DATA_PATH` to its `data.csv`.

## Checks
- 569 rows
- 30 numeric measurement columns
- 357 benign (`B`) and 212 malignant (`M`)
- no missing values in the included working dataset
- no duplicate complete rows

## Responsible use
This historical dataset is for education and data-analysis practice. It is not a clinical diagnostic tool and must not be used for medical decisions.
