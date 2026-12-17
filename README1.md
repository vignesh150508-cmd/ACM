# ACM
tasks
# AI4I 2020 Machine Failure Prediction.

## Introduction

This project focuses on predicting machine failures using the AI4I 2020 Predictive Maintenance Dataset. The main aim is to study machine operating conditions and identify patterns that may help predict whether a machine will fail.

## Dataset

The dataset contains 10,000 records with information about machine type, air temperature, process temperature, rotational speed, torque and tool wear. The target variable used for prediction is `Machine failure`.

## Project Work

The dataset was first examined to understand its structure and check for missing values, duplicate records and unusual values. Exploratory data analysis was then performed using different plots to study the relationship between machine measurements and failures.

Three additional features were created: Temperature Difference, Mechanical Power and Torque-Wear Interaction. Their usefulness was checked by comparing model performance with and without the additional features.

Logistic Regression, Decision Tree and Random Forest algorithms were trained and compared. Hyperparameter tuning was performed to improve model performance. Since machine failures are relatively rare in the dataset, precision, recall, F1-score, ROC-AUC and PR-AUC were considered along with accuracy.

## Model Results

Random Forest was selected as the final model based on its cross-validation performance, particularly its PR-AUC score.

On the test dataset, the model achieved an accuracy of 99.15%, precision of approximately 93%, recall of approximately 81% and an F1-score of approximately 87%. Its ROC-AUC was 0.9685 and PR-AUC was 0.8789.

## Tools Used

Python was used for the implementation. The main libraries used were Pandas, NumPy, Matplotlib, Seaborn and Scikit-learn.

## Running the Project

Open the notebook `task1_machine_failure.ipynb` using Google Colab or Jupyter Notebook. Make sure the AI4I 2020 dataset is available and update the dataset path if required. Run the notebook cells in order to reproduce the analysis and results.
