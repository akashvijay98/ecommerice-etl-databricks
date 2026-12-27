# E-Commerce Sales Analytics Pipeline on Databricks

This batch ETL pipeline turns five raw CSV files into three reporting tables for an e-commerce sales dashboard. It helps analysts track daily revenue, identify top-selling products, and compare sales across customer countries.

**Dataset** · [Synthetic E-Commerce Database][dataset] by generaterealdata on Kaggle. The five files contain synthetic customer, order, order item, product, and payment records.

**Scale** · The [ingestion notebook](NoteBooks/01_bronze_ingestion.ipynb) recorded **407,500 source rows** in one run, including 90,000 orders and 200,000 order items.

**Tools** · Databricks, Python, PySpark, Spark SQL, Delta Lake, and Unity Catalog

![Databricks dashboard showing e-commerce sales analytics](SCREENSHOTS/DashBoardAnalytics.png)

## What the reports measure

The dashboard summarizes **76,690 delivered orders** from the 90,000 orders in the synthetic dataset. The figures below match the dashboard screenshot.

| Dashboard metric | Value | How it’s calculated |
| --- | ---: | --- |
| Total Revenue | 43,819,055.79 | Sum of the order totals for all delivered orders |
| Total Orders | 76,690 | Count of distinct delivered order IDs |
| Average Order Value | 571.38 | Total revenue divided by the number of delivered orders |

### Daily sales trends

The chart compares daily revenue (blue, left axis) with the number of delivered orders (orange, right axis). Both measures use the date customers placed their orders. Revenue and order volume rose together near the end of 2024 and reached higher peaks in late 2025.

![Daily revenue and order volume from 2024 to 2026, showing two year-end spikes](SCREENSHOTS/DailyRevenue.png)

### Where revenue comes from

- **Top 10 Products by Revenue** ranks products by the sum of their line totals across delivered orders. Each product receives credit only for its share of each order. **Tundra Hydration Pack (Moss)** generated the most revenue, followed by **Summit Trail Runner (Sand)**.
- **Revenue by Country** groups full order totals by the country in each customer’s profile. The **United States** generated the most revenue, followed by the **United Kingdom** and **Canada**.

## How the pipeline works

The pipeline uses a three-layer medallion architecture. Each notebook writes Delta tables that the next stage can query.

| Stage | What the notebook does | Output |
| --- | --- | --- |
| [1. Bronze · Ingestion](NoteBooks/01_bronze_ingestion.ipynb) | Reads CSV fields as strings from a Unity Catalog volume and adds the source filename and ingestion timestamp. | Five raw tables |
| [2. Silver · Data quality](NoteBooks/02_silver_transformation.ipynb) | Converts dates and amounts, standardizes status values, validates records, and removes duplicates by ID. | Five cleaned tables and a separate `invalid_orders` table |
| [3. Gold · Analytics](NoteBooks/03_gold_analytics.ipynb) | Uses Spark SQL to filter delivered orders, join related records, and aggregate sales by day, product, and country. | Three reporting tables |

The Silver notebook routes orders with missing IDs, missing dates, or missing or negative totals to `silver.invalid_orders` for review. It also filters out order items with nonpositive quantities or negative line totals. The saved run recorded **90,000 valid orders and 0 invalid orders**.

### Databricks job run

The `ecommerce_etl_pipeline` job ran ingestion, transformation, and analytics in sequence on Databricks serverless compute. All three tasks succeeded in **1 minute 39 seconds** in the run shown below.

![Successful Databricks job run showing the three connected tasks and execution metrics](SCREENSHOTS/EcommerceETLPipelineJob.png)

## Run the pipeline

The repository includes the notebooks and example screenshots. Download the [dataset from Kaggle][dataset] and check that the five CSV files include the columns listed below.

| File | Columns used by the pipeline |
| --- | --- |
| `customers.csv` | `customer_id`, `signup_date`, `country` |
| `orders.csv` | `order_id`, `customer_id`, `order_date`, `total_amount`, `status` |
| `order_items.csv` | `order_item_id`, `order_id`, `product_id`, `quantity`, `line_total` |
| `products.csv` | `product_id`, `product_name`, `category`, `unit_price` |
| `payments.csv` | `payment_id`, `order_id`, `amount`, `paid_at`, `status` |

1. In a Databricks workspace with Unity Catalog, select the `workspace` catalog and create the `raw_data`, `bronze`, `silver`, and `gold` schemas if needed.
2. Create the `ecommerce_files` volume in `raw_data` and upload all five files to `/Volumes/workspace/raw_data/ecommerce_files/`.
3. Import the three [notebooks](NoteBooks/) and run them in order from Bronze to Silver to Gold. If using another catalog, update both the Python `CATALOG` values and the SQL references to `workspace`.
4. Review the Silver validation counts, then run the query below to see the five highest-revenue days.

**Reruns replace the target tables.** Use a dedicated catalog or schemas to avoid overwriting existing data.

```sql
SELECT order_day, total_revenue, total_orders, unique_customers
FROM workspace.gold.daily_sales
ORDER BY total_revenue DESC, order_day
LIMIT 5;
```

[dataset]: https://www.kaggle.com/datasets/generaterealdata/synthetic-ecommerce-database
