# Loan Application Data Analysis

An exploratory data analysis (EDA) of 2,000 loan applications using Python. The project loads the raw data, checks its quality, cleans it, visualises the main patterns and summarises the findings. It was done as part of an IBM project.

## Dataset

File: `Sudeep_Sardar.xlsx` (2,000 rows × 9 columns)

| Column | Description |
|---|---|
| Application_ID | Unique ID of the loan application |
| Application_Month | Month the application was made |
| Loan_Status | Approved / Rejected |
| Branch_Zone | Branch zone (East / North) |
| Employment_Type | Self-employed / Student |
| Tenure_Months | Loan tenure in months |
| Interest_Rate | Interest rate (%) |
| Applicant_Age | Age of the applicant |
| Loan_Amount | Loan amount |

## Project Workflow

1. **Setup:** import pandas, numpy, matplotlib and seaborn.
2. **Data loading:** read the Excel file and check its shape.
3. **Data understanding:** `info()`, `describe()`, value counts, missing values and duplicates.
4. **Data cleaning**
   - Numeric columns: missing values filled with the **median**.
   - Text columns: missing values filled with the **mode**.
   - 100 duplicate rows removed (2,000 → 1,900 rows).
5. **Exploratory analysis (charts)**
   - Total loan amount by month (line chart)
   - Tenure vs loan amount (scatter plot)
   - Tenure by branch zone (strip plot)
   - Interest rate by employment type (box plot)
6. **Summary statistics:** grouped statistics and correlation.
7. **Key findings:** printed at the end of the script.

## Data Quality Summary

| Issue | Count |
|---|---|
| Missing Loan_Status | 201 |
| Missing Branch_Zone | 194 |
| Missing Tenure_Months | 197 |
| Missing Interest_Rate | 199 |
| Missing Loan_Amount | 203 |
| Duplicate rows | 100 |

## Key Findings

- **Seasonality:** loan volume is highest in January (~378.5M) and September (~375.3M), and lowest in June (~288.6M) and March (~295.3M).
- **Tenure vs loan amount:** the correlation is **0.022**, so there is almost no relationship.
- **Branch zones:** East and North have similar tenures (mean 93.6 vs 95.6 months, same median of 92).
- **Employment type:** Self-employed and Student applicants get nearly the same interest rate (mean 12.56% vs 12.46%).

## Charts

![Monthly trend](images/monthly_loan_trend.png)
![Tenure vs loan amount](images/tenure_vs_loan_amount.png)
![Tenure by zone](images/tenure_by_branch_zone.png)
![Interest rate by employment](images/interest_rate_by_employment.png)

## How to Run

```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
pip install -r requirements.txt
python
