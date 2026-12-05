# Financial-Risk-Analytics
# Financial Risk Analytics

An end-to-end loan risk analytics project: raw quarterly loan files are cleaned and transformed in **Power Query**, modelled with **DAX**, and presented in a three-page **Power BI** dashboard covering portfolio health, credit risk and loan-level detail.

> **Note:** The dataset is **synthetic**. It was generated with a Python script (`generate_loan_data.py`) to practise a realistic ETL and reporting workflow. It does not contain real customer data.

---

## Dashboard Preview

### 1. Executive Summary
High-level view of the portfolio: total loans, bad loan rate, average credit score, portfolio value and recovery rate, with loan type, region and quarterly breakdowns.

![Executive Summary](Finance%20Risk%20Analytics%20-%20Executive%20Summary.png)

### 2. Risk Analysis
Where the risk sits: NPA and defaulted amounts, loans by risk category and status, bad loans by loan type, and bad loan rate by region.

![Risk Analysis](Finance%20Risk%20Analytics%20-%20Risk%20Analysis.png)

### 3. Loan Details
Loan-level table with customer, loan type, region, amount, interest rate, credit score, risk category and status, plus a Top 5 high-risk loans list.

![Loan Details](Finance%20Risk%20Analytics%20-%20Loan%20Details.png)

---

## Tools Used

| Area | Tool |
|---|---|
| ETL / data cleaning | Power Query (Power BI) |
| Data modelling and measures | DAX |
| Visualisation | Power BI Desktop |
| Sample data generation | Python |
| Version control | Git and GitHub |

---

## Dataset

Three quarterly CSV files (`Loan_Data_Q1.csv`, `Q2`, `Q3`) with 400 loans each, **1,200 loans in total**.

| Column | Description |
|---|---|
| Loan_ID | Unique loan identifier |
| Customer_Name | Borrower name |
| Loan_Type | Personal, Home, Auto, Business, Education |
| Region | North, South, East, West |
| Loan_Amount | Sanctioned amount |
| Interest_Rate | Annual interest rate (%) |
| Credit_Score | Borrower credit score (300 to 900) |
| Tenure_Months | Loan tenure in months |
| Issue_Date | Date the loan was issued (dd-mm-yyyy) |
| Status | Active, Closed, Defaulted, NPA |

The files were generated with deliberate data-quality problems so the cleaning steps had real work to do.

---

## ETL: Data Cleaning in Power Query

1. **Combined** the three quarterly files from a folder into a single table.
2. **Removed** the helper `Source.Name` column.
3. **Cleaned interest rates:** stripped the `%` sign from mixed values (`16.41%` and `9.46`), converted to decimal, and corrected values that were scaled to a fraction by the conversion (for example `0.1641` back to `16.41`).
4. **Fixed dates** with *Change Type Using Locale* (English, India) so day and month parse correctly.
5. **Standardised text** (name, loan type, region) with Trim, Clean and Capitalize Each Word.
6. **Removed duplicates** on `Loan_ID`.
7. **Handled missing values** in loan amount, interest rate and credit score by filling with the column average.
8. **Set data types** for all columns.

### Calculated columns

| Column | Purpose |
|---|---|
| Quarter, Month_Name, Month_Number, Year | Time analysis |
| Loan_Age_Days | Age of each loan |
| Risk_Category | Low, Medium, High or Very High based on credit score (750+, 650+, 550+, below 550) |
| Risk_Score | Numeric rank (1 to 4) used for sorting |
| Is_Bad_Loan | "Yes" for Defaulted or NPA loans |
| Loan_Amount_In_Lakhs | Amount scaled for readability |
| EMI | Monthly instalment from amount, rate and tenure |

---

## DAX Measures

```
Total Loans = COUNTROWS(Loans)
Total Portfolio = SUM(Loans[Loan_Amount])
Avg Credit Score = ROUND(AVERAGE(Loans[Credit_Score]), 0)
Bad Loan Count = CALCULATE([Total Loans], Loans[Is_Bad_Loan] = "Yes")
Bad Loan Rate % = ROUND(DIVIDE([Bad Loan Count], [Total Loans], 0) * 100, 2)
NPA Amount = COALESCE(CALCULATE(SUM(Loans[Loan_Amount]), Loans[Status] = "NPA"), 0)
Defaulted Amount = COALESCE(CALCULATE(SUM(Loans[Loan_Amount]), Loans[Status] = "Defaulted"), 0)
Recovery Rate % = ROUND(DIVIDE(CALCULATE([Total Loans], Loans[Status] = "Closed"), [Total Loans], 0) * 100, 2)
```

*Recovery Rate % in this project is defined as the share of loans that have been fully closed.*

---

## Key Findings

- The portfolio holds **1,200 loans worth about 2.27 billion**, with an average credit score of **659**.
- **179 loans (14.92%)** are bad loans: 107 Defaulted and 72 NPA.
- Bad loans amount to about **145.78M in NPA** and **163.06M in defaulted** balances.
- **Personal loans** have the highest number of bad loans, ahead of Auto, Home, Education and Business.
- **West** has the highest bad loan rate by region (about 17.2%), while North has the lowest (about 13.8%).
- Roughly **54.5% of loans are Active** and **30.6% are Closed**.
- Most loans fall in the **Medium** and **High** risk categories, with a smaller group in the Very High category.

---

## Project Structure

```
Financial-Risk-Analytics/
├── Data/                              # Quarterly loan CSV files
├── Images/                            # Dashboard screenshots
├── Financial-Risk-Analytics.pbix      # Power BI report
├── generate_loan_data.py              # Script that generates the sample data
└── README.md
```

## How to Open

1. Download the repository.
2. Open `Financial-Risk-Analytics.pbix` in **Power BI Desktop**.
3. If prompted, point the data source to the `Data/` folder and refresh.

---

## Author
**Arvind Kumar**
GitHub: [arvkumar-29](https://github.com/arvkumar-29)

**Anshika Mishra**
GitHub: [Anshika404err](https://github.com/Anshika404err)
LinkedIn: _add your LinkedIn link here_
