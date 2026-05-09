# Supply-Chain-SQL-Project
Supply Chain Database Analysis using MySQL
# Supply Chain SQL Project

## Project Overview
This project focuses on analyzing a Supply Chain Database using MySQL.  
The project explores customer behavior, supplier performance, product demand, and order trends using structured SQL queries.

The project is divided into 4 SQL difficulty levels:
- Basic Queries
- Intermediate Queries
- Advanced Queries
- Expert-Level Business Analysis

---

## Database Summary

| Entity | Count |
|--------|-------|
| Orders | 830 |
| Customers | 91 |
| Products | 78 |
| Suppliers | 29 |

---

## Database Tables

- Customers
- Suppliers
- Products
- Orders
- OrderItem

---

## Tools & Technologies

- MySQL
- MySQL Workbench
- GitHub
- SQL Window Functions
- CTEs
- Joins & Aggregations

---

## SQL Concepts Used

### Basic SQL
- SELECT
- WHERE
- ORDER BY
- GROUP BY
- HAVING

### Intermediate SQL
- JOINs
- Aggregations
- LIMIT
- Window Functions

### Advanced SQL
- CTEs
- Subqueries
- Complex JOINs

### Expert-Level Analysis
- Revenue Analysis
- Savings Calculation
- Product Demand Analysis
- Supplier Performance Tracking

---

## Key Business Insights

- USA and Germany have the highest customer count.
- Supplier ID 12 supplies the highest number of products.
- Côte de Blaye is the most expensive product.
- Customer #63 is the top spender.
- Peak order volume occurred in December 2013.

---

## Sample SQL Queries

### Top Customers by Spending

```sql
SELECT customerid,
SUM(totalamount) AS total_spent
FROM orders
GROUP BY customerid
ORDER BY total_spent DESC;
```

### Product Demand Ranking

```sql
SELECT productid,
SUM(quantity) AS total_quantity,
RANK() OVER (ORDER BY SUM(quantity) DESC) AS product_rank
FROM orderitem
GROUP BY productid;
```

---

## Project Structure

```text
Supply-Chain-SQL-Project/
│
├── README.md
├── supply_chain_project.sql
├── supply_chain_presentation.pdf
└── screenshots/
```

---

## Learning Outcomes

Through this project, I learned:
- Relational Database Design
- SQL Query Optimization
- Business Data Analysis
- Window Functions & CTEs
- Real-world Supply Chain Analytics

---

## Author

Kritvi Kumari
