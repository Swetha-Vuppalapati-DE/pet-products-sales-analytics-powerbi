# Data cleaning, modelling and validation

## Source and grain

Four CSV tables from DataCamp's Case Study: Ecommerce Analysis in Power BI. Sales is at invoice-line grain; Products at stock-code grain; Customers at customer-ID grain; State mapping at normalized source-state-key grain.

## Power Query preparation

| Area | Transformation / validation |
|---|---|
| Sales dates | Parsed US month/day/year source text using locale; retained timestamp and derived date-only relationship key. |
| Invoice IDs | Removed 661 missing invoice lines; 25,065 original rows became 24,404. Repeated invoice numbers are valid at line grain. |
| Data types | IDs and postal codes as text; quantity as whole number; sales and unit price as fixed decimal; dates appropriately typed. |
| Customer IDs | Converted empty strings to null; retained 4,408 unidentified transaction lines. |
| Products | Validated 20 unique stock codes; standardized Pet Food to Food and corrected Cleaning Supplies spelling. Retained original descriptions and created short display names. |
| Customers | Cleaned and trimmed city/state values, standardized case, preserved postal leading zeros and missing coordinates. Validated 4,372 unique IDs. |
| State mapping | Normalized keys, removed duplicates, corrected Arkansas mapping and added four missing source-state variants. Final 113 unique mapping keys. |
| Geography merge | Left outer merge into Customers; expanded state abbreviation, state and region. Customer grain remained 4,372 unique IDs. |

## Quality checks

Left anti joins checked Sales to Products, non-null Sales customer IDs to Customers, and Customers to State mapping. No unmatched non-null keys remained in these checks. Missing foreign keys are a completeness issue distinct from orphaned non-null keys. QA queries were kept out of the loaded model.

Invoice-level grouping checked distinct non-null customer IDs and missing-ID counts per invoice.

| Status | Invoices | Lines | Missing-ID lines |
|---|---:|---:|---:|
| Fully identified | 10,494 | 19,996 | 0 |
| Completely unidentified | 933 | 4,408 | 4,408 |
| Partial or conflicting | 0 | 0 | 0 |
| Total | 11,427 | 24,404 | 4,408 |

Unidentified invoices represent 8.16% of orders and 18.06% of lines. No reliable customer ID could be recovered from other lines in these invoices. Guest checkout is a hypothesis, not a confirmed cause.

Investigated 14 negative-quantity lines, two zero-quantity lines, 63 zero-price lines and unusually high quantities/prices. Retained these records rather than inventing corrections. Negative quantities are not confirmed returns.

## Model

Active one-to-many, single-direction relationships: Customers[Customer ID], Products[Stock Code], DateTable[Date] to corresponding Sales keys (Order Date for dates). State attributes were flattened into Customers to simplify the star schema. New_measures and Customer Segments are intentionally disconnected. Date table covers full years 2020–2021; month labels have numeric sort keys.

## Report validation

Displayed revenue 1,553,909.82 less estimated cost 741,424.50 equals estimated profit 812,485.32; margin rounds to 52.29%. Segment counts 2,087 + 633 + 421 = 3,141. Repeat and one-time customers 1,856 + 1,285 = 3,141. Unfiltered product contribution totals are 100%. Navigation, slicers, drill-down, drill-through and tooltips were tested by the report author. Independent source-to-report reconciliation and automated regression tests were not performed.

Technical validation checks types, keys, grain and calculation consistency. Business validation checks KPI relevance, definitions, coverage, unusual values and whether conclusions are supported. Source currency and actual shipping costs remain unconfirmed.
