# 📊 Tableau Online Retail Exploratory Data Analysis

**Student:** Mir Mosaraf Hossain  
**Project:** Week 1 – Exploratory Data Analysis and Insight Generation  
**Tool:** Tableau  
**Domain:** Data Analytics / Business Intelligence

## Project Overview
This project performs Exploratory Data Analysis (EDA) on the **Online Retail II** dataset using Tableau. The objective is to understand transaction behaviour, discover trends and patterns, detect unusual observations, and generate potential business insights through interactive dashboards.

## Dataset
The project uses the Online Retail II dataset from the UCI Machine Learning Repository.

- Records: 1,067,371
- Period: 01/12/2009 – 09/12/2011
- Business: UK-based non-store online retailer
- Main fields: InvoiceNo, StockCode, Description, Quantity, InvoiceDate, UnitPrice, CustomerID, Country

Official source: https://archive.ics.uci.edu/dataset/502/online+retail+ii

## Objectives
- Explore sales trends over time.
- Identify high-performing products.
- Analyze customer activity.
- Compare geographic markets.
- Investigate cancellations and returns.
- Detect unusual quantities and prices.
- Build interactive Tableau dashboards.
- Generate business questions and potential insights.

## Tableau Dashboards
1. Executive Overview
2. Product Performance
3. Customer & Geography
4. Returns & Data Quality

## Repository Structure
```text
tableau-online-retail-eda/
├── README.md
├── LICENSE
├── .gitignore
├── data/
│   └── README.md
├── tableau/
│   ├── calculated_fields.md
│   └── Online_Retail_EDA_WORKBOOK_PLACEHOLDER.txt
├── dashboards/
│   └── README.md
├── report/
│   └── README.md
└── docs/
    ├── methodology.md
    ├── insights.md
    └── dataset_description.md
```

## Key Tableau Calculations
**Revenue**
```text
[Quantity] * [UnitPrice]
```

**Cancellation Flag**
```text
IF LEFT(STR([InvoiceNo]),1) = "C"
THEN "Cancellation"
ELSE "Sale"
END
```

## Limitations
Missing CustomerID values can affect customer-level analysis. Cancellations, returns, and extreme values should be investigated rather than automatically removed. Findings from one retailer should not be generalized to the whole retail industry.

## Future Scope
- RFM segmentation
- Customer cohort analysis
- Retention analysis
- Market basket analysis
- Sales forecasting
- Customer lifetime value
- Product recommendation
- Return-rate analysis

## Author
**Mir Mosaraf Hossain**

**Project Status:** Completed
