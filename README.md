# 📉 Customer Churn Prediction

A machine learning project predicts whether a customer will churn based on various demographic and service usage features. Built using Python and popular ML libraries, the model helps telecom companies proactively identify and retain high-risk customers. 

## 🧠 Problem Statement

Customer churn — the loss of clients or subscribers — is a major concern in highly competitive industries like telecom. This project focuses on:

- Identifying potential churners
- Understanding churn behavior via data analysis
- Building a predictive model using machine learning

---

## 📂 Dataset

- **Source:** [Telco Customer Churn Dataset](https://www.kaggle.com/blastchar/telco-customer-churn)
- **Records:** 7,043 rows
- **Features:** 20 customer features (contract, tenure, monthly charges, etc.)

---

## 🔍 Exploratory Data Analysis (EDA)

- Checked for missing and duplicate values
- Handled blank `"TotalCharges"` entries and converted to float
- Visualized class imbalance and feature distributions
- Performed statistical summaries
- Plotted histograms, box plots, count plots, and heatmaps

---

## 🧹 Data Preprocessing

- Dropped `customerID` column (non-informative)
- Handled missing and blank data entries
- Label encoded categorical variables
- Balanced data using **SMOTE** (Synthetic Minority Over-sampling Technique)

---

## 🤖 Model Training

Trained multiple classifiers using **5-fold cross-validation**:

| Model          | Accuracy (CV) |
|----------------|----------------|
| Decision Tree  | 0.78           |
| Random Forest  | 0.84 ✅        |
| XGBoost        | 0.83           |

The **Random Forest Classifier** performed best and was selected for final evaluation.

---

## 📊 Model Evaluation

- **Accuracy:** ~78%
- **Precision (Churn):** 0.58  
- **Recall (Churn):** 0.58  
- **F1-Score (Churn):** 0.58  
- **Confusion Matrix:**  

```
[[879 157]
[157 216]]
```