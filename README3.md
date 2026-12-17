# SIGAI Task 4 – The Nearest Neighbour Investigation

## Project Overview

This project investigates the K-Nearest Neighbours (KNN) algorithm using the SIGNAL_SHIELD dataset. The objective is to classify network traffic as benign or suspicious and understand how different factors affect KNN performance.

## Dataset

- Dataset: SIGNAL_SHIELD
- Total records: 7,070
- Total columns: 18
- Features: 17
- Target column: `label`
- Label 0: Benign traffic
- Label 1: Suspicious traffic

The dataset contains numerical and categorical features related to network traffic.

## Work Completed

1. **Dataset Exploration:** Examined dataset dimensions, data types, missing values, duplicate records, class distribution, and feature distributions.
2. **KNN Model:** Built a KNN classification model using preprocessing, feature scaling, and one-hot encoding.
3. **Distance Metrics:** Compared Euclidean, Manhattan, and Minkowski distance metrics.
4. **Value of K:** Tested different K values from 1 to 15.
5. **Model Investigation:** Studied the effects of feature scaling, class distribution, random noise features, and outliers.
6. **Final Interpretation:** Evaluated the model and discussed its strengths, limitations, and possible improvements.

## Final Model

- Algorithm: K-Nearest Neighbours
- Distance metric: Manhattan
- K value: 5
- Features: Excluded `random_noise_1` and `random_noise_2`

## Final Test Results

| Metric | Score |
|---|---:|
| Accuracy | 88.79% |
| Precision | 91.26% |
| Recall | 88.07% |
| F1-score | 89.64% |
| ROC-AUC | 95.46% |

## Tools and Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook / Google Colab

## Important Note

The final preprocessing pipeline performs missing-value imputation, scaling, and categorical encoding using training data only.

Some earlier exploratory experiments reused the test set while comparing model settings. Therefore, those exploratory results should not be treated as independent final evaluations. A fresh untouched test set would provide a stronger evaluation.

## How to Run

1. Open `task4_knn_investigation.ipynb` in Google Colab or Jupyter Notebook.
2. Run the notebook cells from top to bottom.
3. The dataset is loaded directly from the provided GitHub CSV URL.

The dataset is not included in this submission.
