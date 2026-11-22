# Loan Approval Prediction

A Machine Learning project that predicts whether a loan application will be approved based on applicant information.

![Python](https://img.shields.io/badge/Python-3.13-blue?logo=python)

![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-orange?logo=scikitlearn)

![XGBoost](https://img.shields.io/badge/XGBoost-ML-green)

![License](https://img.shields.io/badge/Status-Completed-success)

---

## Project Overview

This project demonstrates a complete machine learning workflow, including:

- Data Cleaning
- Data Preprocessing
- Label Encoding
- Train-Test Split
- Logistic Regression
- Random Forest
- XGBoost
- Cross Validation
- Model Evaluation
- Model Comparison
- Model Saving using Joblib

---

## Dataset

The dataset contains information about loan applicants, including financial and personal features, along with the loan approval status.

Target Variable:

- loan_status

---

## Project Structure

```text
loan-approval-prediction/
├── data/
│   └── raw/
│       └── loan_approval_dataset.csv
├── images/
│   ├── random_forest_confusion_matrix.png
│   └── xgboost_confusion_matrix.png
├── models/
│   └── loan_approval_model.pkl
├── notebooks/
│   └── loan_approval_project.ipynb
├── requirements.txt
└── README.md
```

---

## Machine Learning Models

The following models were implemented:

- Logistic Regression
- Random Forest
- XGBoost

---

## Model Performance

| Model | Cross Validation Accuracy | Test Accuracy |
|--------|--------------------------:|--------------:|
| Logistic Regression | 91.24% | 92.39% |
| Random Forest | 98.13% | **98.24%** |
| XGBoost | **98.57%** | 98.13% |

<h3>Random Forest Confusion Matrix</h3>

<p align="center">
  <img src="images/random_forest_confusion_matrix.png" width="500">
</p>

<h3>XGBoost Confusion Matrix</h3>

<p align="center">
  <img src="images/xgboost_confusion_matrix.png" width="500">
</p>

## Best Model

The Random Forest model achieved the highest test accuracy of **98.24%** and was selected as the final model.

The trained model was saved using **Joblib** for future predictions.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- Matplotlib
- Joblib
- Jupyter Notebook

---

## Future Improvements

- Build an interactive Streamlit application.
- Deploy the model.
- Improve feature engineering.
- Perform hyperparameter tuning.

---

## Author

Mahmoud Elbdwehe
