# Customer Churn Analysis | Python, Pandas & SQLite

## Project Overview

An end-to-end customer churn analysis project involving 1,000 customers. The objective was to analyze customer behaviour, identify churn patterns, measure customer retention, and quantify monthly revenue at risk.

Using Python, Pandas, NumPy, and SQLite, I cleaned, transformed, and integrated customer, subscription, and support datasets. I then performed exploratory data analysis (EDA) using Matplotlib and Seaborn to identify trends and patterns across different customer segments.

## Technologies Used

- **Python** – Data processing and analysis
- **Pandas** – Data cleaning, transformation, and aggregation
- **NumPy** – Numerical operations and conditional logic
- **SQLite** – Database creation, data storage, and querying
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical data visualization
- **Jupyter Notebook** – Development environment

## Dataset Overview

The project uses three related datasets containing information about 1,000 customers.

| Dataset | Description |
|---|---|
| Customer | Customer demographics, location, and registration details |
| Subscription | Subscription plans, contract types, monthly charges, CLTV, and churn scores |
| Support | Customer complaints, escalations, and satisfaction scores |

## Project Workflow

### 1. Database Creation and Data Integration
- Imported multiple Excel sheets using Pandas.
- Created an SQLite database using Python's `sqlite3` module.
- Stored individual Excel sheets as separate database tables.
- Retrieved database tables into Pandas DataFrames for analysis.

### 2. Data Cleaning and Preparation
- Standardized customer names and gender categories.
- Converted date columns into appropriate datetime formats.
- Handled missing country values using available state information.
- Removed unnecessary columns.
- Identified and handled duplicate customer records.
- Aggregated customer complaint information.
- Calculated customer tenure and created a churn flag.

### 3. Data Merging and Validation
- Merged customer, subscription, and support datasets using customer IDs.
- Investigated duplicate records caused by one-to-many relationships in support data.
- Preserved relevant complaint information while handling duplicate customer records.
- Validated the final dataset to ensure 1,000 rows and 1,000 unique customers.

### 4. Exploratory Data Analysis (EDA)

Performed exploratory analysis to understand customer churn and retention patterns across multiple dimensions:

- Overall churn and retention rates.
- Churn by subscription plan.
- Churn by contract type.
- Churn by country.
- Churn by customer tenure.
- Churn by subscription plan and contract combinations.
- Monthly revenue at risk by subscription plan.
- Customer churn risk segmentation.

## Key Business Findings

| Metric | Result |
|---|---:|
| Total Customers | 1,000 |
| Churned Customers | 278 |
| Active Customers | 722 |
| Churn Rate | 27.8% |
| Retention Rate | 72.2% |
| Average Monthly Charge | 15.21 |
| Monthly Revenue at Risk | 4,375.39 |

### Key Observations

- The overall customer churn rate was 27.8%, while the retention rate was 72.2%.
- Premium subscriptions recorded the highest churn rate among the three subscription plans.
- Standard subscriptions with two-year contracts recorded the highest churn rate among the analyzed plan and contract combinations.
- Premium subscriptions contributed the highest monthly revenue at risk.
- Customer tenure and subscription characteristics provided additional insights into customer retention patterns.

## Visualizations

Used Matplotlib and Seaborn to create visualizations highlighting:

- Customer churn distribution.
- Churn rate by subscription plan.
- Churn rate by country.
- Customer churn by tenure.
- Churn across subscription plan and contract combinations.
- Monthly revenue at risk by subscription plan.

## Business Recommendations

Based on the analysis:

- Investigate the factors contributing to higher churn among Premium subscribers.
- Review customer retention strategies for Standard customers with two-year contracts.
- Prioritize retention efforts for customer segments contributing the highest revenue at risk.
- Use customer segmentation and churn risk indicators to support targeted retention initiatives.

## Project Structure

```text
Customer_Churn_Analysis/
│
├── krish_project.ipynb
├── README.md
└── LICENSE
```

## How to Run

1. Clone the repository:

```bash
git clone https://github.com/krish99-tech/Customer_Churn_Analysis.git
```

2. Navigate to the project directory:

```bash
cd Customer_Churn_Analysis
```

3. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn openpyxl
```

4. Place the source Excel dataset in the project directory.

5. Open the Jupyter Notebook:

```bash
jupyter notebook krish_project.ipynb
```

6. Execute the notebook cells sequentially.

## Limitations

- The original Excel dataset is not included in the repository.
- Customer tenure for active subscriptions is calculated using the execution date.
- The analysis identifies patterns and associations but does not establish causal relationships.

## Author

**Krish Shevkani**

GitHub: [krish99-tech](https://github.com/krish99-tech)
