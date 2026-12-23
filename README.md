# Bank GoodCredit – Banking Credit Risk Prediction

## Project Overview

This project focuses on predicting banking credit risk by identifying customers who may have a bad credit history.

**Project ID:** PM-PR-0015  
**Domain:** Banking and Financial Services  
**Project Type:** Data Science / Machine Learning Internship Project

## Objectives

- Explore and understand customer banking data.
- Perform data cleaning and feature engineering.
- Build predictive credit-risk classification models.
- Compare machine learning algorithms.
- Evaluate model performance using appropriate metrics.
- Develop an experimental credit scoring approach.

## Technologies Used

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- XGBoost
- Jupyter Notebook
- SQL / MySQL

## Project Workflow

1. Data loading and initial inspection
2. Exploratory Data Analysis
3. Data cleaning and quality validation
4. Account-level feature engineering
5. Enquiry-level feature engineering
6. Customer-level feature matrix creation
7. Feature selection and preprocessing
8. Chronological model validation
9. Model comparison and hyperparameter tuning
10. Final model evaluation
11. Calibration and credit score development
12. Exporting project results

## Model Performance

**Selected Model:** Tuned XGBoost

| Metric | Result |
|---|---:|
| Test Gini | 31.15% |
| Test ROC-AUC | 0.6558 |
| Test KS | 25.07% |
| Test PR-AUC | 0.0698 |
| Score PSI | 0.075 |

**Validation Strategy:** Expanding-window chronological cross-validation.

## Key Findings

- The tuned XGBoost model achieved a test Gini of 31.15%.
- The model's Gini was 6.75 percentage points below the client benchmark of 37.90%.
- The score PSI of 0.075 indicated stability under the evaluation performed.
- Calibration did not improve the Brier score and requires further investigation.

## Project Files

- `PM-PR-0015_Bank_GoodCredit_Credit_Risk_Prediction_Final_Project.ipynb` – Project notebook.

## Important Note

This is an internship project developed for educational and analytical purposes. The model and credit score are experimental and are not validated for operational lending decisions.

Original datasets and confidential customer information are not included in this repository.
