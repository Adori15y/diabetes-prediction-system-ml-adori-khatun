# Diabetes Prediction System – Summary

**Author:** Mst. Adori Khatun (MLB-2)

## Problem
Predict whether a person has prediabetes/diabetes from health and lifestyle survey answers,
and compare classification models.

## Dataset
CDC BRFSS 2015 Diabetes Health Indicators (UCI: https://archive.ics.uci.edu/dataset/891).
253,680 respondents, 21 predictors, binary target `Diabetes_binary`.
Only 13.93% are positive, so the data is imbalanced. No missing values.

## Preprocessing
- 80/20 stratified train-test split (random_state=42).
- Binary features kept as 0/1; ordinal features kept as ordered codes.
- StandardScaler on numeric and ordinal features inside a Pipeline, fitted on training data only.
- `class_weight="balanced"` used to handle class imbalance.

## Best Model and Key Metrics
Three models were trained: Logistic Regression, Linear SVM and Random Forest.
**Logistic Regression** was selected (test set):

| Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|
| 0.7316 | 0.3108 | 0.7608 | 0.4413 | 0.8196 |

## Three Major Findings
1. Diabetes rate rises steadily with age.
2. Poor general health, high blood pressure and high BMI are strongly linked with diabetes.
3. The model catches about 76% of diabetes cases, but with many false alarms (precision 0.31).

## One Limitation
The data is self-reported from a 2015 US survey, so it may not represent other populations.
The model is for education only and is not a medical diagnosis tool.