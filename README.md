# Diabetes Prediction System

A machine learning project that predicts whether a person has prediabetes/diabetes
using 21 health and lifestyle indicators from the CDC BRFSS 2015 survey.

## Author
- **Name:** [Mst. Adori Khatun]
- **Batch:** [MLB-2]

## Dataset
- **Source (UCI):** https://archive.ics.uci.edu/dataset/891
- **File used:** `diabetes_binary_health_indicators_BRFSS2015.csv`
- **Size:** 253,680 rows, 22 columns (21 predictors + 1 target)
- **Target:** `Diabetes_binary` (0 = No diabetes, 1 = Prediabetes/Diabetes)
- **Class balance:** 86.07% No diabetes, 13.93% Prediabetes/Diabetes (imbalanced)

## Feature Preparation
- **Binary features (14):** kept as 0/1.
- **Ordinal features (GenHlth, Age, Education, Income):** kept as ordered codes and scaled.
- **Numeric features (BMI, MentHlth, PhysHlth):** scaled with StandardScaler.
- 80/20 stratified train-test split (`random_state=42`).
- Scaling is done inside a Pipeline, fitted on training data only (no data leakage).

## Models Trained
- Logistic Regression
- Support Vector Machine (LinearSVC)
- Random Forest

All models use `class_weight="balanced"` to handle class imbalance.

## Model Comparison (Test Set)

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|---|
| **Logistic Regression** | 0.7316 | 0.3108 | 0.7608 | 0.4413 | 0.8196 |
| Random Forest | 0.7272 | 0.3085 | 0.7717 | 0.4408 | 0.8225 |
| SVM | 0.7275 | 0.3083 | 0.7686 | 0.4400 | 0.8194 |

**Best model:** Logistic Regression. It has the highest F1, is simple and easy to interpret,
and shows almost no overfitting. All three models performed almost the same.

## How to Run
1. Install the required packages:
   ```
   pip install -r requirements.txt
   ```
2. Download `diabetes_binary_health_indicators_BRFSS2015.csv` from the dataset link above
   and put it in the same folder as the notebook.
3. Open `Project-2.Diabetes prediction.ipynb` and run all cells.

## Files
- `Project-2.Diabetes prediction.ipynb` – main notebook
- `summary.md` – one-page summary
- `requirements.txt` – required packages
- `README.md` – this file

## Medical Disclaimer
This project is for **educational purposes only**. It is **not a medical diagnosis tool**.
Please consult a doctor for any health concerns.