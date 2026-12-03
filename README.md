# 🏦 HDFC Bank --- Deposit & Loan Portfolio Analysis Dashboard

![HDFC
Bank](https://img.shields.io/badge/Bank-HDFC%20Bank-004B8D?style=for-the-badge)
![Power
BI](https://img.shields.io/badge/Tool-Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Status](https://img.shields.io/badge/Project-Data%20Analytics-2E8B57?style=for-the-badge)

> An interactive Power BI dashboard project designed to analyze deposit
> performance against targets and understand the bank's loan repayment
> portfolio.


------------------------------------------------------------------------

## 📌 Project Overview

This project presents two Power BI report pages for HDFC Bank:

1.  **Deposit Performance Overview** --- monitors total deposits,
    deposit targets, target achievement, deposit gap, monthly trends,
    branch-wise comparison, and product-wise distribution.
2.  **Loan Portfolio Overview** --- analyzes loan repayments,
    outstanding balance, repayment count, average EMI, product-wise
    repayment contribution, monthly repayment trends, and branch-wise
    repayment performance.

Both pages include **Year, Month, and Branch** slicers to support
interactive analysis.

## 🎯 Project Objectives

-   📊 Track deposit performance against assigned targets.
-   🎯 Measure target achievement and the remaining deposit gap.
-   📅 Understand monthly deposit and loan repayment trends.
-   🏢 Compare performance across branches.
-   💳 Analyze loan repayment contribution by product.
-   🔎 Enable users to explore the report using interactive filters.

## 🧰 Tools & Technologies

  -----------------------------------------------------------------------
  Tool                                Purpose
  ----------------------------------- -----------------------------------
  **Microsoft Power BI**              Dashboard design, data modeling,
                                      visuals and interactive filtering

  **DAX**                             Measures and KPI calculations

  **Power Query**                     Data preparation and column/header
                                      transformation

  **Mermaid**                         Project workflow and report
                                      flowcharts
  -----------------------------------------------------------------------

## 🗂️ Data Model & Tables

The project uses the following tables in the Power BI model:

  -----------------------------------------------------------------------
  Table                               Role in the report
  ----------------------------------- -----------------------------------
  `Branch Deposit Targets`            Deposit target values by branch,
                                      month and year

  `Fact Transactions`                 Transaction amount and transaction
                                      details used in the deposit
                                      analysis

  `Fact Loan Repayments`              EMI amount, outstanding balance and
                                      repayment records

  `Dim Account`                       Account, customer, branch and
                                      product details

  `Dim Branch`                        Branch dimension used for
                                      branch-level analysis

  `Dim Date`                          Date, month, quarter and year
                                      fields

  `Dim Product`                       Product codes and product names
  -----------------------------------------------------------------------

### 🔗 Data preparation and modeling

-   Prepared dimension-table headers in Power Query where required.
-   Used product codes to identify deposit and loan product groups.
-   Built the report around date, branch, account and product
    dimensions.
-   Used Year, Month and Branch slicers on both report pages.

> **Data interpretation note:** The transaction table's
> `TransactionType` field was identified as containing `RTGS` records.
> RTGS should not automatically be interpreted as a deposit category.
> Deposit measures and conclusions should be validated against the
> source data's business meaning before being used for official
> reporting. Also confirm that the deposit target period matches the
> transaction period selected in the report.

## 📈 Dashboard 1 --- Deposit Performance Overview

This page focuses on deposit performance and target monitoring.

### KPI cards

  KPI                       Displayed result
  ----------------------- ------------------
  💰 Total Deposit                  **18bn**
  🎯 Deposit Target                **493bn**
  🏆 Target Achievement            **3.60%**
  📉 Deposit Gap                   **475bn**

### Visuals

-   **Monthly Deposit Trend:** Shows the monthly movement in the deposit
    measure.
-   **Branch-wise Deposit vs Target:** Compares deposit values with
    targets for each displayed branch.
-   **Product-wise Deposit Distribution:** Shows the product
    contribution displayed in the report.

### Filters

-   Year
-   Month
-   Branch

### Dashboard screenshot

![Deposit Performance Overview](Deposite%20Performance%20Overview.png)

## 💳 Dashboard 2 --- Loan Portfolio Overview

This page provides a view of loan repayment activity and outstanding
balances.

### KPI cards

  KPI                         Displayed result
  ------------------------- ------------------
  💸 Total Loan Repayment          **₹3.83bn**
  🏦 Outstanding Balance         **₹375.67bn**
  🔢 Total Repayments              **150.00K**
  📊 Average EMI Amount            **₹25.51K**

### Visuals

-   **Loan Repayment by Product:** Displays the repayment contribution
    across loan products.
-   **Monthly Loan Repayment Trend:** Tracks monthly repayment amounts.
-   **Branch-wise Loan Repayment:** Compares repayment amounts across
    branches.

### Filters

-   Year
-   Month
-   Branch

### Dashboard screenshot

![Loan Portfolio Overview](Loan%20Portfolio%20Overview.png)

## 🔄 Project Workflow

``` mermaid
flowchart TD
    A([🚀 Start]) --> B[📥 Load source tables into Power BI]
    B --> C[🧹 Prepare data in Power Query]
    C --> D[🔗 Create and verify data relationships]
    D --> E[🧮 Create DAX measures]
    E --> F[📊 Build Deposit Performance page]
    E --> G[💳 Build Loan Portfolio page]
    F --> H[🎛️ Add Year, Month and Branch slicers]
    G --> H
    H --> I[🔍 Validate measures, filters and visuals]
    I --> J([✅ Publish / Present dashboard])
```

## 🧭 Report Navigation Flow

``` mermaid
flowchart TD
    A([🏦 HDFC Bank Dashboard]) --> B{Select report page}
    B --> C[💰 Deposit Performance Overview]
    B --> D[💳 Loan Portfolio Overview]

    C --> C1[View Deposit KPIs]
    C1 --> C2[Analyze Monthly Deposit Trend]
    C2 --> C3[Compare Branch Deposits vs Targets]
    C3 --> C4[Review Product Distribution]

    D --> D1[View Loan KPIs]
    D1 --> D2[Analyze Repayment by Product]
    D2 --> D3[Review Monthly Repayment Trend]
    D3 --> D4[Compare Branch-wise Repayments]

    C4 --> E[🎛️ Apply Year / Month / Branch filters]
    D4 --> E
    E --> F([📌 Explore filtered results])
```

## 🧮 Key DAX Measures

The following are the core measure patterns used or intended for the
report. Confirm the model's table and column names before using them.

### Deposit analysis

``` dax
Total Deposit Target =
SUM('Branch Deposit Targets'[Deposit Target])
```

``` dax
Total Transaction Amount =
SUM('Fact Transactions'[Amount])
```

``` dax
Total Deposit =
CALCULATE(
    SUM('Fact Transactions'[Amount]),
    'Fact Transactions'[ProductCode]
        IN {"SAV001", "CUR001", "SAL001", "FD001"}
)
```

``` dax
Target Achievement % =
DIVIDE([Total Deposit], [Total Deposit Target], 0)
```

``` dax
Deposit Gap =
[Total Deposit Target] - [Total Deposit]
```

> ⚠️ The `Total Deposit` formula uses the listed deposit product codes
> as a product filter. It does not by itself prove that every included
> transaction is a deposit inflow. Validate the transaction-level
> meaning and the target/date alignment.

### Loan analysis

``` dax
Total Loan Repayment =
SUM('Fact Loan Repayments'[EMIAmount])
```

``` dax
Total Outstanding Balance =
SUM('Fact Loan Repayments'[OutstandingBalance])
```

``` dax
Total Repayments =
DISTINCTCOUNT('Fact Loan Repayments'[RepaymentID])
```

``` dax
Average EMI Amount =
AVERAGE('Fact Loan Repayments'[EMIAmount])
```

> ⚠️ Sum `OutstandingBalance` only when each row represents a balance
> that should be added. If the same loan/account balance is repeated
> across multiple repayment rows, summing it may overstate the portfolio
> balance. Validate the grain of the table.

## 🔍 Insights to Explore

Use the report to investigate questions such as:

-   Which branches have the largest difference between deposit values
    and targets?
-   How does deposit performance change from month to month?
-   Which products contribute most to the displayed deposit
    distribution?
-   Which loan products account for the largest share of repayments?
-   Which months show higher or lower repayment activity?
-   Which branches record the highest repayment amounts?

The dashboard provides the visual analysis; business conclusions should
be drawn only after validating the underlying data definitions and
filters.

## ⚠️ Data Quality & Validation Checklist

-   [ ] Confirm that deposit transactions represent deposit inflows, not
    simply all RTGS transactions.
-   [ ] Confirm that deposit targets and deposit amounts use matching
    month/year filters.
-   [ ] Verify active relationships between dimensions and fact tables.
-   [ ] Check that month names are sorted by month number.
-   [ ] Confirm that product filters include only the intended deposit
    or loan products.
-   [ ] Verify whether outstanding balances are additive at the row
    level.
-   [ ] Check that slicers interact correctly with every visual.
-   [ ] Reconcile KPI totals with source data before presenting business
    results.

## 📁 Suggested Repository Structure

``` text
HDFC-Bank-Dashboard/
│
├── README.md
├── Deposite Performance Overview.png
├── Loan Portfolio Overview.png
└── HDFC_Bank_Dashboard.pbix
```

📂 Dataset Files

This project uses the following six CSV datasets for data cleaning, transformation, analysis, and dashboard development.

📄 Dataset - Fact_Transaction (https://drive.google.com/file/d/13hR0LZ7G4-xJX1RAFrKhtTZMIoVqXgH7/view?usp=sharing)
All datasets are included in this repository and are available for download and reference.

*Keep the two dashboard image files in the repository root with the same
filenames, or update the image paths in this README.*

## 👨‍💻 Author

**Armin Khareghat**

📊 Data Analytics \| Power BI \| SQL \| Python

------------------------------------------------------------------------

⭐ If you find this project useful, feel free to star the repository!
