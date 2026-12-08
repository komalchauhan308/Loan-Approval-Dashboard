# Loan Approval Analysis Dashboard | Power BI

## Project Overview

The **Loan Approval Analysis Dashboard** is an interactive Power BI project designed to analyse customer loan applications, approval trends, customer financial profiles, and loan-related risks.

The dashboard provides insights into customer demographics, income, savings, loan amounts, employment status, loan purposes, and approval decisions through interactive visualisations and KPI cards.

The project is organised into three dashboard pages, each focusing on a different aspect of loan analysis.

## Dashboard Preview

![Loan Approval Dashboard Preview](images/loan_approval_dashboard_preview.png)

## Project Objectives

- Analyse customer loan applications and approval rates.
- Understand customer demographics and financial profiles.
- Explore loan distribution across different loan purposes.
- Examine loan approval trends across employment and customer categories.
- Identify patterns related to credit scores, interest rates, and debt-to-income ratios.
- Present key performance indicators through an interactive dashboard.

## Key Performance Indicators (KPIs)

The dashboard includes the following key metrics:

| KPI | Dashboard Value |
|---|---:|
| Total Number of Customers | 50K |
| Average Annual Income | 50.06K |
| Total Saving Assets | 180M |
| Average Loan Amount | 33.04K |
| Loan Approval Rate | 55.05% |

*Values represent the figures displayed in the dashboard preview.*

## Dashboard Pages & Analysis

### Page 1: Loan Approval Analysis

Focuses on overall customer information and loan application analysis.

**Key metrics and visualisations:**
- Total Number of Customers
- Average Annual Income
- Total Saving Assets
- Average Loan Amount
- Loan Approval Rate
- Customer Distribution by Age Category
- Customer Count by Loan Intent

**Interactive Filters:**
- Occupation Status
- Loan Intent

### Page 2: Loan Performance & Approval Trends

Focuses on loan performance and approval patterns across different customer groups.

**Key metrics and visualisations:**
- Average Years Employed
- Average Interest Rate
- Highest Annual Income of Customer
- Total Current Debt
- Customer Distribution by Product Type
- Loan Approval Rate and Customer Count by Employment Years
- Customer Distribution by Occupation Status
- Loan Intent Analysis by Age Category
- Approval Rate by Credit History Years
- Loan Approval Trends by Loan Intent

**Interactive Filters:**
- Years Employed
- Loan Decision
- Age

### Page 3: Loan Risk & Decision Analysis

Focuses on customer financial risk factors and loan decision patterns.

**Key metrics and visualisations:**
- Average Monthly Income
- Average Debt-to-Income Ratio
- Average Loan-to-Income Ratio
- Average Credit Score
- Current Debt Analysis by Occupation Status
- Average Debt-to-Income Ratio Gauge
- Interest Rate Analysis by Age Category
- Credit Score vs Debt-to-Income Ratio
- Loan Decision Distribution
- Average Loan-to-Income Ratio by Loan Decision

**Interactive Filters:**
- Loan Decision
- Age

## Tools & Technologies Used

- **Microsoft Power BI Desktop** – Dashboard development and data visualisation.
- **Power Query** – Data preparation and transformation.
- **DAX (Data Analysis Expressions)** – Measures and KPI calculations.
- **Data Modelling** – Organising fact and dimension tables.
- **Interactive Visualisations** – Charts, KPI cards, slicers and report navigation.

## Data Model

The project uses a fact and dimension table structure.

**Tables included:**
- `fact_loan report`
- `dim_occupation`
- `dim_loan`
- `dim_product`

This structure supports analysis across loan, occupation and product-related categories.

## Key Dashboard Features

- Three dedicated analytical pages.
- Interactive slicers for filtering customer and loan information.
- KPI cards for monitoring important financial metrics.
- Multiple chart types for comparing customer and loan characteristics.
- Consistent Burgundy and Cream dashboard theme.
- Page navigation buttons for easy movement between dashboard pages.
- Visual representation of loan approval and risk-related information.

## Project Structure

```text
Loan-Approval-Dashboard/
│
├── images/
│   └── loan_approval_dashboard_preview.png
│
├── Loan_approval_data_2025_project.pbix
│
└── README.md
```

## Conclusion

This project demonstrates the use of Power BI to transform loan-related data into an interactive analytical dashboard.

By combining KPIs, data modelling, DAX measures, slicers and multiple visualisations, the dashboard provides a structured view of customer profiles, loan performance, approval trends and financial risk factors.

It also demonstrates practical skills in business intelligence, data visualisation and analytical reporting.

---

**Project Type:** Data Analytics | Business Intelligence

**Tool:** Microsoft Power BI