
# 💳 Credit Card Fraud Detection – Machine Learning Project

## 📌 Overview

This project focuses on detecting fraudulent credit card transactions using supervised machine learning techniques. The dataset contains real-world anonymized credit card transactions labeled as fraudulent or legitimate. The primary goal is to identify fraud patterns and build predictive models that generalize well.

---

## 🎯 Objective

To develop a binary classification model that can accurately predict fraudulent credit card transactions, helping financial institutions prevent loss and ensure customer trust.

---

## 📊 Dataset

- Source: [Kaggle Credit Card Fraud Detection Dataset](https://www.kaggle.com/mlg-ulb/creditcardfraud)
- Number of transactions: 284,807
- Fraudulent transactions: 492 (highly imbalanced dataset)
- Features are anonymized (V1 to V28), with `Time`, `Amount`, and `Class` (target)

---

## 🔍 Workflow

### 1. Data Preprocessing
- Checked for missing values and data types
- Normalized `Amount` and `Time` features
- Handled class imbalance using undersampling or SMOTE (if applicable)

### 2. Exploratory Data Analysis (EDA)
- Distribution of fraud vs. non-fraud transactions
- Correlation heatmaps and class distribution visualizations

### 3. Model Building
- Algorithms used:
  - Logistic Regression
  - Random Forest
  - Support Vector Machine (SVM)
- Evaluated using metrics: Accuracy, Precision, Recall, F1-Score, ROC-AUC

### 4. Model Evaluation
- Confusion matrix and classification report
- ROC-AUC curve comparison

---

## ✅ Results

- Achieved high recall score, ensuring fraudulent transactions are effectively caught
- Demonstrated the importance of precision-recall tradeoff in imbalanced classification

---

## 🛠️ Technologies Used

- Python (Jupyter Notebook)
- Libraries:
  - pandas, numpy
  - matplotlib, seaborn
  - scikit-learn

---

## 📁 Repository Structure

```
creditcard-fraud-detection/
│
├── CreditCard_Fraud_Detection.ipynb   # Main Notebook
├── README.md                          # Project overview
└── requirements.txt                   # Python dependencies
```

---

## 📬 Contact

For questions or collaborations:

- 📧 your-email@example.com
- 💼 LinkedIn: [Your LinkedIn](https://linkedin.com/in/yourprofile)
- 🧑‍💻 GitHub: [Your GitHub](https://github.com/yourusername)

---

## ⚠️ Disclaimer

This project is for educational purposes only. The dataset is anonymized and does not contain sensitive customer information.

---
