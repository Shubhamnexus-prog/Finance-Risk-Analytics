# Finance Risk Analytics
### End-to-End Data Analytics Project | Power Query | Power BI | DAX

---

## 🚀 Live Interactive Power BI Dashboard

Explore the live Finance Risk Analytics dashboard published on Microsoft Power BI Service.

**Dashboard Pages:**
- Executive Summary
- Risk Analysis
- Loan Details

*Note: Microsoft account authentication or appropriate report permissions may be required to access the dashboard.*

---

## Dashboard Preview

### 1. Executive Summary

<img src="Images/Finance Risk Analytics - Executive Summary.png" width="600">

---

### 2. Risk Analysis

<img src="Images/Finance Risk Analytics - Risk Analysis.png" width="600">

---

### 3. Loan Details

<img src="Images/Finance Risk Analytics - Loan Details.png" width="600">

---

## Project Overview

A complete Finance Risk Analytics pipeline built from scratch — from raw quarterly CSV files to an interactive Power BI dashboard. This project simulates a real-world banking analytics use case where loan portfolio data is cleaned, transformed, analyzed, and visualized.

**Key Finding:** Bad Loan Rate = 37.5% (Project reference benchmark: below 20%)

---

## Tech Stack

| Tool | Usage |
|------|-------|
| Power Query (M Language) | ETL — Extract, Transform, Load |
| Power BI Desktop | Dashboard & Visualization |
| DAX | KPI Measures & Calculations |
| Excel / CSV | Data Source |

---

## Project Architecture

```text
Raw CSV Files (Q1, Q2, Q3)
        |
        v
Phase 1: Data Cleaning (Power Query)
        |
        v
Phase 2: Data Transformation (10 New Columns)
        |
        v
Phase 3: Analysis Preparation
        (5 Summary Tables + 22 DAX Measures)
        |
        v
Phase 4: Power BI Dashboard (3 Pages)
        |
        v
Business Insights & Decision Making
```

---

## Phase 1 — Data Cleaning

**What was done:**

- Appended 3 quarterly CSV files into one Master Table using `Folder.Files()`.
- NULL handling: Average imputation for Loan_Amount, Interest_Rate, Credit_Score.
- Interest Rate cleaning: Removed % symbol using SplitColumn and standardized decimal format.
- Date locale fix: `en-IN` format for Issue_Date.
- Text standardization: `Text.Proper()` for Customer_Name, Loan_Type, Region.
- Removed hidden spaces with `Text.Trim()` and `Text.Clean()`.

---

## Phase 2 — Data Transformation

**10 New Columns Added:**

| Column | Logic | Type |
|--------|-------|------|
| Quarter | Month-based Q1/Q2/Q3/Q4 | Text |
| Month_Name | Date.MonthName (en-IN) | Text |
| Month_Number | Date.Month | Int64 |
| Year | Date.Year | Int64 |
| Loan_Age_Days | Duration.Days from Issue_Date | Int64 |
| Risk_Category | Credit Score bands | Text |
| Is_Bad_Loan | Defaulted or NPA = Yes | Text |
| Loan_Amount_In_Lakhs | Amount / 100000 | Decimal |
| Risk_Score | Numeric 1-4 for sorting | Int64 |
| EMI | Standard EMI formula | Decimal |

### EMI Formula (M Language)

```m
each
  let
    P = [Loan_Amount],
    r = [Interest_Rate_%] / 100 / 12,
    n = [Tenure_Months],
    EMI = Number.Round(
        P * r * Number.Power(1+r, n) /
        (Number.Power(1+r, n) - 1),
        2
    )
  in EMI
```

---

## Phase 3 — Analysis Preparation

### 5 Aggregation Tables (Table.Group)

- Region_Summary
- LoanType_Summary
- Quarter_Summary
- Risk_Summary
- Status_Summary

### 22 DAX Measures (COALESCE + DIVIDE Pattern)

**1. Bad Loan Rate**

```dax
Bad_Loan_Rate_% =
ROUND(
    DIVIDE(
        [Bad_Loan_Count],
        [Total_Loans],
        0
    ) * 100,
    2
)
```

**2. NPA Amount**

```dax
NPA_Amount =
COALESCE(
    CALCULATE(
        SUM(Row_Data[Loan_Amount]),
        Row_Data[Status] = "NPA"
    ),
    0
)
```

**3. Recovery Rate**

```dax
Recovery_Rate_% =
ROUND(
    DIVIDE(
        COALESCE(
            COUNTROWS(
                FILTER(
                    Row_Data,
                    Row_Data[Status] = "Closed"
                )
            ),
            0
        ),
        [Total_Loans],
        0
    ) * 100,
    2
)
```

---

## Phase 4 — Power BI Dashboard

The project contains three interactive dashboard pages.

### Page 1 — Executive Summary

**5 KPI Cards:**
- Total Portfolio
- Total Loans
- Bad Loan Rate %
- Average Credit Score
- Recovery Rate %

**Visualizations:**
- Donut Chart: Loan Type Distribution
- Bar Chart: Region-wise Portfolio
- Line Chart: Quarterly Trend
- Gauge: Bad Loan Rate % vs 20% Target

### Page 2 — Risk Analysis

**Risk KPI Cards:**
- NPA Amount
- Defaulted Amount
- Very High Risk Count

**Visualizations:**
- Stacked Bar Chart: Risk Category Distribution
- Pie Chart: Status Distribution
- Bar Chart: Bad Loans by Region

### Page 3 — Loan Details

**Analysis Components:**
- Full Data Table with Conditional Formatting
- Top 5 High-Risk Customers
- Growth KPI Cards
- Q1, Q2, Q3 Portfolio Amounts
- Quarterly Growth %

---

## Key Insights

- Bad Loan Rate = 37.5% — above the project's 20% reference target.
- North region has the highest portfolio exposure (2,790K).
- East region has the highest bad loan concentration.
- Personal Loans show the highest default rate.
- Q2 shows peak disbursement.
- Q3 shows a slight decline in portfolio disbursement.

### Business Recommendations

1. Strengthen credit assessment for high-risk borrowers.
2. Monitor personal loan default patterns.
3. Investigate higher bad loan concentration in the East region.
4. Improve loan recovery and collection strategies.
5. Monitor quarterly portfolio performance to identify emerging risks.

*Note: The 20% threshold is a project reference target and should not be interpreted as a universal banking industry benchmark.*

---

## Project Structure

```text
Finance-Risk-Analytics/
│
├── Data/
│   ├── Loan_Data_Q1.csv
│   ├── Loan_Data_Q2.csv
│   └── Loan_Data_Q3.csv
│
├── Images/
│   ├── Finance Risk Analytics - Executive Summary.png
│   ├── Finance Risk Analytics - Risk Analysis.png
│   └── Finance Risk Analytics - Loan Details.png
│
├── Output/
│   └── Current_Working_Project.xlsx
│
├── Finance_Risk_Analytics.pbix
│
└── README.md
```

---

## Skills Demonstrated

- ETL pipeline design using Power Query M Language.
- NULL handling strategies (average imputation).
- Advanced M Language: `let...in` inside `each`, `Table.Group`, List functions.
- DAX Measures: `COALESCE`, `DIVIDE`, `CALCULATE`, `FILTER`, `COUNTROWS`.
- Data Modeling: Star schema relationships.
- Power BI Dashboard: Slicers, Conditional Formatting, Navigation, Sync Slicers.
- Finance Domain: NPA, Bad Loan Rate, Recovery Rate, Credit Score Bands, EMI.
- Business Intelligence and Financial Risk Analysis.
- Data Visualization and Business Insights.

---

## How to Run

### Prerequisites

- Microsoft Power BI Desktop
- Git
- GitHub account

### Step 1: Clone Repository

```bash
git clone https://github.com/Shubhamnexus-prog/Finance-Risk-Analytics.git
```

### Step 2: Open Power BI Project

Open the following file in Power BI Desktop:

```text
Finance_Risk_Analytics.pbix
```

### Step 3: Update Data Source

1. Open Power BI Desktop.
2. Select **Transform Data**.
3. Open **Data Source Settings**.
4. Update the folder path to your local `Data` directory.
5. Verify the quarterly CSV files are accessible.

### Step 4: Refresh Data

1. Click **Close & Apply**.
2. Select **Refresh All**.
3. Wait for the data model to refresh.

### Step 5: Explore Dashboard

Navigate through the three dashboard pages:

- Executive Summary
- Risk Analysis
- Loan Details

Use interactive slicers, filters, KPI cards, and charts to explore the loan portfolio.

---

## Live Dashboard Link

**Power BI Service:**

https://app.powerbi.com/groups/me/reports/9333b5aa-8cd7-419f-87ac-95670346e39c/e1d9b53cb783dd9c429c?experience=power-bi

---

## Author

**Shubham Gupta**

Aspiring Data Analyst | Business Intelligence Analyst | Power BI Developer

**GitHub:** https://github.com/Shubhamnexus-prog

**LinkedIn:** https://www.linkedin.com/in/shubham-gupta-2b04693a1/

📍 India

---

## ⭐ Support

If you find this project useful, please give this repository a ⭐ on GitHub.

I am continuously learning and building projects in Data Analytics, Business Intelligence, Power BI, SQL, Python, Machine Learning, and Generative AI.

**Open to Data Analyst and Business Intelligence Analyst opportunities.**

---

*Built with Power BI, Power Query, DAX, and a passion for Data Analytics.*