# 🛒 Grocery Store Management System – SQL Project

## 📌 Project Overview

The **Grocery Store Management System** is a SQL-based data analysis project that simulates real-world retail operations. It focuses on designing a relational database and extracting meaningful insights from transactional data involving customers, products, suppliers, employees, and orders.

This project demonstrates how structured data can be transformed into actionable business insights using SQL queries and relational modeling techniques.

---

## 🎯 Objectives

The primary objectives of this project are:

* To design a normalized relational database for a grocery store
* To perform data analysis using SQL queries
* To understand customer purchasing behavior
* To evaluate product performance and sales trends
* To analyze employee contributions to business operations
* To derive insights that support data-driven decision-making

---

## 🏪 Domain Understanding

The retail and grocery domain involves managing multiple interconnected entities such as:

* Customers placing orders
* Employees processing transactions
* Suppliers providing products
* Products categorized for better organization

Efficient data handling in this domain helps businesses:

* Track revenue and sales performance
* Monitor inventory and product demand
* Identify top customers and suppliers
* Improve operational efficiency

---

## 🗂 Database Design

The system is built using a relational database consisting of the following tables:

* **supplier** – Stores supplier details
* **categories** – Defines product categories
* **employees** – Stores employee information
* **customers** – Contains customer data
* **products** – Holds product details including price and category
* **orders** – Records customer orders
* **order_details** – Stores item-level order information

### 🔗 Relationships

* One-to-Many: Supplier → Products
* One-to-Many: Category → Products
* One-to-Many: Customer → Orders
* One-to-Many: Employee → Orders
* One-to-Many: Orders → Order Details
* One-to-Many: Product → Order Details

---

## 🛠 Tools & Technologies

* SQL
* MySQL Workbench 8.0 CE
* CSV Dataset

---

## 📊 Data Analysis Approach

The project involves writing SQL queries to analyze data across multiple dimensions:

### 🔹 Customer Analysis

* Identifying unique customers
* Finding top customers by spending
* Understanding purchasing patterns

### 🔹 Product Analysis

* Evaluating product performance
* Identifying best-selling products
* Analyzing category-wise trends

### 🔹 Sales Analysis

* Tracking total orders and revenue
* Identifying peak sales periods
* Analyzing monthly trends

### 🔹 Supplier Analysis

* Evaluating supplier contributions
* Identifying suppliers with highest revenue impact

### 🔹 Employee Performance

* Measuring employee productivity
* Identifying top-performing employees

---

## 📈 Key Outcomes

* Developed a structured relational database system
* Performed complex SQL queries using joins, aggregations, and filtering
* Extracted meaningful business insights from raw data
* Improved understanding of real-world data analysis in retail domain

---

## 🚀 Conclusion

This project highlights the power of SQL in managing and analyzing business data. It demonstrates how raw transactional data can be transformed into valuable insights that help organizations make informed decisions.

The project also strengthens core SQL skills such as database design, query optimization, and analytical thinking, making it highly relevant for data analyst and backend roles.

---
