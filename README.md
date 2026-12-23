# Pet Products Sales & Profitability Analytics | Power BI

An end-to-end business intelligence portfolio project analyzing e-commerce pet product sales, customer purchasing behavior and estimated product profitability.

**Developed by:** Swetha Vuppalapati  
**Data coverage:** 1 December 2020 – 9 December 2021  
**Tools:** Power BI Desktop, Power Query (M), DAX, GitHub Desktop

## Report overview

![Report home page](Screenshots/01_Home_Page.png)

## Business objectives

- Monitor revenue, order volume, average order value and geographical performance.
- Understand repeat purchasing behavior and customer spending segments.
- Identify high-performing products and categories by revenue and estimated profitability.
- Provide evidence for commercial decisions and further cross-selling and cost optimization analysis.

## Key performance indicators

| Metric | Result |
|---|---:|
| Total revenue | 1,553,909.82 |
| Recorded orders | 11,427 |
| Identified purchasing customers | 3,141 |
| Average order value | 135.99 |
| Gross units sold | 76,263 |
| Repeat customer rate | 59.09% |
| Estimated product cost | 741,424.50 |
| Estimated gross profit | 812,485.32 |
| Estimated gross profit margin | 52.29% |

Monetary values are shown in source units because the dataset currency has not been independently confirmed.

## Data preparation and validation

The project uses four CSV source tables from the DataCamp *Case Study: Ecommerce Analysis in Power BI*: Sales, Products, Customers and State mapping.

- Corrected date parsing using the appropriate source locale and assigned suitable data types.
- Removed 661 transaction lines with missing invoice identifiers, retaining 24,404 lines from 25,065 original rows.
- Standardized customer geography and product category values.
- Validated dimension key uniqueness and checked unmatched keys using left anti joins.
- Merged state mapping attributes into the Customers dimension and checked that the merge preserved customer grain.
- Investigated missing customer identifiers, zero-price transactions, negative quantities and outliers without assuming all unusual records were errors.
- Validated invoice-level customer consistency: 10,494 fully identified orders and 933 completely unidentified orders, with no partially identified or conflicting orders found.

## Data model

A star schema connects the Sales fact table to Customers, Products and DateTable dimensions through active one-to-many relationships with single-direction filtering. A dedicated measures table organizes DAX calculations, while a disconnected Customer Segments table supports dynamic segmentation.

![Power BI data model](Screenshots/07_Data_Model.png)

## Dashboard 1 — Executive Sales Overview

![Executive Sales Overview](Screenshots/02_Executive_Sales.png)

Tracks revenue trends, order performance, product rankings, category contributions and geographical performance. Includes date and region slicers, interactive visuals and geographical drill-down from region to state to city.

**Key findings:**

- November 2021 recorded approximately 243.10K in revenue, the highest observed monthly total.
- Food and Disposables together contributed approximately 67% of total revenue.
- Approximately 20.97% of revenue is associated with transactions without customer identifiers, limiting customer-level attribution.

## Dashboard 2 — Customer Intelligence

![Customer Intelligence](Screenshots/03_Customer_Intelligence.png)

Analyzes identified purchasing customers, repeat purchases, average customer revenue, order frequency and dynamic spending segments.

**Key findings:**

- 1,856 of 3,141 identified purchasing customers placed more than one order during the observed period (59.09%).
- Average identified customer revenue was 390.99, with 3.34 orders per identified purchasing customer.
- Spending segments comprise 2,087 low-value, 633 medium-value and 421 high-value customers. Segment thresholds are analytical assumptions: below 200, 200 to below 500, and 500 or above, respectively.

## Dashboard 3 — Product & Profitability

![Product & Profitability](Screenshots/04_Product_Profitability.png)

Compares revenue, estimated landed product costs, gross profit, margins, contribution percentages and dynamic revenue rankings across products and categories.

**Key findings:**

- Estimated overall gross profit margin is 52.29%, before shipping, packaging and other operating costs.
- Taste of the Wild Dog Food 40lb generated approximately 270.36K in revenue and 150.56K in estimated gross profit.
- Dog and Puppy Pads achieved an estimated margin of 62.22%, compared with 46.07% for Memory Foam Pet Beds. Revenue rank alone does not determine profitability.

## Interactive report features

### Product drill-through

Users can navigate to a selected product's detailed performance, monthly trends and geographical breakdown.

![Product drill-through](Screenshots/05_Product_Details.png)

### Custom report page tooltip

Hovering over a product in the profitability scatter chart reveals contextual revenue, cost, profit, margin and monthly revenue trends.

![Custom product tooltip](Screenshots/06_Product_Tooltip.png)

The report also includes custom Home and Explore navigation buttons, slicers, visual interactions and geographical drill-down.

## DAX and analytical techniques

- Explicit measures, measure branching and safe division with DIVIDE.
- DISTINCTCOUNT and DISTINCTCOUNTNOBLANK for orders and identified customers.
- SUMX and RELATED for estimated product cost.
- CALCULATE, KEEPFILTERS and REMOVEFILTERS for filter-context management.
- FILTER and VALUES for repeat purchasing and dynamic customer segmentation.
- SWITCH and SELECTEDVALUE for disconnected segment visualization.
- RANKX and ALLSELECTED for dynamic product ranking.
- MTD, QTD, YTD, previous-month revenue and comparable month-to-date analysis.

## Business recommendations

- Investigate the drivers of high-performing categories and test relevant cross-selling opportunities using invoice-level basket analysis.
- Develop targeted retention experiments for one-time purchasers and tailored offers for higher-value customers.
- Evaluate products using both revenue and estimated margin, rather than sales volume alone.
- Improve customer identification and geographical data quality to strengthen customer and regional analysis.

These are proposed actions based on descriptive findings, not measured outcomes or proven causal effects.

## Limitations and future enhancements

- December 2021 contains data only through 9 December; full-month comparisons can be misleading.
- Repeat purchasing is measured within the selected observation period, not lifetime retention.
- Product costs assume the supplied landed cost per unit; estimated gross profit excludes actual shipping, packaging and other operating expenses.
- Missing customer identifiers are retained in overall sales metrics but excluded from identified customer metrics.
- Negative quantities and zero-price records are retained; their business meaning is not independently verified.
- Market basket analysis and actual shipping or packaging optimization are future enhancements, not completed features.

## Data source and availability

Source: [DataCamp — Case Study: Ecommerce Analysis in Power BI](https://app.datacamp.com/campus/courses/case-study-ecommerce-analysis-in-power-bi/data-exploration-243b40ef-ccd7-4fd3-96e9-ac1b6e209c5a?ex=1&skip_variants_modal=true).

This independent learning portfolio documents the report implementation. Original CSV files and the imported-data PBIX are not included pending confirmation of redistribution permissions. Screenshots are static previews of the interactive report.
