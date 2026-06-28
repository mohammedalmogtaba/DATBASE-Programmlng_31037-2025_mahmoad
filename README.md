# Database Programming Assignment 1

## Student Information
- Name: Mahmoud Mohammed  
- Student ID: [ضع رقمك الجامعي]  
- Course: Database Programming  
- Instructor: Eric Maniraguha  

---

# Business Problem

This project is a **Sales Management System** designed to manage customers, products, and orders.  
The system helps businesses track customer purchases, monitor products, and analyze sales performance.

---

# Database Schema

The database contains three related tables:

### 1. Customers
Stores customer information.

Fields:
- customer_id (Primary Key)
- customer_name
- city

### 2. Products
Stores product information.

Fields:
- product_id (Primary Key)
- product_name
- price

### 3. Orders
Stores customer orders.

Fields:
- order_id (Primary Key)
- customer_id (Foreign Key)
- product_id (Foreign Key)
- quantity
- order_date

---

# ER Diagram

Relationships:

- Customers → Orders = One to Many (1:M)  
- Products → Orders = One to Many (1:M)

Diagram:

Customers (1) --------< Orders >-------- (1) Products

---

# CTE Implementations

## 1. Simple CTE
Used to calculate total orders for each customer.

## 2. Multiple CTE
Used to combine customer information with order totals.

## 3. Recursive CTE
Used to generate sequence numbers.

## 4. CTE with Aggregation
Used to calculate total product sales.

## 5. CTE with JOIN
Used to combine data from multiple tables.

---

# Window Function Implementations

### Ranking Functions
- ROW_NUMBER()
- RANK()
- DENSE_RANK()
- PERCENT_RANK()

### Aggregate Functions
- SUM() OVER()
- AVG() OVER()
- MIN() OVER()
- MAX() OVER()

### Navigation Functions
- LAG()
- LEAD()

### Distribution Functions
- NTILE()
- CUME_DIST()

---

# Analysis and Findings

## Descriptive Analysis
Most customers purchased laptops more than other products.

## Diagnostic Analysis
Laptop sales are higher because customers prefer high-value products.

## Prescriptive Analysis
Increase laptop stock and provide discounts for low-selling products.

---

# References

- SQL Documentation  
- Oracle Database Documentation  
- Course Materials  

---

# Academic Integrity Statement

I confirm that this project is my own original work.  
I understand that copying work from others is considered academic misconduct according to university regulations.

---
