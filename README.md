# Customer Churn Analysis

End-to-end customer churn analysis of 1,000 customers using **Python, pandas and SQLite**. Cleaned and merged customer, subscription and support data; measured churn, retention and revenue at risk; and performed exploratory data analysis (EDA) with **Matplotlib** and **Seaborn**.

## Objective

To find out how many customers are cancelling, which groups cancel the most, and how much monthly revenue is affected.

## Tools used

- Python (pandas, NumPy)
- SQLite
- Matplotlib and Seaborn
- Jupyter Notebook

## Dataset

| Table | Main fields |
|---|---|
| Customer | name, country, state, gender, date of birth |
| Subscription | start, renewal and cancellation dates, plan, contract, monthly charges, CLTV, churn score |
| Support | complaint date, escalation, CSAT score |

## Process

1. Loaded the three Excel sheets into a SQLite database
2. Standardized names and gender labels, converted dates and filled missing countries using the state
3. Removed unused columns and kept the latest support record per customer, with a complaint count
4. Created a churn flag and joined the three tables
5. Calculated metrics and visualized churn patterns

## Data quality checks

- Found that joining the raw support data produced 1,157 rows for 1,000 customers, because some customers had more than one complaint
- Counted each customer's complaints, then kept only their latest support record
- Confirmed the final dataset has 1,000 rows, matching the 1,000 unique customers, so no customer is counted twice
- Checked that no country values were missing after filling them using the state

## Key findings

| Metric | Value |
|---|---|
| Churn rate | 27.8% |
| Retention rate | 72.2% |
| Average monthly charge | 15.21 |

- Premium has the highest churn (29.7%), followed by Basic (28.4%) and Standard (25.3%)
- Standard plans on two-year contracts have the highest churn of any plan and contract combination (38.9%)
- Premium accounts for the most monthly revenue lost to churn

## How to run

1. Install the requirements:
   ```bash
   pip install -r requirements.txt
   ```
2. Put `customer_churn_data_unclean.xlsx` in the notebook's folder (not included in this repository)
3. Start the notebook:
   ```bash
   jupyter notebook krish_project.ipynb
   ```

## Limitation

Tenure for active customers is counted up to the day the notebook is run, so tenure results should be read with caution.
