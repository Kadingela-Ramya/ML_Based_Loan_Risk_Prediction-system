# 💳 Loan Risk Prediction System

## Overview
This project uses Machine Learning to predict whether a loan applicant is **safe or risky**.  
It helps in making better lending decisions by analyzing applicant data like income, loan amount, and credit history.

---

## Objective
To build a model that can identify loan risk and reduce the chances of loan defaults.

---

## Tech Stack
- Python  
- Pandas, NumPy  
- Scikit-learn  
- Matplotlib, Seaborn  
- Jupyter Notebook  

---

## Approach
- Data cleaning (handled missing values and outliers)  
- Feature engineering (**LTI = Loan Amount / Annual Income**)  
- Handled imbalanced data using **SMOTE**  
- Data split: 70% Train, 15% Validation, 15% Test  
- Model used: **Random Forest Classifier**

---

## Results
- Achieved 91.26% of accuracy in predicting loan risk  
- Improved performance using SMOTE and feature engineering  

---

## Project Files
- `notebooks/Loan_Risk_Prediction_system.ipynb`

---


## How to Run

```bash
git clone https://github.com/Kadingela-Ramya/ML_Based_Loan_Risk_Prediction-system.git
cd ML_Based_Loan_Risk_Prediction-system
pip install -r requirements.txt
jupyter notebook
```

Open `notebooks/Loan_Risk_Prediction.ipynb`.