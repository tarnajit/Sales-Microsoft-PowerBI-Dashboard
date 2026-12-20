# Retail Sales Business Intelligence | Power BI

An interactive Power BI portfolio project that transforms a synthetic retail sales dataset into actionable insights across revenue, profitability, products, customers, stores and sales channels.

**Tools:** Microsoft Power BI Desktop · Power Query (M) · DAX · Microsoft Excel · PBIP (Power BI Project)

**Portfolio report:** [View the PDF](Retail_Sales_PowerBI_Portfolio.pdf)

**Interactive dashboard:** [Open in browser](https://tarnajit.github.io/Sales-Microsoft-PowerBI-Dashboard/)

## Executive Overview

![Executive overview](images/Executive_Overview.webp)

| Key metric | Result (2024–2025) |
|---|---:|
| Net revenue | ₹234,467,579.28 |
| Gross profit | ₹54,741,676.03 |
| Gross margin | 23.35% |
| Total orders | 3,558 |
| Units sold | 16,219 |
| Revenue growth in 2025 | 42.12% |

## Product & Customer Analysis

![Product and customer analysis](images/Product_Customer_Analysis.webp)

Explore product-level performance, categories, customer segments, loyalty tiers, average order value and weighted discounts.

## Store & Channel Performance

![Store and channel performance](images/Store_Channel_Performance.webp)

Compare regional revenue, online versus in-store sales, store-level profitability, payment methods and store types.

## Data preparation and validation

- Imported five related tables from the sample Excel workbook.
- Removed 20 duplicate sales lines from 6,020 raw records, leaving 6,000 unique sales lines.
- Replaced missing discounts with zero and standardized text fields.
- Verified data types, unique identifiers and matching foreign keys.
- Validated annual sales totals, profitability, orders and quantities with DAX queries.

## Data model

The star schema contains one fact table and four dimensions linked by active many-to-one relationships, with filters flowing from the dimensions to Sales.

![Star schema relationship diagram](images/Relationship_Diagram.png)

| Table | Records | Key |
|---|---:|---|
| Sales | 6,000 | Sales_Line_ID |
| Customers | 400 | Customer_ID |
| Products | 36 | Product_ID |
| Stores | 16 | Store_ID |
| Calendar | 731 | Date |

## DAX and analytical measures

The semantic model includes 17 reusable measures, including total revenue, total cost, gross profit, gross margin, distinct orders, units sold, average order value, previous-year revenue, YoY growth, active customers and weighted discount.

Example:

```dax
Total Revenue =
SUMX(
    Sales,
    Sales[Quantity] * Sales[Unit_Price] * (1 - Sales[Discount_Pct])
)
```

```dax
Profit Margin % =
DIVIDE([Gross Profit], [Total Revenue])
```

See the [full DAX measures](documentation/DAX_Measures.dax), [validation results](documentation/Validation_Results.json), and DAX query files in the semantic model folder.

## Key insights

- Revenue rose from ₹96.84 million in 2024 to ₹137.63 million in 2025, a 42.12% year-on-year increase.
- The South region generated the largest share of revenue, approximately ₹68 million.
- Computers were the leading product category, generating approximately ₹142 million.
- In-store sales contributed 54.37% of revenue, while online sales contributed 45.63%.

## Open the project

1. Clone or download the repository and extract all files.
2. Open `Retail_Sales_BI.pbip` in Power BI Desktop. Keep its report and semantic model folders alongside it.
3. Select **Home → Refresh** if the visuals require a refresh. The source data is embedded in the Power Query partitions, so no machine-specific Excel file path is needed.
4. Use the report page tabs, dropdown slicers and interactive visuals to explore results.

For a browser-only alternative, [view the interactive retail sales dashboard](https://tarnajit.github.io/Sales-Microsoft-PowerBI-Dashboard/). The browser preview is separate from the native editable Power BI report.

## Repository contents

```text
Retail_Sales_BI.pbip                 Power BI project entry point
Retail_Sales_BI.Report/              Editable report pages and visuals
Retail_Sales_BI.SemanticModel/       Model, Power Query and DAX
data/                               Original sample Excel dataset
documentation/                      DAX measures and validation results
images/                             Actual report screenshots and model diagram
Retail_Sales_Dashboard.html          Standalone interactive browser preview
```

**Dataset note:** This project uses synthetic retail data for demonstration and portfolio purposes, not actual company records. Financial figures are displayed in INR.
