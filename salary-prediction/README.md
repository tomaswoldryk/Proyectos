# 💰 Data Science Salary Predictor

## 📌 Overview

This project uses Machine Learning to analyze and predict **Data Science salaries** based on factors such as job title, experience level, employment type, remote work ratio, and company location.

The goal is to help both **data professionals** and **companies** better understand salary trends and compensation benchmarks in the data industry.

---

## 🎯 Business Problem

Salary transparency remains a challenge in the data science industry. Compensation varies significantly depending on experience, geography, and job specialization.

This project aims to:

- Predict salary ranges for data-related jobs
- Identify the main factors influencing compensation
- Analyze salary trends across countries and experience levels
- Provide market insights for professionals and recruiters

---

## 📊 Dataset

- **Source:** Kaggle - Data Science Salaries Dataset (2023)
- **Records:** 3,755 salary entries
- **Features:** Job title, experience level, employment type, remote ratio, company location, employee residence, salary currency

### Key Features

| Feature | Description |
|----------|-------------|
| `experience_level` | Seniority level (Entry, Mid, Senior, Executive) |
| `job_title` | Role title (Data Scientist, ML Engineer, etc.) |
| `employment_type` | Full-time, contract, freelance, etc. |
| `remote_ratio` | Percentage of remote work |
| `company_location` | Country of the company |
| `employee_residence` | Employee's country |

---

## 🛠️ Technologies Used

- **Python 3.9+**
- **Pandas** & **NumPy** for data manipulation
- **Scikit-learn**
  - Linear Regression
  - Random Forest Regressor
- **Matplotlib** & **Seaborn** for visualization
- **Jupyter Notebook**

---

## 📈 Model Performance

| Model | MAE | RMSE | R² |
|--------|------|------|------|
| Linear Regression | $115,916 | $403,391 | 0.003 |
| Random Forest | $128,962 | $430,918 | -0.138 |

### Model Evaluation

The predictive performance of the models was limited due to the high variability of salary distributions and strong dependence on external market factors.

This highlights the complexity of salary prediction in the data science industry and suggests that additional feature engineering and more advanced models may improve performance.

---

## 🔍 Key Insights

### Main Findings

1. **Experience Matters**  
   Executive-level positions earn significantly more than entry-level roles.

2. **Job Specialization Impacts Salary**  
   Machine Learning and specialized Data Science roles tend to have higher compensation.

3. **Geographic Differences**  
   Salaries vary substantially across countries due to local market conditions and currency differences.

4. **Remote Work Trends**  
   Fully remote positions represent a large share of the dataset.

---

## 📊 Visualizations Included

- Salary distribution plots
- Salary comparison by experience level
- Country-based salary analysis
- Correlation heatmaps
- Model evaluation plots

---

## 📂 Project Structure

```text
salary-prediction/
│
├── data/
│   ├── raw/
│   │   └── ds_salaries.csv
│   │
│   └── processed/
│       ├── salary_data_clean.csv
│       ├── X_train.pkl
│       ├── X_test.pkl
│       ├── y_train.pkl
│       └── y_test.pkl
│
├── notebooks/
│   └── salary_prediction.ipynb
│
├── src/
│   ├── preprocessing.py
│   ├── train_models.py
│   ├── evaluate.py
│   └── utils.py
│
├── models/
│   ├── linear_regression_model.pkl
│   ├── random_forest_model.pkl
│   ├── scaler.pkl
│   ├── model_metrics.csv
│   └── feature_importance.csv
│
├── images/
│   ├── salary_distribution.png
│   ├── experience_salary.png
│   ├── country_salary_analysis.png
│   ├── correlation_heatmap.png
│   └── model_comparison.png
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

## 🚀 How to Run

### 1. Clone the repository

```bash
git clone https://github.com/tomaswoldryk/salary-prediction.git
cd salary-prediction
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Run the notebook

```bash
jupyter notebook notebooks/salary_prediction.ipynb
```

---

## 💻 Example Code

```python
import pandas as pd
from sklearn.ensemble import RandomForestRegressor

# Load dataset
df = pd.read_csv("data/raw/ds_salaries.csv")

# Feature engineering
df = df.dropna()

# Train model
rf_model = RandomForestRegressor(
    n_estimators=500,
    random_state=42
)

rf_model.fit(X_train, y_train)

# Predictions
predictions = rf_model.predict(X_test)
```

---

## 📌 Business Recommendations

Based on the analysis:

1. Companies should benchmark salaries based on **experience level and region**.
2. Data professionals can use market trends to negotiate compensation.
3. Organizations hiring globally should consider **remote compensation strategies**.
4. Specialized technical roles deserve differentiated salary bands.

---

## 🔮 Future Improvements

- Improve feature engineering
- Add **XGBoost** and **CatBoost**
- Build an interactive **salary prediction app**
- Create a **Power BI dashboard**
- Include inflation and cost-of-living adjustments

---

## 👤 Author

**Tomás Gómez**

GitHub: [@tomaswoldryk](https://github.com/tomaswoldryk)