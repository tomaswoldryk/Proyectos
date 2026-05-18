# 📱 Telecom Customer Churn Prediction

## 📌 Overview

This project uses Machine Learning to predict customer churn for a telecom company.  
The objective is to identify customers at risk of leaving the service and provide insights to improve retention strategies.

---

## 🎯 Business Problem

Customer churn is one of the biggest challenges for telecom companies because acquiring new customers is significantly more expensive than retaining existing ones.

This project aims to:

- Predict which customers are likely to churn
- Identify the key factors driving churn
- Provide actionable insights for customer retention strategies

---

## 📊 Dataset

- **Source:** Kaggle - Telco Customer Churn Dataset
- **Records:** 7,043 customers
- **Features:** 21 variables (demographics, account information, services, charges)
- **Target Variable:** `Churn` (Yes/No)

### Key Features

| Feature | Description |
|----------|-------------|
| `tenure` | Number of months the customer stayed |
| `MonthlyCharges` | Monthly bill amount |
| `TotalCharges` | Total amount charged |
| `Contract` | Contract type (Month-to-month, One year, Two year) |
| `InternetService` | Internet service type |
| `PaymentMethod` | Payment method used |

---

## 🛠️ Technologies Used

- **Python 3.9+**
- **Pandas** & **NumPy** for data manipulation
- **Scikit-learn**
  - Logistic Regression
  - Random Forest
  - Support Vector Machine (SVM)
  - K-Nearest Neighbors (KNN)
- **Matplotlib** & **Seaborn** for data visualization
- **Jupyter Notebook**

---

## 📈 Model Performance

| Model | Accuracy | Precision (Churn) | Recall (Churn) | F1-Score |
|--------|-----------|-------------------|----------------|-----------|
| Random Forest | 81.4% | 0.71 | 0.51 | 0.59 |
| Logistic Regression | 80.9% | 0.66 | 0.58 | 0.62 |
| SVM | 80.8% | 0.69 | 0.50 | 0.58 |
| KNN | 77.6% | 0.59 | 0.52 | 0.55 |

### Best Model
**Random Forest** achieved the highest accuracy, while **Logistic Regression** provided a more balanced churn recall score.

---

## 🔍 Key Insights

### Top Factors Influencing Churn

1. **Contract Type**  
   Customers with month-to-month contracts are significantly more likely to churn.

2. **Tenure**  
   New customers are more likely to leave during the first months.

3. **Monthly Charges**  
   Higher monthly charges correlate with increased churn probability.

4. **Paperless Billing**  
   Customers using paperless billing show higher churn rates.

5. **Online Security**  
   Customers without online security services are more likely to churn.

---

## 📊 Visualizations Included

- Distribution plots for numerical variables
- Correlation heatmap
- Confusion matrices
- ROC curves for model comparison

---

## 📂 Project Structure

```text
customer-churn-prediction/
│
├── data/
│   ├── raw/
│   │   └── telco_customer_churn.csv
│   │
│   └── processed/
│       ├── churn_data_clean.csv
│       ├── X_train.pkl
│       ├── X_test.pkl
│       ├── y_train.pkl
│       └── y_test.pkl
│
├── notebooks/
│   └── customer_churn.ipynb
│
├── src/
│   ├── preprocessing.py
│   ├── train_models.py
│   ├── evaluate.py
│   └── utils.py
│
├── models/
│   ├── knn_model.pkl
│   ├── svm_model.pkl
│   ├── random_forest_model.pkl
│   ├── logistic_regression_model.pkl
│   ├── scaler.pkl
│   ├── model_metrics.csv
│   └── classification_report.csv
│
├── images/
│   ├── distribution.png
│   ├── correlation_heatmap.png
│   ├── confusion_matrix.png
│   └── roc_curve.png
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

## 🚀 How to Run

### 1. Clone the repository

```bash
git clone https://github.com/tomaswoldryk/customer-churn-prediction.git
cd customer-churn-prediction
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Run the notebook

```bash
jupyter notebook notebooks/customer_churn.ipynb
```

---

## 💻 Example Code

```python
import pandas as pd
from sklearn.ensemble import RandomForestClassifier

# Load dataset
df = pd.read_csv("data/raw/telco_customer_churn.csv")

# Data preprocessing
df["TotalCharges"] = pd.to_numeric(
    df["TotalCharges"],
    errors="coerce"
)

df.dropna(inplace=True)

# Train model
rf_model = RandomForestClassifier(
    n_estimators=500,
    random_state=50
)

rf_model.fit(X_train, y_train)

# Predictions
predictions = rf_model.predict(X_test)
```

---

## 📌 Business Recommendations

Based on the analysis, the telecom company should:

1. Encourage **month-to-month customers** to switch to long-term contracts.
2. Improve **customer onboarding**, especially during the first year.
3. Review pricing strategies for customers with **high monthly charges**.
4. Offer **security-related services** to reduce churn probability.
5. Focus retention campaigns on **high-risk customer segments**.

---

## 🔮 Future Improvements

- Implement **XGBoost** and **CatBoost**
- Develop a **real-time churn prediction API**
- Add **customer segmentation**
- Build an interactive **dashboard using Power BI or Streamlit**
- Explore **deep learning models**

---

## 👤 Author

**Tomás Gómez**

GitHub: [@tomaswoldryk](https://github.com/tomaswoldryk)