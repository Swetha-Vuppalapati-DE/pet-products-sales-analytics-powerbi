# DAX measures and calculation logic

Selected measures from the portfolio, reconstructed from the development notes. These are not an automated export of the PBIX; verify names and expressions against the model before reuse.

## Sales and customer KPIs

```dax
Total Revenue = SUM(Sales[Sales])
Total Orders = DISTINCTCOUNT(Sales[Invoice No])
Net Recorded Quantity = SUM(Sales[Quantity])
Gross Units Sold = CALCULATE([Net Recorded Quantity], KEEPFILTERS(Sales[Quantity] > 0))
Purchasing Customers = DISTINCTCOUNTNOBLANK(Sales[Customer ID])
Average Order Value = DIVIDE([Total Revenue], [Total Orders])
Average Units per Order = DIVIDE([Gross Units Sold], [Total Orders])
Identified Customer Revenue = CALCULATE([Total Revenue], KEEPFILTERS(NOT ISBLANK(Sales[Customer ID])))
Identified Customer Orders = CALCULATE([Total Orders], KEEPFILTERS(NOT ISBLANK(Sales[Customer ID])))
Average Customer Revenue = DIVIDE([Identified Customer Revenue], [Purchasing Customers])
Average Orders per Customer = DIVIDE([Identified Customer Orders], [Purchasing Customers])
```

Orders are distinct recorded invoices, not necessarily paid orders. Gross units include positive-quantity free items. Product-filtered AOV is selected product revenue per invoice containing that product, not full basket value. Average customer revenue excludes anonymous revenue and is not predictive lifetime value.

## Customer behaviour

```dax
Repeat Customers =
COUNTROWS(FILTER(VALUES(Sales[Customer ID]),
    NOT ISBLANK(Sales[Customer ID]) && [Total Orders] > 1))
One-time Customers = [Purchasing Customers] - [Repeat Customers]
Repeat Customer Rate = DIVIDE([Repeat Customers], [Purchasing Customers])
Low-value Customers = COUNTROWS(FILTER(VALUES(Sales[Customer ID]), NOT ISBLANK(Sales[Customer ID]) && [Total Revenue] < 200))
Medium-value Customers = COUNTROWS(FILTER(VALUES(Sales[Customer ID]), NOT ISBLANK(Sales[Customer ID]) && [Total Revenue] >= 200 && [Total Revenue] < 500))
High-value Customers = COUNTROWS(FILTER(VALUES(Sales[Customer ID]), NOT ISBLANK(Sales[Customer ID]) && [Total Revenue] >= 500))
Customers by Segment = SWITCH(SELECTEDVALUE('Customer Segments'[Segment]),
    "Low-value", [Low-value Customers],
    "Medium-value", [Medium-value Customers],
    "High-value", [High-value Customers])
```

FILTER iterates customer IDs; measure evaluation performs context transition. Segments and repeat behaviour are dynamic within the selected period and filters, not lifetime cohorts. Segment labels must match the disconnected table exactly.

## Profitability and ranking

```dax
Total Product Cost = SUMX(Sales, Sales[Quantity] * RELATED(Products[Landed Cost]))
Estimated Gross Profit = [Total Revenue] - [Total Product Cost]
Estimated Gross Profit Margin = DIVIDE([Estimated Gross Profit], [Total Revenue])
Revenue All Products = CALCULATE([Total Revenue], REMOVEFILTERS(Products))
Product Revenue Contribution % = DIVIDE([Total Revenue], [Revenue All Products])
Profit All Products = CALCULATE([Estimated Gross Profit], REMOVEFILTERS(Products))
Product Profit Contribution % = DIVIDE([Estimated Gross Profit], [Profit All Products])
Product Revenue Rank = IF(ISINSCOPE(Products[Product Short Name]),
    RANKX(ALLSELECTED(Products[Product Short Name]), [Total Revenue],,DESC,DENSE))
Products Sold = CALCULATE(DISTINCTCOUNTNOBLANK(Sales[Stock Code]), KEEPFILTERS(Sales[Quantity] > 0))
```

SUMX evaluates quantity multiplied by related unit landed cost for each transaction line. Signed quantities are used; actual returns are not confirmed. Shipping and other operating expenses are excluded. Margin is a ratio of totals, not an average of product margins. Contribution denominators remove product filters but retain date and customer filters; selected category shares need not sum to 100%. Rank retains external selections and assumes unique product short names.

## Time intelligence

```dax
Revenue YTD = TOTALYTD([Total Revenue], DateTable[Date])
Revenue MTD = TOTALMTD([Total Revenue], DateTable[Date])
Revenue QTD = TOTALQTD([Total Revenue], DateTable[Date])
Previous Month Revenue = CALCULATE([Total Revenue], DATEADD(DateTable[Date], -1, MONTH))
MoM Growth % = DIVIDE([Total Revenue] - [Previous Month Revenue], [Previous Month Revenue])
```

The date dimension covers full calendar years 2020–2021, while transactions cover 1 Dec 2020–9 Dec 2021. Full-month MoM comparisons involving partial December 2021 are misleading. Comparable month-to-date analysis was explored separately; it is not a finalized dashboard KPI.
