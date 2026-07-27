# Customer Transaction Prediction

## Overview

This project focuses on predicting whether a customer will make a transaction based on anonymized banking features. The objective is to build an accurate machine learning classification model that can identify potential customers while handling class imbalance effectively.

---

## Problem Statement

Financial institutions need to identify customers who are likely to make future transactions. Since the dataset contains highly anonymized numerical features and an imbalanced target variable, the project involves extensive preprocessing, exploratory data analysis, feature scaling, imbalance handling, and model evaluation.

---

## Dataset Information

- **Dataset:** Customer Transaction Prediction
- **Target Variable:** `target`
- **Features:** 200 anonymized numerical features (`var_0` to `var_199`)
- **Rows:** 200,000+
- **Problem Type:** Binary Classification

---

## Project Workflow

1. Data Loading
2. Exploratory Data Analysis (EDA)
3. Data Cleaning
4. Missing Value Analysis
5. Outlier Detection
6. Feature Scaling
7. Train-Test Split
8. Handling Class Imbalance using SMOTE
9. Model Building
10. Model Evaluation
11. Performance Comparison

---

## Machine Learning Models Used

- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier
- XGBoost Classifier
- LightGBM Classifier

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- LightGBM
- Imbalanced-Learn (SMOTE)

---

## Evaluation Metrics

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1 Score
- ROC-AUC Score
- Confusion Matrix
- ROC Curve
- Precision-Recall Curve

---

## Project Structure

```
Customer-Transaction-Prediction
│
├── Dataset/
├── Images/
├── PRCP-1003-Customer Transaction Prediction.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

---

## Installation

Clone the repository

```bash
git clone https://github.com/Priyashree1312/Customer-Transaction-Prediction.git
```

Move into the project

```bash
cd Customer-Transaction-Prediction
```

Install all dependencies

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook

```bash
jupyter notebook
```

Open

```
PRCP-1003-Customer Transaction Prediction.ipynb
```

---

## Results

The project compares multiple machine learning algorithms and evaluates their performance using various classification metrics. Models are analyzed based on predictive accuracy, precision, recall, F1-score, and ROC-AUC to determine the most effective solution for customer transaction prediction.

---

## Future Improvements

- Hyperparameter tuning
- Feature Engineering
- Ensemble Learning
- Model Deployment using Streamlit or Flask
- Explainability using SHAP

---

## Author

**Priyashree Panda**

GitHub:
https://github.com/Priyashree1312

LinkedIn:
https://www.linkedin.com/in/priyashree-panda-063ab91bb