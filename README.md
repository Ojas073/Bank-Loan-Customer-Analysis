# 🏦 Bank Loan Customer Portfolio & Credit Risk Analysis

An end-to-end **Banking & Credit Risk Analytics** project analyzing **10,000 customer loan records** totaling **₹8.45 Billion** in funded loans. Built using **Microsoft Excel**, **MySQL**, and **Power BI** to evaluate disbursement drivers, credit-grade default escalation, revolving credit exposure, and payment mode risk.

![Bank Loan Customer Portfolio Dashboard](dashboard_preview.png)

---

## 📊 Executive KPIs Overview

| Metric | Value | Portfolio Context |
| :--- | :--- | :--- |
| **Total Customers** | **10,000** | 100% active & historical loan portfolio |
| **Total Funded Amount** | **₹8.45 Bn** | Average loan size of **₹8.45 Lakhs** per borrower |
| **Total Revolving Balance** | **₹2.90 Bn** | Average revolving balance of **₹2.90 Lakhs** |
| **Avg Last Payment** | **₹51.58 K** | **₹5.54 Bn** total cumulative collections |
| **Overall Default Rate** | **13.93%** | **1,393 Charged-Off** loans across Grades A–G |

---

## 💡 Key Business & Risk Insights

1. **Core Lending Driver:** **Debt Consolidation** is the #1 loan purpose, generating **₹2.52 Bn (29.8% share)** of total funded loans, followed by Home Improvement (₹1.5 Bn) and Small Business (₹1.5 Bn).
2. **Credit Grade Risk Escalation:** Default rates climb sharply as credit grade worsens—rising from **3.93% in Grade A** to **44.07% in Grade G**, validating risk-based interest pricing.
3. **Peak Revolving Exposure:** Mid-tier borrowers in **Grade C (₹694M)** and **Grade B (₹623M)** carry the highest revolving credit balances across the portfolio.
4. **Payment Mode Default Spike:** Borrowers paying via **Cheque** (7.89% of customers) default at **20.4%**, significantly higher than **Auto-Debit (12.8%)** and **UPI (27.76% customer share)**.
5. **Regional Concentration:** **Maharashtra (₹2.06 Bn)** leads state-wise loan disbursement, nearly double second-ranked **Karnataka (₹1.09 Bn)** and **Gujarat (₹1.03 Bn)**.

---

## 📈 Dashboard Visual Breakdown

* **Dynamic Slicers:** Interactive filtering by `grade` (A–G), `payment_mode`, and `loan_status`.
* **Funded Amount by Purpose:** Horizontal bar chart highlighting Debt Consolidation as the primary growth driver.
* **Revolving Balance & Default Rate % by Grade:** Combo chart mapping revolving exposure (bars) against default escalation (trend line) across Grades A–G.
* **Customers by Payment Mode:** Donut chart displaying borrower distribution across Auto-Debit (36%), UPI (27.76%), Net Banking (17.95%), Debit Card (10.4%), and Cheque (7.89%).
* **Top 8 States by Funded Amount:** Column chart tracking top-performing states from Maharashtra (₹2.06 Bn) to West Bengal (₹0.41 Bn).

---

## 🧮 DAX Measures Implemented

```dax
Total Customers = COUNT(bank_loan_data[loan_id])

Total Funded Amount = SUM(bank_loan_data[funded_amnt])

Total Revolving Balance = SUM(bank_loan_data[revol_bal])

Avg Last Payment = AVERAGE(bank_loan_data[last_pymnt_amnt])

Default Rate % = 
DIVIDE(
    CALCULATE(COUNT(bank_loan_data[loan_id]), bank_loan_data[loan_status] = "Charged Off"),
    COUNT(bank_loan_data[loan_id]),
    0
)
```

---

## 🛠️ Tools & Tech Stack

* **Microsoft Excel:** Data cleaning, formatting, missing-value verification, and exploratory pivot checks.
* **MySQL:** Relational database setup, SQL aggregation queries, and KPI validation.
* **Microsoft Power BI:** Custom dark-mode UI design, DAX modeling, drill-down visuals, and conditional formatting.

---

## 📁 Repository Structure

```text
├── Bank_Loan_Customer_Analysis.pbix     # Interactive Power BI Dashboard
├── Bank_Loan_Customers_Analysis.xlsx    # Cleaned & Analyzed Excel Workbook
├── bank_loan_data.csv                   # Dataset (10,000 Customer Records)
├── dashboard_preview.png                # Full-Screen Dashboard Screenshot
└── README.md                            # Project Documentation
```

---

## 👤 Author

**Ojas Vaishampayan**  
Data Analyst | SQL • Excel • Power BI • Python
