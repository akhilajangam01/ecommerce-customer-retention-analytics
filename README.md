# E-Commerce Customer Retention & Sales Performance Analytics

## Project Overview

This project analyzes e-commerce retail transaction data to evaluate customer retention, purchasing behavior, sales performance, and revenue trends.

The project uses Excel Power Query, Python, SQL, Power BI, and GitHub to build an end-to-end analytics workflow.

## Tech Stack

- Excel / Power Query
- Python (pandas, matplotlib)
- SQL
- Power BI Desktop
- GitHub

## Dataset

The project uses the Online Retail dataset containing 541,909 transaction records.

### Key Fields

- InvoiceNo
- StockCode
- Description
- Quantity
- InvoiceDate
- UnitPrice
- CustomerID
- Country

## Week 1 - Dataset Acquisition & Inspection

### Completed Tasks

- Acquired the e-commerce retail dataset
- Reviewed 541,909 transaction records
- Inspected dataset columns and data types
- Used Excel Power Query for initial data inspection
- Used Python/pandas for dataset profiling
- Identified missing CustomerID values
- Identified negative quantities
- Identified zero/non-positive prices
- Identified cancelled transactions
- Defined proposed table relationships
- Defined analysis scope and future KPIs

## Initial Data Quality Findings

- Negative Quantity Records: 10,624
- Zero/Negative UnitPrice Records: 2,517
- Cancelled Transaction Rows: 9,288
- Dataset Start Date: December 1, 2010
- Dataset End Date: December 9, 2011

## Proposed Data Model

The raw dataset is transaction-level data.

The proposed analytical model will use:

- FactSales
- DimCustomer
- DimProduct
- DimDate

### Relationships

- DimCustomer (1) -> (*) FactSales
- DimProduct (1) -> (*) FactSales
- DimDate (1) -> (*) FactSales

## Analytics Workflow

1. Profile and clean transactions using Excel Power Query and Python.
2. Analyze revenue, invoices and repeat purchase behavior using SQL.
3. Segment customers using Recency, Frequency and Monetary (RFM) analysis.
4. Build Power BI Sales Overview and Customer Segmentation dashboard pages.
5. Review data quality and communicate results in the executive presentation.

## Key Results

Historical period: December 1, 2010 – December 9, 2011. Results reported in the November 2026 executive presentation.

| KPI | Result |
|---|---:|
| Cleaned transaction lines | 392,692 |
| Distinct stock codes | 3,665 |
| Recorded revenue | £8,887,209 |
| Distinct invoices | 18,532 |
| Distinct customers | 4,338 |
| Average invoice value | £479.56 |
| Repeat purchase rate | 65.6% |
| VIP revenue share | 64.6% |
| At Risk customer share | 35.9% |
| November 2011 revenue | £1.16M |

## Customer Segmentation and Recommendations

RFM segments include VIP, Loyal, At Risk and Regular customers. VIP customers (942) generated approximately £5.74M; 1,556 At Risk customers generated approximately £923k historically. Prioritize VIP retention, controlled win-back experiments and seasonal inventory planning.

## Power BI Dashboards

- Sales Overview: revenue, orders, customers, average order value and monthly revenue trends.
- Customer Segmentation: customer groups based on RFM analysis.

## Project Structure

| Folder | Contents |
|---|---|
| [01_Raw_Data](01_Raw_Data/) | Source input instructions |
| [02_Cleaned_Data](02_Cleaned_Data/) | Published cleaned sample |
| [03_Python](03_Python/) | Python, notebook and RFM outputs |
| [04_SQL](04_SQL/) | SQL scripts and query runners |
| [04_Validation_Reports](04_Validation_Reports/) | Validation summary |
| [05_PowerBI](05_PowerBI/) | Dashboard versions, PDF and DAX dictionary |
| [06_Documentation](06_Documentation/) | Reports, executive presentation and business charts |
| [07_Screenshots](07_Screenshots/) | Screenshots and analysis charts |
| [08_Discount_Analysis](08_Discount_Analysis/) | Simulated discount and campaign results |

## Key Deliverables

- [Power BI dashboard](05_PowerBI/Ecommerce_Sales_Analytics.pbix)
- [DAX measures dictionary](05_PowerBI/DAX_Measures_Dictionary.md)
- [Executive presentation](06_Documentation/Ecommerce_Executive_Presentation.pdf)
- [Business analysis report](06_Documentation/Final_Business_Analysis_Report.md)
- [Customer retention SQL](04_SQL/customer_retention_analysis.sql)
- [RFM analysis](03_Python/rfm_analysis.py)

## Reproducing the Analysis

See [Reproduction notes](06_Documentation/Reproduction_Notes.md) for dependencies and execution order. The full source workbook and cleaned transaction file are not included; the published sample cannot reproduce full historical KPIs. Power BI refresh may require updating local data source paths.

## Limitations

- The data is historical; results are not current business performance.
- RFM segments do not represent predicted churn probabilities.
- December 2011 is partial and is excluded from the full-month revenue comparison.
- Discount and margin fields were unavailable in the executive report source data; profitability and promotional effectiveness cannot be inferred from revenue alone.
- One historical year cannot establish recurring seasonality.
- The proposed dimensional model above should be verified against the implemented Power BI model.

## Project Status

Data preparation, sales analysis, RFM segmentation, dashboard development and executive presentation are documented. The organized package includes the supplied DAX expressions and existing project outputs. Full-data execution and Power BI refresh have not been independently verified.

## Author

Akhila Jangam
