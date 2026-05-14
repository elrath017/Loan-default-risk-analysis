# Loan Default Risk Analysis Dashboard

## Overview
This project is an interactive Power BI dashboard built to analyze loan default patterns, borrower demographics, financial behavior, and risk-related metrics using a Loan Default dataset. The dashboard provides business insights through data visualization, KPI tracking, and DAX-powered analytical measures.

The objective of this project is to help understand factors influencing loan defaults and provide meaningful financial insights for risk assessment and decision-making.

---

# Dashboard Preview

![Dashboard1](https://github.com/elrath017/Loan-default-risk-analysis/blob/main/Dashboard%20Screenshots/Dashboard1.png?raw=true)

![Dashboard2](https://github.com/elrath017/Loan-default-risk-analysis/blob/main/Dashboard%20Screenshots/Dashboard2.png?raw=true)

![Dashboard3](https://github.com/elrath017/Loan-default-risk-analysis/blob/main/Dashboard%20Screenshots/Dashboard3.png?raw=true)

## Main Dashboard
- Loan distribution by purpose
- Average income analysis
- Default rate analysis by employment type
- Loan trends across age groups
- Year-wise default rate trends

## Applicant Demographics Financial Profile
- Credit bin analysis
- Loan amount distribution by age groups
- Marital status segmentation
- Education-based loan distribution
- Mortgage and dependent analysis

## Financial Risk Metrics
- YOY Loan Amount Change
- YOY Default Loan Change
- Income bracket analysis
- Credit score segmentation
- Employment-wise financial trends

---

# Features

- Interactive Power BI dashboard
- DAX-based calculations and measures
- Financial risk analysis
- Loan default trend analysis
- Borrower demographic segmentation
- Credit score categorization
- KPI tracking and comparison
- Multi-page analytical reporting

---

# Data Transformation & Feature Engineering

Several custom transformations and analytical columns were created during data preprocessing using Power Query and DAX:

## Custom Columns Created
- Extracted `Year` column from `Loan_Date_DD_MM_YYYY`
- Created `Age Groups` for borrower segmentation
- Created `Credit Score Bins` for risk categorization
- Created `Income Bracket` categories for income analysis

## Transformation Objectives
- Improve dashboard filtering and segmentation
- Enable year-wise trend analysis
- Identify high-risk customer groups
- Simplify demographic and financial analysis
- Improve business storytelling through categorized data

---

# Tech Stack

| Technology | Purpose |
|---|---|
| Power BI | Dashboard Development |
| DAX | Analytical Measures and KPIs |
| Power Query | Data Transformation |
| Excel/CSV Dataset | Data Source |

---

# Key Insights

- Unemployed applicants showed a comparatively higher default rate.
- Loan distribution varied significantly across employment and income groups.
- YOY analysis revealed fluctuations in loan issuance and default trends.
- Credit score segmentation helped identify high-risk borrower categories.
- Demographic analysis highlighted differences in loan behavior among age groups and marital status categories.

---

# DAX Measures Used

Some of the DAX calculations implemented in this project include:

```DAX
YOY Loan Amount Change = 
DIVIDE(CALCULATE(SUM('Loan_default'[LoanAmount]),'Loan_default'[Year]=YEAR(MAX('Loan_default'[Loan_Date_DD_MM_YYYY]))) - 

CALCULATE(SUM('Loan_default'[LoanAmount]),'Loan_default'[Year]=YEAR(MAX('Loan_default'[Loan_Date_DD_MM_YYYY]))-1) 

,CALCULATE(SUM('Loan_default'[LoanAmount]),'Loan_default'[Year]=YEAR(MAX('Loan_default'[Loan_Date_DD_MM_YYYY]))-1),0) * 100 
```

```DAX
Default Rate by Employement Type = 
var TotalRecords =COUNTROWS(ALL('Loan_default'))
var DefaultRecords = COUNTROWS(FILTER('Loan_default','Loan_default'[Default]=TRUE()))

RETURN
CALCULATE(DIVIDE(DefaultRecords,TotalRecords),ALLEXCEPT('Loan_default','Loan_default'[EmploymentType]))*100
```

```DAX
Default Rate by Year = 
var Totalloans = CALCULATE(COUNTROWS('Loan_default'),ALLEXCEPT('Loan_default','Loan_default'[Year]))

var Default = CALCULATE(COUNTROWS(FILTER('Loan_default','Loan_default'[Default]=TRUE())),ALLEXCEPT('Loan_default','Loan_default'[Year]))

RETURN
DIVIDE(Default,Totalloans)*100
```

```DAX
Total Loan(Credit Bins) = CALCULATE(SUM('Loan_default'[LoanAmount]),
'Loan_default'[Age Groups]="adults",
ALLEXCEPT('Loan_default','Loan_default'[Age],'Loan_default'[Age Groups],'Loan_default'[Credit Score Bins],Loan_default[CreditScore]))
```

---

# Repository Structure

```bash
Loan-Default-Risk-Analysis/
│
├── Dashboard_Screenshots/
│   ├── dashboard1.png
│   ├── dashboard2.png
│   └── dashboard3.png
│
├── Loan_Default_Dashboard.pbix
├── Loan_Default_Dashboard.pdf
├── dataset.csv
├── README.md
└── assets/
```

---

# How to Use

1. Clone the repository

```bash
git clone https://github.com/yourusername/Loan-Default-Risk-Analysis.git
```

2. Open the `.pbix` file using Power BI Desktop.

3. Explore interactive dashboards and filters.

---

# Future Improvements

- Add predictive machine learning model for loan default prediction
- Integrate real-time financial datasets
- Deploy dashboard using Power BI Service
- Add advanced drill-through analytics
- Create automated reporting workflows

---

# Business Use Cases

- Loan Risk Assessment
- Financial Decision Support
- Borrower Segmentation
- Credit Risk Monitoring
- Banking and Finance Analytics

---

# Author

## Rahul Kumar Pramanik

Aspiring AI Engineer and Data Analyst with experience in:
- Power BI
- Python
- Machine Learning
- Generative AI
- Data Visualization
- NLP and LLM Applications

### Connect With Me

- LinkedIn: [https://www.linkedin.com/in/rahul-pramanik-284908225/](https://www.linkedin.com/in/rahul-pramanik-284908225/)