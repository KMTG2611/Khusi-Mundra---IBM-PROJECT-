# Khusi-Mundra---IBM-PROJECT-
# Loan Approval EDA & Logistic Regression (Colab Notebook)

An exploratory data analysis (EDA) and visualization notebook built in Google Colab using `khusi_logistic_regression.xlsx` to inspect applicant attributes and model loan approval patterns[cite: 1].

## Dataset Overview
The initial dataset loaded in the notebook contains **2,000 rows and 9 columns** (and **1,984 rows** after deduplication in the cleaning step)[cite: 1]:

| Column | Non-Null (Initial) | Dtype | Notes |
| :--- | :---: | :--- | :--- |
| `applicant_id` | 2000 | `object` | Applicant identifier |
| `age` | 2000 | `int64` | Applicant age |
| `annual_income_lakh` | 1919 | `float64` | Annual income (in lakhs) |
| `credit_score` | 2000 | `float64` | Filtered to `300–900` in plots |
| `loan_amount_lakh` | 2000 | `float64` | Requested loan amount (in lakhs) |
| `employment_years` | 2000 | `int64` | Years of employment |
| `existing_loans` | 1913 | `float64` | Count of existing loans |
| `employment_type` | 1936 | `object` | Normalized to title case (`Missing` for nulls) |
| `approved` | 2000 | `object` | Target label (mapped to `approved_num` via `yes` -> `1`) |[cite: 1]

## What the Notebook Does
* **Data Loading & Inspection:** Reads `/content/khusi_logistic_regression.xlsx` and prints initial shape and `df.info()`[cite: 1].
* **Data Cleaning:** Standardizes column names (lowercase, snake_case), drops duplicate rows, and normalizes blank/null-like string tokens to `NaN`[cite: 1].
* **Exploratory & Logistic Visualizations:**
  * Approval rate bar chart by `employment_type`[cite: 1].
  * Boxplot of `credit_score` (300–900) by `approved` status[cite: 1].
  * Logistic regression curve (`sns.regplot(..., logistic=True)`) for `credit_score` vs. `approved_num`[cite: 1].
  * Violin plot of `annual_income_lakh` by `approved` status[cite: 1].
  * Logistic regression curve for `loan_amount_lakh` vs. `approved_num`[cite: 1].
  * Correlation heatmap for numeric columns[cite: 1].

## Tech Stack
* Python 3 (Google Colab)
* `pandas`, `numpy`
* `matplotlib`, `seaborn`
* `scikit-learn` (`LinearRegression` imported)[cite: 1]

## Notes & Caveats (From Current Draft)
* **Unused import:** `LinearRegression` is imported at the top, while logistic curves are currently drawn via `seaborn.regplot(..., logistic=True)`[cite: 1].
* **Placeholder filter:** `numeric_cols = ["x_col", "y_col"]` does not match the dataset's column names, so no rows are dropped by that check[cite: 1].
* **Sheet & path assumptions:** The later cell reloads `khusi_logistic_regression.xlsx` with `sheet_name="Data"` using a relative path (unlike `/content/...` in the earlier cell)[cite: 1].
* **Truncation:** The provided notebook JSON ends mid-cell, so any trailing modeling/evaluation cells were not included in the description[cite: 1].
