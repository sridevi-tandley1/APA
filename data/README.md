# Practice datasets

All files in this folder are **synthetic teaching data** generated with fixed random seeds. None describe real customers.

| File | Used by | How it is made | Columns |
|---|---|---|---|
| `loan_applications.csv` | Level 1 fairness lab | `make_lab_data.py` (seed 41). Approvals depend on income and on `pin_band`, and `pin_band` is correlated with gender, so it acts as a proxy. | applicant_id, gender, is_female, age, income, credit_score, pin_band, approved |
| `claims_data.csv` | Level 2 lab, Part 3 (Poisson / negative-binomial GLM) | `make_lab_data.py`. Counts are drawn overdispersed on purpose. | age, income, policy_type, claims |
| `customer_churn.csv` | Level 2 lab, Part 4 (Kaplan–Meier, Cox) | `make_lab_data.py`. `churned` = 0 marks a censored (still active) customer. | age, engagement, tenure, churned |
| `retail_sales_monthly.csv` | Level 3 lab (and the Level 4 forecast API) | Written by `Module3_TimeSeries_Lab.ipynb`, Part 1: ten years of monthly sales with trend, festive season, a Diwali flag, ad spend and a 2020 lockdown dip; three months are deliberately missing. | month, sales, ad_spend, festive, diwali, lockdown |
| `energy_demand_daily.csv` | Level 3 lab, Part 10 (LSTM vs GRU) | Written by `Module3_TimeSeries_Lab.ipynb`: daily demand with weekly and annual seasonality. | date, demand_mwh, temp_c |

Re-create the first three exactly with `python make_lab_data.py`. The two time series are re-created by running the Level 3 notebook.

Real data used by the labs but **not stored here**: the IBM Telco customer-churn file (7,043 customers), fetched by the Level 5
notebook from IBM's public GitHub repository (with an offline synthetic fallback), and the UCI Online Retail II dataset linked
from the Studio hub for the capstone.
