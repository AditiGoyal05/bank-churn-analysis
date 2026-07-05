# Credit Card Customer Churn Analysis

Analyzing 10,127 bank customers to identify churn drivers and quantify revenue at risk, using SQL (window functions, CTEs) and Python (pandas).

## Problem Statement

Banks lose significant revenue when credit card customers close their accounts (attrition). This project analyzes a real-world credit card customer dataset to:
- Understand how churned ("Attrited") vs. retained ("Existing") customers differ in spending behavior
- Rank customers by transaction value to identify high-value churners
- Build a financial model estimating annual Customer Lifetime Value (CLV) and total revenue at risk from churn
- Clean and prepare the dataset for further predictive modeling

## Dataset

- **Source:** [BankChurners dataset](https://www.kaggle.com/datasets/sakshigoyal7/credit-card-customers) (Kaggle)
- **Size:** 10,127 rows × 23 columns
- **Target variable:** `Attrition_Flag` (Existing Customer / Attrited Customer)
- **Key features:** Customer demographics (age, income, education), account details (credit limit, revolving balance), and transaction behavior (transaction amount, transaction count, utilization ratio)

## Methodology

**1. Data Loading & Inspection**
Loaded the CSV with pandas, verified shape and data types before any transformation.

**2. SQL Analysis (SQLite via sqlite3)**
Loaded the DataFrame into an in-memory SQLite database to practice and demonstrate SQL analysis skills:
- Sorted and ranked customers by transaction amount
- Used `GROUP BY` to compare average spend and revolving balance between existing vs. attrited customers
- Used window functions (`RANK() OVER PARTITION BY`, `SUM() OVER`, `AVG() OVER`) to build a per-segment leaderboard of top spenders
- Built a 3-step CTE pipeline (`WITH ... AS`) to:
  1. Calculate an `annual_clv` estimate per customer (transaction-based merchant fee + revolving balance interest)
  2. Tag customers as `Active` or `At-Risk` based on churn status
  3. Aggregate into a summary table showing total dollar value at risk from churned customers

**3. Data Cleaning (Python / pandas)**
- Removed two leaked "Naive Bayes Classifier" columns (these were themselves model outputs, not real features, and would cause data leakage in any predictive model)
- Checked and handled nulls
- Encoded the target variable as a binary `Churn` column
- Checked class imbalance (churned customers are a minority class — important for future modeling)

## Key Insights

- Churned ("Attrited") customers have measurably lower average transaction amounts than retained customers, confirming that a spending drop is a strong churn indicator
- Window functions revealed the top spenders within each customer segment — useful for prioritizing retention outreach on high-value at-risk accounts
- The CLV model translates behavioral data into a boardroom-ready dollar figure, framing churn as a quantifiable revenue problem rather than just a count of lost customers

## Tech Stack

- **Python:** pandas, numpy
- **SQL:** SQLite (via Python's built-in `sqlite3`), CTEs, window functions
- **Environment:** Jupyter Notebook

## Repository Structure

```
bank-churn-analysis/
├── data/
│   └── BankChurners.csv         # Raw dataset (10,127 rows)
├── notebook/
│   └── Bank_Churn_Analysis.ipynb # Full analysis: SQL + pandas
├── README.md
└── requirements.txt
```

## How to Run

```bash
git clone https://github.com/AditiGoyal05/bank-churn-analysis.git
cd bank-churn-analysis
pip install -r requirements.txt
jupyter notebook notebook/Bank_Churn_Analysis.ipynb
```

## Next Steps

- Build a predictive churn model (logistic regression / random forest) using the cleaned features
- Visualize churn drivers with charts (age, utilization ratio, inactivity months vs. churn rate)
- Deploy findings as an interactive dashboard

## Author

**Aditi Goyal**
IIM Student
[LinkedIn](https://www.linkedin.com/in/aditigoyal05) · [GitHub](https://github.com/AditiGoyal05)

*This is Project 1 of an ongoing portfolio — more projects will be added to this GitHub profile over time.*
