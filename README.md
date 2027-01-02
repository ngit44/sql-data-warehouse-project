# SQL Data Warehouse for Sales Analytics

## Business Problem

**Which product categories generated the most revenue each month, and where did those sales come from?**

CRM records each order line, but ERP holds the product categories and customer countries. Analysts working from the six CSV exports have to reconcile identifiers, choose between product versions, and resolve conflicting sales amounts before they can compare markets. Counting rows as orders also overstates demand when an order contains multiple products.

This SQL Server warehouse applies those rules once and gives analysts three shared views for sales reporting.

## Architecture

The warehouse follows the medallion architecture. Two T-SQL stored procedures load and clean the data. The Gold layer exposes the results as a star schema.

```mermaid
flowchart LR
    CRM["CRM · 3 CSV files"] --> B["Bronze<br/>6 source tables"]
    ERP["ERP · 3 CSV files"] --> B
    B --> S["Silver<br/>6 cleaned tables"]
    S --> C["gold.dim_customers"]
    S --> P["gold.dim_products"]
    S --> F["gold.fact_sales"]
    C -->|customer_key| F
    P -->|product_key| F
```

## Engineering Solution

| Layer | Processing | Implementation |
| --- | --- | --- |
| Bronze | Loads each CSV into a separate table with `BULK INSERT`, skipping the header row. | [Tables](scripts/bronze/ddl_bronze.sql) · [Loader](scripts/bronze/proc_load_bronze.sql) |
| Silver | Keeps the latest customer record per ID, standardizes codes and dates, derives product end dates, and recalculates inconsistent sales amounts. | [Tables](scripts/silver/ddl_silver.sql) · [Loader](scripts/silver/proc_load_silver.sql) |
| Gold | Combines CRM and ERP attributes and links sales lines to customer and product dimensions. | [Reporting views](scripts/gold/ddl_gold.sql) |

### Source files

| Source | File | Contents |
| --- | --- | --- |
| CRM | [cust_info.csv](datasets/source_crm/cust_info.csv) | Customer identifiers, names, and account creation dates |
| CRM | [prd_info.csv](datasets/source_crm/prd_info.csv) | Product descriptions, costs, and effective dates |
| CRM | [sales_details.csv](datasets/source_crm/sales_details.csv) | Order lines, dates, quantities, prices, and sales amounts |
| ERP | [CUST_AZ12.csv](datasets/source_erp/CUST_AZ12.csv) | Birthdates and gender |
| ERP | [LOC_A101.csv](datasets/source_erp/LOC_A101.csv) | Customer countries |
| ERP | [PX_CAT_G1V2.csv](datasets/source_erp/PX_CAT_G1V2.csv) | Product categories, subcategories, and maintenance flags |

### Reporting model

| View | One row represents | How to use it |
| --- | --- | --- |
| `gold.fact_sales` | A sales order line | Sum `sales_amount` for revenue or count distinct `order_number` values for orders. |
| `gold.dim_customers` | A customer enriched with ERP data | Join on `customer_key` to analyze sales by country or customer. |
| `gold.dim_products` | A current product record | Join on `product_key` to analyze sales by category or product line. |

The product view excludes historical versions, so past sales reflect current product attributes. Both dimensions generate keys with `ROW_NUMBER()`. These keys can change when source records change. Use them to join the views within the same refresh.

## Data Quality

The CRM sales file contains **23 lines** that meet the Silver rule for recalculating sales and **19 lines** without an eight-digit order date. Silver uses quantity times the absolute unit price to correct sales amounts. It sets malformed order dates to `NULL`, keeping the lines available for overall totals while excluding them from the monthly report below.

Run both scripts against `DataWarehouse` after each refresh.

- [Silver checks](tests/quality_checks_silver.sql) flag missing or duplicate identifiers, extra spaces, invalid dates, and inconsistent sales values. Review distinct-value lists for unexpected codes.
- [Gold checks](tests/quality_checks_gold.sql) flag duplicate dimension keys and sales lines with no matching customer or product. All three queries should return zero rows.

Check that each view contains data as well. Empty views can pass the exception checks.

```sql
SELECT 'Customers' AS entity, COUNT_BIG(*) AS row_count FROM gold.dim_customers
UNION ALL
SELECT 'Products', COUNT_BIG(*) FROM gold.dim_products
UNION ALL
SELECT 'Sales lines', COUNT_BIG(*) FROM gold.fact_sales;
```

## Results

The supplied [CRM sales export](datasets/source_crm/sales_details.csv) contains **60,398 order lines across 27,659 distinct orders**. Use these source counts to check the loaded warehouse. An increase in lines with an unchanged order count can indicate that a dimension join duplicated sales.

```sql
SELECT COUNT_BIG(*) AS sales_lines,
       COUNT(DISTINCT order_number) AS orders,
       COUNT_BIG(*) - COUNT_BIG(order_date) AS undated_lines
FROM gold.fact_sales;
```

### Monthly category performance

**Which product categories generated the most revenue each month?** This query ranks categories by monthly sales and includes units sold. The left join keeps sales with missing category information visible.

```sql
WITH monthly_sales AS (
    SELECT
        DATEFROMPARTS(YEAR(f.order_date), MONTH(f.order_date), 1) AS sales_month,
        COALESCE(p.category, 'Unclassified') AS category,
        SUM(CAST(f.sales_amount AS decimal(19, 2))) AS revenue,
        SUM(f.quantity) AS units_sold
    FROM gold.fact_sales AS f
    LEFT JOIN gold.dim_products AS p ON p.product_key = f.product_key
    WHERE f.order_date IS NOT NULL
    GROUP BY
        DATEFROMPARTS(YEAR(f.order_date), MONTH(f.order_date), 1),
        COALESCE(p.category, 'Unclassified')
)
SELECT
    sales_month,
    DENSE_RANK() OVER (PARTITION BY sales_month ORDER BY revenue DESC) AS revenue_rank,
    category,
    revenue,
    units_sold
FROM monthly_sales
ORDER BY sales_month, revenue_rank, category;
```

## Business Value

- **Merchandising** can compare revenue rank with units sold to see whether a category leads on sales value, volume, or both.
- **Regional sales teams** can join `gold.dim_customers` on `customer_key` and group by country to identify markets driving each category's sales.
- **Reporting teams** can reconcile monthly revenue with overall sales by tracking undated lines separately. They can also use distinct order counts to calculate average order value consistently.

## Setup

Use a SQL Server development instance and a client that supports `GO` batch separators, such as SQL Server Management Studio (SSMS). Your SQL login needs permission to create the database and its objects and perform bulk imports.

### 1. Get the repository

```bash
git clone https://github.com/ngit44/sql-data-warehouse-project.git
cd sql-data-warehouse-project
```

### 2. Configure CSV access

In [proc_load_bronze.sql](scripts/bronze/proc_load_bronze.sql), replace all six occurrences of `C:\sql\dwh_project\01_datasets\` with the absolute path to the repository's `datasets\` directory. Keep the `source_crm` and `source_erp` subdirectories.

SQL Server reads the files on the database server. If you connect remotely, use a server-accessible location and grant the account performing the bulk import read access. On case-sensitive systems, match the ERP filenames shown above.

### 3. Create the database and objects

> [!WARNING]
> [init_database.sql](scripts/init_database.sql) disconnects active sessions, rolls back open transactions, and **drops the existing DataWarehouse database** before recreating it. Run it only on an instance where that database can be safely replaced. The Bronze and Silver table scripts also drop and recreate their tables.

Run the scripts in order. After step 1, select `DataWarehouse` as the active database in every query window.

| Step | Script | Result |
| --- | --- | --- |
| 1 | [init_database.sql](scripts/init_database.sql) | Database and three schemas |
| 2 | [ddl_bronze.sql](scripts/bronze/ddl_bronze.sql) | Source tables |
| 3 | [proc_load_bronze.sql](scripts/bronze/proc_load_bronze.sql) | Bronze load procedure with your CSV paths |
| 4 | [ddl_silver.sql](scripts/silver/ddl_silver.sql) | Cleaned tables |
| 5 | [proc_load_silver.sql](scripts/silver/proc_load_silver.sql) | Silver transformation procedure |
| 6 | [ddl_gold.sql](scripts/gold/ddl_gold.sql) | Customer, product, and sales views |

### 4. Load or refresh the data

Run each procedure separately. Start with Bronze.

```sql
USE DataWarehouse;
GO
EXEC bronze.load_bronze;
```

Check the **Messages** tab for errors before continuing. Both procedures print caught errors, so a completed batch alone does not confirm a successful load.

```sql
USE DataWarehouse;
GO
EXEC silver.load_silver;
```

For subsequent refreshes, update the CSV files and repeat step 4. Both procedures truncate and reload their tables. A failed run can leave a partial refresh. Correct the error and rerun the affected layer before proceeding. Gold views reflect the refreshed data automatically.
