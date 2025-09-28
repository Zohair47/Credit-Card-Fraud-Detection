# Credit Card Fraud Detection  

## 📊 Dataset

- Source: [Kaggle – Credit Card Fraud Detection](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)
- 284,807 transactions
- 492 fraud cases (0.17% of total)
- All features (V1–V28) are anonymised via PCA

---

## 🚀 Workflow Overview

### 1. Exploratory Data Analysis (EDA)
- Class imbalance visualisation
- Correlation heatmap
- Distribution of features

### 2. Preprocessing
- Dropped `Time` feature
- Scaled `Amount` feature
- Train-test split

### 3. Handling Imbalanced Data
- Applied **SMOTE (Synthetic Minority Over-sampling Technique)**
- Balanced the dataset before training

### 4. Model Training
- Trained a classification model using Scikit-learn
- Hyperparameter tuning (if applicable)

### 5. Evaluation
- Classification report (Precision, Recall, F1-Score)
- Confusion matrix
- ROC-AUC curve

---

## ✅ Results

| Metric           | Value (example) |
|------------------|-----------------|
| Accuracy         | 0.99            |
| ROC-AUC Score    | 0.98+           |
| Recall (Fraud)   | 0.92            |
| Precision (Fraud)| 0.89            |

---

## 📈 Visuals

- Class Distribution  
- Confusion Matrix  
- ROC Curve  
- Optional: SHAP or Feature Importance  

---

## 🛠️ Technologies Used

- Python 3.x  
- Scikit-learn  
- Pandas, NumPy  
- Matplotlib, Seaborn  
- Imbalanced-learn (SMOTE)

---
