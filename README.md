# Retail Revenue & Customer Intelligence — End-to-End SQL Analysis

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-Business%20Analysis-1B365D?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-15803D?style=for-the-badge)

An end-to-end **PostgreSQL** business analytics project that transforms two years of raw retail transaction data (`2022–2023`) into **profitability insights, revenue-leakage audits, customer loyalty segmentation, demographic analysis, and operational shift planning**.

---

## Executive KPI Snapshot

| Metric | Value | Notes |
| :--- | :---: | :--- |
| **Clean Transactions** | **1,997** | 2,000 raw records → 3 `NULL` rows removed |
| **Total Revenue** | **911,720.00** | Across Electronics, Clothing, and Beauty |
| **Net Profit** | **721,957.30** | **79.19%** overall net profit margin |
| **Unique Customers** | **155** | Ages 18–64 with repeat-purchase behavior |
| **Below-Cost Orders Flagged** | **70** | **-1,713.05** direct margin leakage detected |

---

## Project Workflow

```mermaid
flowchart LR
    A[Raw Excel / CSV Data<br/>2,000 Rows] --> B[PostgreSQL Schema<br/>PRIMARY KEY & Types]
    B --> C[Data Cleaning<br/>Remove NULLs & Fix M/F]
    C --> D[17 Business Queries<br/>Core + Extended BI]
    D --> E[Executive Report &<br/>LinkedIn Slide Deck]
```

---


## Key Business Insights

### 1. Revenue vs. Profitability by Category
<img width="2070" height="1294" alt="6" src="https://github.com/user-attachments/assets/303002dd-6600-4687-97eb-5a93853fc79e" />

* **Electronics** leads gross revenue (**313,810** across 684 orders), but higher COGS gives it the lowest margin (**78.60%**).
* **Clothing** delivers slightly higher net profit (**246,679.50**), highest order volume (**701**), largest average basket size (**2.55 units**), and broadest customer reach (**149** unique buyers).
* **Beauty** leads in profit margin (**79.71%**) and Average Order Value (**468.69**).

### 2. Revenue Leakage Audit (Below-Cost Sales)
<img width="1912" height="1110" alt="5" src="https://github.com/user-attachments/assets/a12d4685-6265-47f9-96b1-afac2547505e" />

* Auditing `WHERE total_sale < cogs` flagged **70 transactions (3.5% of orders)** sold below cost, resulting in **-1,713.05** in direct losses across Electronics (`-693.30`), Clothing (`-691.00`), and Beauty (`-328.75`).

### 3. Year-over-Year Growth & Seasonality
<img width="2129" height="1200" alt="4" src="https://github.com/user-attachments/assets/03de1d3d-7e5d-47d4-9f38-6f8105123fd8" />

* From **2022 to 2023**, total orders rose **+4.6%** (`976 → 1,021`), revenue grew **+1.3%**, and net profit grew **+2.3%**—while Average Order Value dipped **-3.1%** (`463.96 → 449.46`).
* **December** ranked as the #1 best-selling month in both years (**72,880** in Dec 2022; **69,145** in Dec 2023).

### 4. Customer Demographics & VIP Loyalty Concentration
<img width="2010" height="1263" alt="slide_chart_age" src="https://github.com/user-attachments/assets/3d970c2f-b58c-4f92-b17f-3c817d31b6c0" />

<img width="1890" height="1199" alt="slide_chart_loyalty" src="https://github.com/user-attachments/assets/6df4c74e-9ada-4693-912b-95bed06ac29e" />

* **VIP Concentration:** Just **12 VIP customers** (20+ orders, 7.7% of the base) generate **24.8% of total revenue (226,270)**, averaging **18,855.83** per customer (**6.5x** the spend of Occasional buyers).
* **Age Segments:** Customers aged **36+** generate **59.5%** of total revenue, while **18–25 Young Adults** post the highest Average Order Value (**502.86**).

### 5. Operational Timing (Shifts & Weekends)
<img width="1830" height="1170" alt="1" src="https://github.com/user-attachments/assets/47de5281-a52a-4dce-9c69-5954d6affabf" />

* **Evening Shift (6 PM+)** accounts for **53.2% of all orders (1,062)**, nearly double Morning (`558`) and almost triple Afternoon (`377`).
* **Weekend shoppers** spend **6.1% more per order** (`475.36` AOV vs. `448.05` on weekdays), generating **32.4%** of total revenue in just 2 days.

---

## Strategic Business Recommendations

| Focus Area | Actionable Recommendation |
| :--- | :--- |
| **Pricing & Margin Control** | Audit the 70 loss-making transactions and enforce automated minimum-margin guardrails at checkout. |
| **VIP Retention Program** | Launch a dedicated VIP loyalty tier for the top 12 buyers and targeted incentives to convert 77 Regular shoppers into VIPs. |
| **AOV Recovery** | Counter the 2023 AOV dip (`-3.1%`) with cross-category bundles (Beauty + Clothing) and weekend-exclusive promotions. |
| **Workforce & Inventory** | Concentrate checkout staffing during the Evening rush (`53.2%` of orders) and build inventory ahead of December holiday spikes. |

---

## Repository Structure

```text
Retail-Revenue-Customer-Intelligence-SQL/
├── README.md
├── .gitignore
├── data/
│   └── Retail_Sales_Analysis.xlsx
├── sql/
│   └── retail_revenue_customer_intelligence.sql
├── reports/
│   └── Retail_Revenue_and_Customer_Intelligence_SQL_Project_Report.docx
├── presentation/
│   └── Retail_Revenue_and_Customer_Intelligence_LinkedIn_Deck.pptx
└── images/
    ├── slide_chart_category.png
    ├── slide_chart_loss.png
    ├── slide_chart_yoy.png
    ├── slide_chart_age.png
    ├── slide_chart_loyalty.png
    └── slide_chart_shifts.png
```


---

## Author & Contact

**Anurag Kumar Poddar** — *Data Analyst*  
SQL · PostgreSQL · Python · Power BI · Advanced Excel

* **GitHub:** [anuragkumarpoddar-ui](https://github.com/anuragkumarpoddar-ui)
* **Email:** anuragkumarpoddar@gmail.com
* **Phone:** +91 9748748405
