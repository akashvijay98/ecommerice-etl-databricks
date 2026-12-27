# E-Commerce Sales Analytics Pipeline on Databricks

This batch ETL pipeline turns five raw CSV files into three reporting tables for an e-commerce sales dashboard. It helps analysts track daily revenue, identify top-selling products, and compare sales across customer countries.

**Dataset** · [Synthetic E-Commerce Database][dataset] by generaterealdata on Kaggle. The five files contain synthetic customer, order, order item, product, and payment records.

**Scale** · The [ingestion notebook](NoteBooks/01_bronze_ingestion.ipynb) recorded **407,500 source rows** in one run, including 90,000 orders and 200,000 order items.

**Tools** · Databricks, Python, PySpark, Spark SQL, Delta Lake, and Unity Catalog

![Databricks dashboard showing e-commerce sales analytics](SCREENSHOTS/DashBoardAnalytics.png)

## What the reports measure

The daily and country reports calculate revenue from full order totals. The product report calculates sales from the individual items in each order.

### Daily sales (`daily_sales`)

Each row shows how much revenue came from orders **placed on a given day**, how many distinct orders customers placed, and how many unique customers placed them. If one customer placed three orders that day and all three were delivered, the report counts **three orders and one customer**.

[View the daily revenue chart](SCREENSHOTS/DailyRevenue.png)

### Product performance (`product_performance`)

Each row identifies a product by ID, name, and category. **Units sold** adds up the quantities ordered across delivered orders. **Total sales** adds up the line totals for that product. Comparing these measures shows which products sell the most units and which generate the most sales value.

### Revenue by country (`country_revenue`)

Each row shows the **number of distinct delivered orders** and the **sum of their order totals** for customers in one country. The report uses the country listed in each customer’s profile. Comparing the two measures shows whether countries with the most orders also generate the most revenue.

## How the pipeline works

The pipeline uses a three-layer medallion architecture. Each notebook writes Delta tables that the next stage can query.

| Stage | What the notebook does | Output |
| --- | --- | --- |
| [1. Bronze · Ingestion](NoteBooks/01_bronze_ingestion.ipynb) | Reads CSV fields as strings from a Unity Catalog volume and adds the source filename and ingestion timestamp. | Five raw tables |
| [2. Silver · Data quality](NoteBooks/02_silver_transformation.ipynb) | Converts dates and amounts, standardizes status values, validates records, and removes duplicates by ID. | Five cleaned tables and a separate `invalid_orders` table |
| [3. Gold · Analytics](NoteBooks/03_gold_analytics.ipynb) | Uses Spark SQL to filter delivered orders, join related records, and aggregate sales by day, product, and country. | Three reporting tables |

The Silver notebook routes orders with missing IDs, missing dates, or missing or negative totals to `silver.invalid_orders` for review. It also filters out order items with nonpositive quantities or negative line totals. The saved run recorded **90,000 valid orders and 0 invalid orders**.

[View the Databricks job workflow](SCREENSHOTS/EcommerceETLPipelineJob.png)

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
