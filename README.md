# 🕵️‍♂️ Credit Card Fraud Detection

A machine learning project that predicts fraudulent credit card transactions using classification techniques on real-world financial data. This project addresses extreme class imbalance and builds a model that prioritises precision and recall for the fraud class.

---

## 📂 Dataset

- Source: [Kaggle – Credit Card Fraud Detection](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)
- 284,807 transactions with 492 frauds (0.17% fraud rate)
- Features are anonymised (V1 to V28) via PCA; includes `Amount` and `Class` (target)

---

## 🚀 Key Steps

- **EDA:** Class distribution, correlation matrix, and data imbalance visualisation
- **Preprocessing:** Scaling of transaction amount, handling of skewed distributions
- **Resampling:** SMOTE applied to balance the dataset
- **Modeling:** Trained a supervised classification model on the resampled dataset
- **Evaluation:** Assessed performance using classification report, ROC-AUC, and confusion matrix

---

## ✅ Results

| Metric           | Value (example) |
|------------------|-----------------|
| Accuracy         | 0.99            |
| ROC-AUC Score    | 0.98+           |
| Recall (Fraud)   | 0.92            |
| Precision (Fraud)| 0.89            |

> *Metrics may vary slightly depending on random state, preprocessing and model tuning.*

---

## 📈 Visualisations

- Class imbalance chart  
- ROC curve  
- Confusion matrix  
- Feature importance (if applicable)

---

## 🛠️ Tech Stack

- Python
- Scikit-learn
- Pandas, NumPy
- Matplotlib, Seaborn
- Imbalanced-learn (SMOTE)

---

## 🔍 Future Improvements

- Try additional models like XGBoost or Isolation Forest
- Use SHAP or LIME for model interpretability
- Build a Streamlit or Flask app for real-time prediction

#MachineLearning #FraudDetection #Python #DataScience #ImbalancedData #CreditCardFraud #FinanceML #GitHubPortfolio
