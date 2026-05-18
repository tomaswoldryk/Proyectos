# 📊 Sales Data ETL Pipeline

## 📌 Overview

This project implements an **end-to-end ETL (Extract, Transform, Load) pipeline** for sales transaction data.

The pipeline extracts raw sales data, performs cleaning and transformations, and loads the processed data into a **SQLite database** for analytics and business intelligence reporting.

The objective is to simulate a real-world data workflow commonly used in analytics and data engineering environments.

---

## 🎯 Business Problem

Businesses generate large amounts of transactional sales data, but raw information alone is not useful for decision-making.

This project aims to:

- Build a scalable ETL workflow
- Clean and transform raw sales transactions
- Store structured data in a relational database
- Generate business insights through SQL analysis
- Support data-driven decision-making

---

## 📊 Dataset

- **Source:** Kaggle - Sales Forecasting Dataset
- **Records:** 9,800 transactions
- **Time Range:** 2015–2018
- **Categories:** Office Supplies, Furniture, Technology

### Main Features

| Feature | Description |
|----------|-------------|
| `order_date` | Date of purchase |
| `customer_name` | Customer identifier |
| `product_name` | Purchased product |
| `category` | Product category |
| `sales` | Revenue generated |
| `region` | Sales region |
| `ship_mode` | Shipping method |

---

## 🛠️ Technologies Used

- **Python 3.9+**
- **Pandas** for data transformation
- **SQLite** as a relational database
- **SQL** for analytical queries
- **Matplotlib** & **Seaborn** for visualizations
- **Jupyter Notebook**

---

## 🏗️ Pipeline Architecture

```text
Extract → Transform → Load
   ↓           ↓         ↓
 CSV Files   Clean    SQLite
             Enrich   Database
           Aggregate
```

### ETL Process

#### 1. Extract
- Load raw CSV sales data
- Validate file structure

#### 2. Transform
- Handle missing values
- Clean inconsistent data
- Feature engineering:
  - Year
  - Month
  - Weekday
- Aggregate business metrics

#### 3. Load
- Store cleaned data into SQLite database
- Create normalized tables
- Enable SQL-based analytics

---

## 📈 Key Business Insights

| Metric | Value |
|--------|-------|
| **Total Sales** | $2,261,536.78 |
| **Top Region** | West ($744,293.55) |
| **Best Customer** | Sean Miller ($25,043) |
| **Best Product** | Canon imageCLASS 2200 ($61,599.82) |
| **Peak Sales Month** | November 2018 ($117,938.16) |

### Sales by Region

| Region | Sales | Orders |
|--------|--------|---------|
| West | $744,293.55 | 1,562 |
| East | $606,351.14 | 1,372 |
| Central | $514,251.47 | 1,177 |
| South | $396,640.62 | 811 |

### Category Performance

| Category | Units Sold |
|-----------|------------|
| Office Supplies | 5,909 |
| Furniture | 2,078 |
| Technology | 1,813 |

---

## 🗄️ Database Schema

```text
┌─────────────┐       ┌─────────────┐       ┌─────────────┐
│ customers   │       │ orders      │       │ products    │
├─────────────┤       ├─────────────┤       ├─────────────┤
│ customer_id │──────▶│ customer_id │       │ product_id  │◀────┐
│ name        │       │ product_id  │──────▶│ category    │     │
│ segment     │       │ order_id    │       │ sub_category│     │
│ country     │       │ order_date  │       │ product_name│     │
│ city        │       │ ship_date   │       └─────────────┘     │
│ state       │       │ ship_mode   │                             │
│ postal_code │       │ sales       │                             │
│ region      │       │ revenue     │                             │
└─────────────┘       │ year        │                             │
                      │ month       │                             │
                      │ weekday     │                             │
                      └─────────────┘                             │
                                                                  │
                         ─────────────────────────────────────────┘
                                  Foreign Keys
```

---

## 📂 Project Structure

```text
sales-data-pipeline/
│
├── data/
│   ├── raw/
│   │   └── sales_train.csv
│   │
│   └── processed/
│       └── sales_data_clean.csv
│
├── notebooks/
│   └── sales_pipeline.ipynb
│
├── src/
│   ├── extract.py
│   ├── transform.py
│   ├── load.py
│   ├── sql_queries.py
│   └── utils.py
│
├── database/
│   └── sales_pipeline.db
│
├── images/
│   ├── sales_by_region.png
│   ├── monthly_sales_trend.png
│   └── category_distribution.png
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

## 🚀 How to Run

### 1. Clone the repository

```bash
git clone https://github.com/tomaswoldryk/sales-data-pipeline.git
cd sales-data-pipeline
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Run the ETL notebook

```bash
jupyter notebook notebooks/sales_pipeline.ipynb
```

---

## 💻 Example SQL Query

### Top Customers by Sales

```python
import sqlite3
import pandas as pd

conn = sqlite3.connect(
    "database/sales_pipeline.db"
)

query = """
SELECT
    c.customer_name,
    SUM(o.sales) AS total_sales
FROM orders o
JOIN customers c
    ON o.customer_id = c.customer_id
GROUP BY c.customer_name
ORDER BY total_sales DESC
LIMIT 10;
"""

df = pd.read_sql_query(
    query,
    conn
)

print(df)
```

---

## 📊 Sample SQL Queries

### Total Sales by Region

```sql
SELECT
    c.region,
    ROUND(SUM(o.sales), 2) AS total_sales
FROM orders o
JOIN customers c
    ON o.customer_id = c.customer_id
GROUP BY c.region
ORDER BY total_sales DESC;
```

### Monthly Sales Trend

```sql
SELECT
    year,
    month,
    ROUND(SUM(sales), 2) AS monthly_sales
FROM orders
GROUP BY year, month
ORDER BY year, month;
```

### Top 10 Products

```sql
SELECT
    p.product_name,
    p.category,
    ROUND(SUM(o.sales), 2) AS total_sales
FROM orders o
JOIN products p
    ON o.product_id = p.product_id
GROUP BY p.product_name, p.category
ORDER BY total_sales DESC
LIMIT 10;
```

---

## 📊 Visualizations

The pipeline generates the following visualizations:

- **Sales by Region** — Total sales comparison across regions
- **Monthly Sales Trend** — Revenue trend over time
- **Category Distribution** — Product category sales breakdown

---

## 📌 Business Recommendations

Based on the analysis:

1. Increase focus on the **West region**, the strongest revenue contributor.
2. Strengthen relationships with **high-value customers**.
3. Optimize inventory for **high-performing products**.
4. Prepare promotional campaigns during **peak sales months**.
5. Analyze underperforming regions for growth opportunities.

---

## 🔮 Future Improvements

- Implement **incremental ETL loading**
- Add **data quality validation checks**
- Create automated dashboards using **Power BI** or **Tableau**
- Integrate additional sources (inventory, marketing, returns)
- Build a **real-time streaming pipeline** using Kafka

---

## 👤 Author

**Tomás Gómez**

GitHub: [@tomaswoldryk](https://github.com/tomaswoldryk)