# Hospital Stay and Readmission Prediction

## About the Project

This project is Task 2 of the ACM SIGAI Machine Learning Recruitment process.

The aim is to use the Diabetes 130-US Hospitals dataset to predict:
1. The number of days a patient stays in the hospital.
2. Whether a patient gets readmitted to the hospital.

For this, I have used Linear Regression and Logistic Regression.

## Dataset

Dataset: Diabetes 130-US Hospitals for Years 1999–2008

Source: [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/296/diabetes+130-us+hospitals+for+years+1999+2008)

The dataset contains hospital admission records and patient-related information.

The files used are:
- `diabetic_data.csv`
- `IDS_mapping.csv`

## Features Used

The following features were selected for both models:

- `num_lab_procedures`
- `num_procedures`
- `num_medications`
- `number_outpatient`
- `number_emergency`
- `number_inpatient`
- `number_diagnoses`

## Models

### 1. Linear Regression

Used to predict `time_in_hospital`, which represents the number of days a patient stays in the hospital.

The model was evaluated using:
- MAE
- MSE
- RMSE
- R² Score

I also plotted actual vs predicted values and the residual plot to understand the model's performance.

### 2. Logistic Regression

Used to predict patient readmission.

The target was converted into two classes:
- `1` – Readmitted (`<30`)
- `0` – Not readmitted (`NO` or `>30`)

The model was evaluated using:
- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC

I also checked the confusion matrix, interpreted the odds ratios and tested different classification thresholds using validation data.

**Dataset limitation:** The dataset provides readmission categories of `NO`, `>30` and `<30`. It does not specify whether readmission happened within exactly one week. Therefore, `<30` was used as a proxy for the positive class.

## Libraries Used

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn

## Files in This Repository

- `task2_diabetes_prediction.ipynb` – Notebook containing the code, outputs, plots and explanations.
- `README.md` – Project details.
- `requirements.txt` – Required Python libraries.

## How to Run

1. Download the dataset from the UCI Machine Learning Repository.
2. Upload both
