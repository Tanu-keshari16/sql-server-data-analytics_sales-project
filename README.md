# SQL Server Data Analytics — Sales Project

This project uses SQL Server to explore sales data and turn it into a set of practical business reports. The scripts move from basic checks of the data to customer and product analysis, using joins, aggregates, date functions, window functions, and common table expressions.

## What’s in the project

- **Exploration:** inspect the database, dimensions, date ranges, and headline measures.
- **Sales analysis:** compare sales by category, customer, product, and time period; rank top and low performers; look at cumulative trends and each category’s share of sales.
- **Segmentation:** group customers by spending and history, and products by cost or sales performance.
- **Customer and product reports:** build views with metrics such as total sales, orders, recency, lifespan, and average spend or revenue.

## Repository layout

```text
scripts/
  01_database_exploration.sql
  02_dimensions_exploration.sql
  03_date_range_exploration.sql
  04_measures_exploration.sql
  05_magnitude_analysis.sql
  06_ranking_analysis.sql
  07_change_over_time_analysis.sql
  08_cumulative_analysis.sql
  09_performance_analysis.sql
  10_part_to_whole_analysis.sql
  11_data_segmentation.sql
  12_report_customers.sql
  13_report_products.sql

datasets/
  gold.dim_customers.csv
  gold.dim_products.csv
  gold.fact_sales.csv
  gold.report_customers.csv
  gold.report_products.csv
```

The `gold.*` CSVs are provided data files and report exports. The report scripts create SQL views named `gold.report_customers` and `gold.report_products`; the matching CSV files are handy for viewing the exported results without running the queries.

## Getting started

You’ll need SQL Server 2022 or newer and a client that supports SQL Server scripts, such as SQL Server Management Studio. SQL Server 2022 is needed for the `DATETRUNC` function used in the time-based analyses. The scripts also use `GO` batch separators.

1. Create or choose a database in SQL Server.
2. Import `gold.dim_customers.csv`, `gold.dim_products.csv`, and `gold.fact_sales.csv` as tables named `dim_customers`, `dim_products`, and `fact_sales` in a schema named `gold`. Keep the column names from the CSV headers so the queries can find them.
3. Open the scripts in `scripts/` and run them against that database. Start with `01_database_exploration.sql`, then work through the analyses in numerical order.
4. Run `12_report_customers.sql` and `13_report_products.sql` to create the customer and product report views.

The repository includes analysis and report scripts, but not a separate database-creation or CSV-import script. Set up the source tables before running the analysis queries.

## Notes on the reports

The customer report assigns **VIP**, **Regular**, and **New** segments based on customer lifespan and sales. The product report groups products as **High-Performer**, **Mid-Range**, or **Low-Performer** based on sales. These thresholds are defined in the SQL views, so adjust them in the corresponding report script if your analysis calls for different definitions.
