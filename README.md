# Customer Churn Analysis

End-to-end customer churn analysis of 1,000 customers using **Python, pandas and SQLite**. Cleaned and merged customer, subscription and support data; measured churn, retention and revenue at risk; and performed exploratory data analysis (EDA) with **Matplotlib** and **Seaborn** to visualize churn patterns by plan, contract type, country and risk level.

## What it does

- Loads an Excel workbook (3 sheets) into a SQLite database
- Cleans the data: names, dates, gender labels, missing countries and duplicate support records
- Joins the three tables into one row per customer
- Calculates churn and retention rate, revenue at risk, complaints and escalations
- Visualizes churn by plan, contract, country, subscription type, risk level and tenure

## Results (1,000 customers)

| Metric | Value |
|---|---|
| Churn rate | 27.8% |
| Retention rate | 72.2% |

| Plan | Churn rate |
|---|---|
| Premium | 29.7% |
| Basic | 28.4% |
| Standard | 25.3% |

Premium accounts for the most monthly revenue lost to churn.

## How to run

1. Install the requirements:
   ```bash
   pip install -r requirements.txt
   ```
2. Put `customer_churn_data_unclean.xlsx` in the same folder as the notebook (not included in this repository).
3. Start the notebook:
   ```bash
   jupyter notebook krish_project.ipynb
   ```

## Limitation

Tenure for active customers is counted up to the day the notebook is run, so tenure figures change over time and churn by tenure should be read with caution.
