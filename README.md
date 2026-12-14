
diff --git a/root/Ecommerce_Sales_Analysis_SQL/README.md b/root/Ecommerce-Sales-Analysis-SQL/README.md
create file mode 100644
index 0000000..0000000
--- a/dev/null
+++ b/root/Ecommerce-Sales-Analysis-SQL/README.md
copilot:whole-file-v1
@@ -1,0 +1,115 @@
+# E-Commerce Sales Analysis Using SQL
+
+SQL-based analysis of a fictional e-commerce dataset, developed as **Task 3 of the Elevate Labs Data Analyst Internship**. The project explores customer, product, order, and revenue data using SQLite and 35 analysis queries.
+
+## Dataset
+
+The SQLite database contains 11 customers, 10 products, 15 orders, and 26 order items.
+
+| Table | Key fields |
+|---|---|
+| `Customers` | `customer_id`, `customer_name`, `city`, `email` |
+| `Products` | `product_id`, `product_name`, `category`, `price` |
+| `Orders` | `order_id`, `customer_id`, `order_date`, `status` |
+| `Order_Items` | `item_id`, `order_id`, `product_id`, `quantity` |
+
+```text
+Customers ──< Orders ──< Order_Items >── Products
+```
+
+The `Sales_Analysis` view joins delivered orders with customer, product, and item data. It also calculates revenue as `price * quantity`.
+
+## Key Results
+
+Using delivered orders only:
+
+- **Revenue:** 368,100
+- **Delivered orders:** 11
+- **Units sold:** 45
+- **Average order value:** 33,463.64
+- **Top category:** Electronics (295,000 revenue)
+- **Top product:** Laptop (165,000 revenue)
+
+## Analysis Covered
+
+- Data retrieval, filtering, sorting, and aggregation
+- Customer and order counts by city or status
+- Top products and categories
+- Revenue by product, category, month, and city
+- Top customers by spending
+- Inner, left, and right joins
+- Subqueries and NULL handling
+- A reusable delivered-sales view
+- Indexes and `EXPLAIN QUERY PLAN`
+- Average Order Value (AOV) and Average Revenue Per User (ARPU)
+
+## Repository Files
+
+| File | Purpose |
+|---|---|
+| `ecommerce.db` | Ready-to-use SQLite database |
+| `ecommerce_database.sql` | SQL dump with schema and sample data |
+| `SQL_Analysis_Queries.sql` | 35 standalone SQL analysis queries |
+| `Task_3_SQL_Data_Analysis.ipynb` | Python/Pandas notebook with the complete workflow |
+| `screenshots/` | Output screenshots for the SQL queries |
+
+## Getting Started
+
+### Option 1: SQLite CLI
+
+Install SQLite for your operating system, then run:
+
+```bash
+sqlite3 ecommerce.db
+```
+
+Load the saved database from SQL instead:
+
+```bash
+sqlite3 ecommerce.db < ecommerce_database.sql
+```
+
+Execute the analysis queries:
+
+```bash
+sqlite3 -header -column ecommerce.db < SQL_Analysis_Queries.sql
+```
+
+### Option 2: Python
+
+```bash
+python3 -m venv .venv
+source .venv/bin/activate
+pip install pandas jupyter
+jupyter notebook Task_3_SQL_Data_Analysis.ipynb
+```
+
+The notebook connects directly to `ecommerce.db`, runs the queries with Pandas, and recreates the SQL dump.
+
+## Example Query
+
+```sql
+SELECT
+    p.category,
+    SUM(p.price * oi.quantity) AS revenue
+FROM Products p
+JOIN Order_Items oi ON p.product_id = oi.product_id
+JOIN Orders o ON oi.order_id = o.order_id
+WHERE o.status = 'Delivered'
+GROUP BY p.category
+ORDER BY revenue DESC;
+```
+
+## Tools
+
+- SQLite
+- SQL
+- Python
+- Pandas
+- Jupyter Notebook
+
+## Author
+
+**Darshan R N**
+
+B.Tech – Computer Science and Engineering (AI & ML)
