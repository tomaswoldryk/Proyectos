# 💰 Data Science Salary Predictor

## 📌 Overview
Machine learning model to predict data science salaries based on job title, experience level, location, and company factors.

## 🎯 Business Problem
Help data professionals and companies understand salary benchmarks in the data science field.

## 📊 Dataset
- **Source:** Kaggle - Data Science Salaries 2023
- **Records:** 3,755 salary entries
- **Features:** Experience level, job title, employment type, remote ratio, location

## 🔧 Technologies
- Python 3.9+
- Pandas, NumPy
- Scikit-learn (Linear Regression, Random Forest)
- XGBoost
- Matplotlib, Seaborn

## 📈 Models Evaluated
| Model | MAE | RMSE | R² |
|-------|-----|------|-----|
| Linear Regression | $115,916 | $403,391 | 0.003 |
| Random Forest | $128,962 | $430,918 | -0.138 |

## 🔍 Key Insights
1. **Top paying countries:** CL ($15M avg), HU ($9.5M), JP ($2.9M)
2. **Experience matters:** Executive roles pay 3x more than entry level
3. **Job categories:** Data Science/ML roles pay highest ($250K avg)
4. **Remote work:** 100% remote roles dominate the dataset

## 📁 Project Structure

salary-prediction/
&nbsp;&nbsp;├── data/ # Dataset files
&nbsp;&nbsp;├── notebooks/ # Jupyter notebooks
&nbsp;&nbsp;│&nbsp;&nbsp; └── salary_prediction.ipynb
&nbsp;&nbsp;├── models/ # Saved models
&nbsp;&nbsp;├── images/ # Visualizations
&nbsp;&nbsp;├── README.md
&nbsp;&nbsp;├── requirements.txt
&nbsp;&nbsp;└── .gitignore

## 🚀 How to Run
```bash
git clone https://github.com/tomaswoldryk/salary-prediction.git
cd salary-prediction
pip install -r requirements.txt
jupyter notebook notebooks/salary_prediction.ipynb
```

## 👤 Author

GitHub: [@tomaswoldryk](https://github.com/tomaswoldryk)