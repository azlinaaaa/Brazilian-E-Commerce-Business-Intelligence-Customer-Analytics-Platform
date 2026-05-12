# Brazilian E-Commerce Business Intelligence & Customer Analytics Platform

# 1. Project Overview

Background

This project analyzes the Brazilian E-Commerce Public Dataset by Olist to uncover business insights related to:

* Sales performance
* Customer behavior
* Delivery efficiency
* Seller performance
* Product category trends
* Customer satisfaction
* Payment analytics

The project simulates a real-world e-commerce analytics environment commonly used by:

* Data Analysts
* Business Intelligence Analysts
* Data Scientists
* Product Analysts
* Operations Analysts



# 2. Business Problem

Olist is experiencing:

* Delayed deliveries
* Customer dissatisfaction
* Revenue inconsistency
* Seller performance imbalance
* Inefficient logistics
* High cancellation rates

Management requires a centralized analytics solution to:

* Monitor KPIs
* Improve delivery performance
* Identify top-performing products
* Understand customer behavior
* Reduce negative reviews
* Increase operational efficiency



# 3. Project Objectives

### Business Objectives

* Analyze sales growth trends
* Identify high-performing sellers
* Detect causes of negative reviews
* Analyze delivery delays
* Understand customer purchase patterns
* Improve customer satisfaction

### Technical Objectives

* Build relational database schema
* Perform advanced SQL analysis
* Create KPI dashboards
* Develop analytical reports
* Generate actionable recommendations

# 5. Dataset Information

Brazilian E-Commerce Public Dataset by Olist

https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce

## Main Tables

| Table                             | Description                 |
| --------------------------------- | --------------------------- |
| customers                         | Customer information        |
| orders                            | Order information           |
| order_items                       | Product purchased           |
| order_payments                    | Payment information         |
| order_reviews                     | Customer reviews            |
| products                          | Product details             |
| sellers                           | Seller information          |
| geolocation                       | Customer & seller locations |
| product_category_name_translation | Category translations       |


# 6. Database Schema Design

## Main Relationships

### customers

* customer_id (PK)
* customer_unique_id

### orders

* order_id (PK)
* customer_id (FK)

### order_items

* order_id (FK)
* product_id (FK)
* seller_id (FK)

### products

* product_id (PK)

### sellers

* seller_id (PK)

### order_reviews

* order_id (FK)

### order_payments

* order_id (FK)

---

# 7. ERD Relationship Flow

customers
→ orders
→ order_items
→ products
→ sellers

orders
→ order_payments
→ order_reviews



# 8. SQL Database Setup

## Create Database

```sql
CREATE DATABASE olist_project;
USE olist_project;
```

---

## Example Table Creation

```sql
CREATE TABLE customers (
    customer_id VARCHAR(50) PRIMARY KEY,
    customer_unique_id VARCHAR(50),
    customer_zip_code_prefix INT,
    customer_city VARCHAR(100),
    customer_state VARCHAR(10)
);
```

---

## Orders Table

```sql
CREATE TABLE orders (
    order_id VARCHAR(50) PRIMARY KEY,
    customer_id VARCHAR(50),
    order_status VARCHAR(50),
    order_purchase_timestamp DATETIME,
    order_approved_at DATETIME,
    order_delivered_carrier_date DATETIME,
    order_delivered_customer_date DATETIME,
    order_estimated_delivery_date DATETIME,

    FOREIGN KEY (customer_id)
    REFERENCES customers(customer_id)
);
```

---

# 9. Data Cleaning

## Tasks Performed

### Remove Null Values

```sql
SELECT *
FROM orders
WHERE order_delivered_customer_date IS NULL;
```

### Check Duplicate Orders

```sql
SELECT order_id, COUNT(*)
FROM orders
GROUP BY order_id
HAVING COUNT(*) > 1;
```

### Convert Date Format

```sql
SELECT DATE(order_purchase_timestamp)
FROM orders;
```

---

# 10. Exploratory Data Analysis (EDA)

## Case Study 1: Monthly Revenue Trend

How does revenue change over time?

### SQL Query

```sql
SELECT
    YEAR(o.order_purchase_timestamp) AS year,
    MONTH(o.order_purchase_timestamp) AS month,
    ROUND(SUM(op.payment_value),2) AS revenue
FROM orders o
JOIN order_payments op
ON o.order_id = op.order_id
GROUP BY year, month
ORDER BY year, month;
```

### Insight

* Revenue increased significantly during holiday seasons.
* Strong growth observed in late 2017.

### Recommendation

* Increase marketing campaigns during peak seasons.
* Prepare inventory before holiday spikes.

---

# 11. Case Study 2: Top Product Categories

Which product categories generate the highest sales?

## SQL Query

```sql
SELECT
    p.product_category_name,
    COUNT(oi.order_id) AS total_orders,
    ROUND(SUM(oi.price),2) AS revenue
FROM order_items oi
JOIN products p
ON oi.product_id = p.product_id
GROUP BY p.product_category_name
ORDER BY revenue DESC
LIMIT 10;
```

## Insight

* Bed bath table category generated strong revenue.
* Health beauty products had high purchase frequency.

## Recommendation

* Focus promotions on high-demand categories.
* Expand inventory for top-performing products.

# 12. Case Study 3: Delivery Delay Analysis

Do delivery delays affect customer satisfaction?

## SQL Query

```sql
SELECT
    r.review_score,
    AVG(DATEDIFF(
        o.order_delivered_customer_date,
        o.order_estimated_delivery_date
    )) AS avg_delay_days
FROM orders o
JOIN order_reviews r
ON o.order_id = r.order_id
WHERE o.order_delivered_customer_date IS NOT NULL
GROUP BY r.review_score
ORDER BY r.review_score;
```

## Insight

* Lower review scores strongly correlate with late deliveries.
* Customers giving 1-star reviews experienced the longest delays.

## Recommendation

* Improve logistics tracking.
* Prioritize high-delay regions.
* Optimize shipping partners.

---

# 13. Case Study 4: Seller Performance

## Business Question

Which sellers contribute the most revenue?

## SQL Query

```sql
SELECT
    seller_id,
    COUNT(order_id) AS total_orders,
    ROUND(SUM(price),2) AS revenue
FROM order_items
GROUP BY seller_id
ORDER BY revenue DESC
LIMIT 10;
```

## Insight

* Small number of sellers contribute majority of revenue.
* Some sellers have high revenue but poor review scores.

## Recommendation

* Reward top-performing sellers.
* Monitor seller service quality.


# 14. Case Study 5: Customer Segmentation

Who are the most valuable customers?

## SQL Query

```sql
SELECT
    c.customer_unique_id,
    COUNT(o.order_id) AS total_orders,
    ROUND(SUM(op.payment_value),2) AS total_spending
FROM customers c
JOIN orders o
ON c.customer_id = o.customer_id
JOIN order_payments op
ON o.order_id = op.order_id
GROUP BY c.customer_unique_id
ORDER BY total_spending DESC
LIMIT 20;
```

## Insight

* Repeat customers contribute significantly to revenue.
* High-value customers should be retained.

## Recommendation

* Introduce loyalty programs.
* Offer personalized promotions.

# 15. Case Study 6: Payment Analysis

Which payment methods are most popular?

## SQL Query

```sql
SELECT
    payment_type,
    COUNT(*) AS total_transactions,
    ROUND(SUM(payment_value),2) AS total_payment
FROM order_payments
GROUP BY payment_type
ORDER BY total_payment DESC;
```

## Insight

* Credit card dominates transactions.
* Installment payments are commonly used.

## Recommendation

* Optimize credit card checkout experience.
* Promote installment flexibility.

# 16. Advanced SQL Analysis

## Top 5 States by Revenue

```sql
SELECT
    c.customer_state,
    ROUND(SUM(op.payment_value),2) AS revenue
FROM customers c
JOIN orders o
ON c.customer_id = o.customer_id
JOIN order_payments op
ON o.order_id = op.order_id
GROUP BY c.customer_state
ORDER BY revenue DESC
LIMIT 5;
```

---

## Average Delivery Time

```sql
SELECT
    ROUND(AVG(DATEDIFF(
        order_delivered_customer_date,
        order_purchase_timestamp
    )),2) AS avg_delivery_days
FROM orders
WHERE order_delivered_customer_date IS NOT NULL;
```

---

## Cancellation Rate

```sql
SELECT
    order_status,
    COUNT(*) AS total_orders,
    ROUND(COUNT(*) * 100.0 /
    (SELECT COUNT(*) FROM orders),2) AS percentage
FROM orders
GROUP BY order_status;
```

# 17. KPI Metrics

## Main KPIs

| KPI                   | Formula                            |
| --------------------- | ---------------------------------- |
| Total Revenue         | SUM(payment_value)                 |
| Total Orders          | COUNT(DISTINCT order_id)           |
| Average Order Value   | Revenue / Orders                   |
| Delivery Delay Rate   | Late Deliveries / Total Deliveries |
| Customer Satisfaction | AVG(review_score)                  |
| Repeat Customer Rate  | Repeat Customers / Total Customers |

# 18. GitHub Repository Structure

```text
Brazilian-Ecommerce-Analytics/
│
├── Dataset/
├── SQL/
│   ├── database_setup.sql
│   ├── data_cleaning.sql
│   ├── business_analysis.sql
│
├── PowerBI/
│   ├── dashboard.pbix
│
├── Images/
│   ├── dashboard_preview.png
│   ├── erd_diagram.png
│
├── README.md
└── insights_report.pdf
```

# 19. Final Conclusion

This project demonstrates practical business intelligence and analytics skills through:

* SQL database management
* Relational schema design
* Data cleaning

The project reflects real-world analytical workflows used in modern data analyst and business intelligence roles.
