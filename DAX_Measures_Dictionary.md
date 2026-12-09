# DAX Measures Dictionary

**Project:** E-Commerce Customer Retention & Sales Performance Analytics  
**Author:** Akhila Jangam  
**Power BI file:** `Ecommerce_Sales_Analytics.pbix`  
**Documentation date:** December 2026

## 1. Overview

This dictionary documents the four existing explicit DAX measures and the CustomerRFM calculated table supplied from the Power BI model. Sales is the transaction-level source table. Measures respond to the active report filter context; the calculated table is evaluated at model refresh.

## 2. Measures at a glance

| Measure | Business definition | Source / dependency | Unit | Reported historical value |
|---|---|---|---|---:|
| Total Revenue | Sum of recorded transaction revenue | Sales[Revenue] | GBP | £8,887,209 |
| Total Orders | Distinct invoice identifiers | Sales[InvoiceNo] | Count | 18,532 |
| Total Customers | Distinct customer identifiers | Sales[CustomerID] | Count | 4,338 |
| Average Order Value | Revenue per distinct invoice | Total Revenue, Total Orders | GBP/order | £479.56 |

Historical values are taken from the executive presentation, covering December 1, 2010 to December 9, 2011. They are reference values, not independently recalculated results.

## 3. Exact DAX measures

### Total Revenue

```dax
Total Revenue = SUM(Sales[Revenue])
```

Tracks recorded sales revenue within the current filter context. The underlying Revenue column calculation was not supplied.

### Total Orders

```dax
Total Orders = DISTINCTCOUNT(Sales[InvoiceNo])
```

Counts each distinct invoice once, even if it contains multiple transaction lines. DISTINCTCOUNT includes a blank identifier if present.

### Total Customers

```dax
Total Customers = DISTINCTCOUNT(Sales[CustomerID])
```

Counts distinct customer identifiers in the active filter context. DISTINCTCOUNT includes a blank identifier if present; this should be checked against the cleaned data.

### Average Order Value

```dax
Average Order Value = DIVIDE([Total Revenue], [Total Orders], 0)
```

Calculates revenue per distinct invoice. Returns zero when the denominator is zero or blank. Recommended display format: GBP with two decimal places.

## 4. CustomerRFM calculated table

Object type: calculated table (not a measure).

```dax
CustomerRFM =
ADDCOLUMNS(
    FILTER(
        VALUES(Sales[CustomerID]),
        NOT ISBLANK(Sales[CustomerID])
    ),
    "LastPurchase", CALCULATE(MAX(Sales[InvoiceDate])),
    "Frequency", CALCULATE(DISTINCTCOUNT(Sales[InvoiceNo])),
    "Monetary", CALCULATE(SUM(Sales[Revenue]))
)
```

Creates one row per nonblank customer identifier. CALCULATE transitions the current customer row context into filter context for the three aggregations.

| Field | Definition | Unit / type |
|---|---|---|
| CustomerID | Unique nonblank customer identifier | Identifier |
| LastPurchase | Latest invoice date for the customer | Date/time |
| Frequency | Distinct invoices for the customer | Count |
| Monetary | Total recorded revenue for the customer | GBP |

LastPurchase is an input to recency, not a recency-in-days calculation. The supplied table does not define a recency reference date, RFM scores or segment classification rules. Additional calculated columns or measures, if present, should be documented from their actual formulas rather than inferred.

## 5. Dashboard usage

- Sales Overview: the four core KPI measures and monthly revenue trend.
- Customer Segmentation: customer-level RFM analysis. The executive presentation reports VIP, Loyal, At Risk and Regular segments, but their exact classification formulas were not supplied.

## 6. Validation and maintenance

- Reconcile the four measures to the historical executive presentation with report filters cleared and the same data scope.
- Verify that invoice and customer identifiers are not blank in the cleaned Sales table.
- Compare revenue and distinct invoice totals against the SQL and Python analysis outputs.
- Check that CustomerRFM has one row per nonblank customer and that monetary and frequency values reconcile at customer level.
- Verify date coverage and identify partial months before comparing monthly sales.
- Repeat purchase rate, retention rate, recency scoring and segment assignment are not documented as explicit DAX measures here because their formulas were not provided.
- Update this dictionary whenever a measure, calculated table or business definition changes.
