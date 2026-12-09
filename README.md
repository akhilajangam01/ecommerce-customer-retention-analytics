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
| 01_Raw_Data | Source dataset or source documentation |
| 02_Cleaned_Data | Cleaned datasets |
| 03_Python | Python analysis and validation scripts |
| 04_SQL | SQL scripts |
| 05_PowerBI | Power BI dashboard files and DAX dictionary |
| 06_Documentation | Analysis scope, reports and executive presentation |
| 07_Screenshots | Project evidence and output screenshots |

## Reproducing the Analysis

Obtain the source dataset, follow the cleaning workflow, run the Python and SQL analyses using the relevant database environment, and open the Power BI report in Power BI Desktop. Update local data source paths as necessary. Verify KPI totals against the executive presentation.

## Limitations

- The data is historical; results are not current business performance.
- RFM segments do not represent predicted churn probabilities.
- December 2011 is partial and is excluded from the full-month revenue comparison.
- Discount and margin fields were unavailable in the executive report source data; profitability and promotional effectiveness cannot be inferred from revenue alone.
- One historical year cannot establish recurring seasonality.
- The proposed dimensional model above should be verified against the implemented Power BI model.

## Project Status

Data preparation, sales analysis, RFM segmentation, dashboard development and executive presentation are documented. Final repository organization and verification of the actual DAX expressions are the remaining publication tasks.

## Author

Akhila Jangam
