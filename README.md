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
# Dataset

This folder contains the dataset used for the Tableau Exploratory Data Analysis project.

## Dataset Name

**Online Retail II**

## Source

UCI Machine Learning Repository:

https://archive.ics.uci.edu/dataset/502/online+retail+ii

## Dataset Period

01 December 2009 – 09 December 2011

## Records

1,067,371 transaction records.

## Important Note

The original UCI Excel dataset is approximately 43.5 MB. If the repository becomes too large, the dataset should be downloaded directly from the official UCI source rather than committing large files repeatedly to Git history.

## Variables

* InvoiceNo
* StockCode
* Description
* Quantity
* InvoiceDate
* UnitPrice
* CustomerID
* Country

## License

The UCI dataset is licensed under Creative Commons Attribution 4.0 International (CC BY 4.0).

Please provide appropriate attribution when redistributing or adapting the dataset.
