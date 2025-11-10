# Rainfall Prediction

## Overview
This project builds a binary rainfall predictor using daily weather observations. The goal is to classify whether rainfall will occur (`yes`) or not (`no`) based on atmospheric features.

## Dataset
- Source: `rainfall.csv`
- Shape: 366 rows × 12 columns before preprocessing
- Target: `rainfall` (categorical `yes`/`no`)
- Key features: pressure, temperature, dewpoint, humidity, cloud cover, sunshine duration, wind direction, wind speed

## Exploratory Data Analysis
- Checked structure, data types, and summary statistics.
- Handled inconsistent column names by stripping whitespace.
- Visualized distributions (histograms with KDE) to understand skewness and detect potential outliers.
- Correlation heatmap (`|corr| > 0.8`) highlighted multicollinearity between `maxtemp`, `mintemp`, `temparature`, and `dewpoint`.

## Preprocessing
1. Renamed columns and trimmed trailing spaces.
2. Encoded `rainfall` labels (`yes` → 1, `no` → 0).
3. Removed redundant columns (`maxtemp`, `mintemp`) and non-predictive `day` column.
4. Filled missing values in `winddirection` and `windspeed` with column means (only 1 missing entry each).
5. Split data into train/test sets using stratified sampling (`test_size=0.2`, `random_state=2`).
6. Addressed class imbalance with two strategies:
   - **SMOTE** (`random_state=22`)
   - **RandomOverSampler** (`random_state=22`)
7. Scaled features separately for each resampled training set using `StandardScaler`.

## Modeling
Evaluated three classifiers on both resampling strategies:
- Logistic Regression (`liblinear` defaults)
- Support Vector Classifier (RBF kernel)
- XGBoost Classifier (`XGBClassifier`)

### Key Results
- SVC with SMOTE delivered the best validation accuracy (≈0.88).
- XGBClassifier overfit heavily (train accuracy = 1.0) without translating to better validation scores.

### Detailed Metrics (SVC + SMOTE)
- Accuracy: 0.88
- Precision / Recall / F1:
  - Class 0 (No Rainfall): P=0.86, R=0.75, F1=0.80
  - Class 1 (Rainfall): P=0.89, R=0.94, F1=0.91
- Confusion Matrix:
  - True Negatives: 18
  - False Positives: 6
  - False Negatives: 3
  - True Positives: 47


