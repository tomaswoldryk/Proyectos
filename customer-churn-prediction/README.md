# 📱 Telecom Customer Churn Prediction

## 📌 Overview
Machine learning model to predict customer churn for a telecom company. Identifies customers at risk of leaving, enabling proactive retention strategies.

## 🎯 Business Problem
Customer churn is a critical issue for telecom companies. This project aims to:
- Predict which customers are likely to churn
- Identify key factors driving churn
- Provide actionable insights for retention teams

## 📊 Dataset
- **Source:** Kaggle - Telco Customer Churn
- **Records:** 7,043 customers
- **Features:** 21 columns (demographics, account info, services, charges)
- **Target:** Churn (Yes/No)

### Key Features
| Feature | Description |
|---------|-------------|
| tenure | Number of months customer stayed |
| MonthlyCharges | Monthly bill amount |
| TotalCharges | Total amount charged |
| Contract | Type of contract (Month-to-month, One year, Two year) |
| InternetService | Type of internet service |
| PaymentMethod | Payment method used |

## 🔧 Technologies
- Python 3.9+
- Pandas, NumPy
- Scikit-learn (Random Forest, Logistic Regression, SVM, KNN)
- XGBoost, CatBoost
- Matplotlib, Seaborn, Plotly
- Missingno (visualize missing data)

## 📈 Models Performance

| Model | Accuracy | Precision (Churn) | Recall (Churn) | F1-Score |
|-------|----------|-------------------|----------------|----------|
| Random Forest | 81.4% | 0.71 | 0.51 | 0.59 |
| Logistic Regression | 80.9% | 0.66 | 0.58 | 0.62 |
| SVM | 80.8% | 0.69 | 0.50 | 0.58 |
| KNN | 77.6% | 0.59 | 0.52 | 0.55 |

## 🔍 Key Insights

### Top Factors Influencing Churn
1. **Contract Type** - Month-to-month customers are most likely to churn
2. **Tenure** - Newer customers have higher churn rates
3. **Monthly Charges** - Higher charges correlate with higher churn
4. **Paperless Billing** - Customers with paperless billing churn more
5. **No Online Security** - Lack of security features increases churn risk

### Visualizations Included
- Distribution plots for numerical features
- Correlation heatmap of churn factors
- Confusion matrices for each model
- ROC curves comparing model performance

## 📁 Project Structure

customer-churn-prediction/
&nbsp;&nbsp;├── data/
&nbsp;&nbsp;│&nbsp;&nbsp; ├── raw/ # Raw dataset
&nbsp;&nbsp;│ &nbsp;&nbsp;│ &nbsp;&nbsp;└── telco_customer_churn.csv
&nbsp;&nbsp;│ &nbsp;&nbsp;└── processed/ # Cleaned data
&nbsp;&nbsp;│ &nbsp;&nbsp;├── churn_data_clean.csv
&nbsp;&nbsp;│ &nbsp;&nbsp;├── X_train.pkl
&nbsp;&nbsp;│ &nbsp;&nbsp;├── X_test.pkl
&nbsp;&nbsp;│ &nbsp;&nbsp;├── y_train.pkl
&nbsp;&nbsp;│ &nbsp;&nbsp;└── y_test.pkl
&nbsp;&nbsp;├── notebooks/ # Jupyter notebooks
&nbsp;&nbsp;│ &nbsp;&nbsp;└── customer_churn.ipynb
&nbsp;&nbsp;├── models/ # Saved models
&nbsp;&nbsp;│ &nbsp;&nbsp;├── knn_model.pkl
&nbsp;&nbsp;│ &nbsp;&nbsp;├── svm_model.pkl
&nbsp;&nbsp;│ &nbsp;&nbsp;├── random_forest_model.pkl
&nbsp;&nbsp;│ &nbsp;&nbsp;├── logistic_regression_model.pkl
&nbsp;&nbsp;│ &nbsp;&nbsp;├── scaler.pkl
&nbsp;&nbsp;│ &nbsp;&nbsp;├── model_metrics.csv
&nbsp;&nbsp;│ &nbsp;&nbsp;└── classification_report_.csv
&nbsp;&nbsp;├── images/ # Visualizations
&nbsp;&nbsp;│ &nbsp;&nbsp;├── distribution_.png
&nbsp;&nbsp;│ &nbsp;&nbsp;├── correlation_heatmap.png
&nbsp;&nbsp;│ &nbsp;&nbsp;├── confusion_matrix_.png
&nbsp;&nbsp;│ &nbsp;&nbsp;└── roc_curve_.png
&nbsp;&nbsp;├── README.md
&nbsp;&nbsp;├── requirements.txt
&nbsp;&nbsp;└── .gitignore


## 🚀 How to Run

### 1. Clone the repository
```bash
git clone https://github.com/tomaswoldryk/customer-churn-prediction.git
cd customer-churn-prediction
```
## Install dependencies

pip install -r requirements.txt

## 3. Run the notebook

jupyter notebook notebooks/customer_churn.ipynb

## 4. Or run as Python script

python notebooks/customer_churn.py

## Sample code

# Load and preprocess data
df = pd.read_csv("data/raw/telco_customer_churn.csv")
df['TotalCharges'] = pd.to_numeric(df['TotalCharges'], errors='coerce')
df = df.dropna()

# Train Random Forest model
from sklearn.ensemble import RandomForestClassifier
rf_model = RandomForestClassifier(n_estimators=500, random_state=50)
rf_model.fit(X_train, y_train)

# Predict churn
predictions = rf_model.predict(X_test)

## Business Recommendations

Based on the analysis, the telecom company should:

1. Offer incentives to month-to-month customers to convert to longer contracts
2. Improve onboarding for new customers (first 12 months are critical)
3. Improve onboarding for new customers (first 12 months are critical)
4. Review pricing strategy for high monthly charges
5. Target retention efforts on customers with paperless billing

## Future Improvements

Implement deep learning models (Neural Networks)

Add customer sentiment analysis from support calls

Create real-time churn prediction API

Develop customer segmentation for targeted campaigns

## 👤 Author

GitHub: [@tomaswoldryk](https://github.com/tomaswoldryk)