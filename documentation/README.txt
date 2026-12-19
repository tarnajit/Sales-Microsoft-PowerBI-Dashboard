RETAIL SALES BUSINESS INTELLIGENCE | Power BI Portfolio Project

OPEN THE POWER BI PROJECT
1. Extract this entire ZIP file to a single folder. Keep the .Report and .SemanticModel folders alongside the .pbip file.
2. Open Retail_Sales_BI.pbip in a recent version of Power BI Desktop.
3. Once the project has opened, select Home > Refresh to load the embedded dataset, if it has not already loaded. Save the project. You can use File > Save As and choose Power BI Desktop (.pbix) if you want a single-file report.

This project contains the editable report definitions and semantic model. The source Excel data is embedded in the Power Query M partitions rather than using a machine-specific Excel path. data/Retail_Sales_Source.xlsx is included for reference. This is a new project; your supplied PBIX is not overwritten.

REPORT PAGES
* Executive Overview: revenue, gross profit, margin, total orders, growth, monthly performance, category, region and channel.
* Product & Customer Analysis: units, customers, average order value, weighted discount, category and customer breakdown, product detail.
* Store & Channel Performance: active stores, revenue per store, orders, margin, region and channel, payments, store detail.

MODEL
Sales fact linked to Customers, Products, Stores and Calendar dimensions through active many-to-one single-direction relationships. Power Query deduplicates the sales records, fills missing discounts with zero, and standardizes text. 17 DAX measures are provided in the semantic model and documentation/DAX_Measures.dax. DAX test queries and the relationship diagram are included.

VALIDATED TOTALS (2024–2025)
Raw rows: 6,020; clean sales lines: 6,000; unique orders: 3,558; units: 16,219.
Net revenue: 234,467,579.28; gross profit: 54,741,676.03; 2025 revenue growth: 42.12%.
Currency displayed as INR by assumption. Dataset is used as a sample portfolio dataset.

The project structure and data were checked programmatically. Power BI Desktop for Windows was not available here, so the native report has not been opened or rendered in Desktop.

REVISION 2: Corrected the three table visuals so all numeric measure columns are configured to display; columns are set to grow to fit.
