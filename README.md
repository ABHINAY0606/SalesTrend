# Task 6 – Sales Trend Analysis Using Aggregations

## Objective
Analyze monthly revenue and order volume using the **Bike Store** database.

## Dataset
- **orders** (order_id, order_date)
- **order_items** (order_id, quantity, list_price, discount)

## SQL Queries
1. **Monthly Revenue & Order Volume**
   - Groups sales by `YEAR` and `MONTH`
   - Calculates:
     - `total_revenue` = `SUM(quantity * list_price * (1 - discount))`
     - `order_volume` = `COUNT(DISTINCT order_id)`

2. **Top 3 Months by Revenue**
   - Sorts results by revenue in descending order
   - Limits to top 3 months

## Example Output

### Monthly Revenue & Order Volume
![Monthly Revenue and Order Volume](screenshots/Monthly_Revenue_and_Order_Volume.png)

### Top 3 Months by Revenue
![Top 3 Months by Revenue](screenshots/top_3_months_revenue.png)


## How to Run
```sql
SOURCE sql/monthly_sales_trend.sql;
