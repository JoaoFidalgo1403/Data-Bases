# Databases: Online Store Information System

Project for the **Databases (BD)** course at Instituto Superior Técnico, 2022/2023.

A database for **JIMEI**, a fictional online store, built from scratch over three deliveries: an entity–relationship model, its translation into a **PostgreSQL** schema with SQL queries, and finally integrity constraints, analytical queries, indexes and a **Flask** web app on top of the database.

<p align="center">
  <img src="docs/web-app.png" alt="JIMEI web app" width="900">
</p>
<p align="center"><em>The web app: main menu, product catalogue and an order's details.</em></p>

## Course Objectives

- Learn how to design and analyse databases, with a focus on the relational model
- Cover logical database design (schemas) and implementation, and transaction processing
- Get an overview of unstructured and semi-structured data, decision support and data mining
- Understand the basic concepts behind designing and building an information system
- Design a practical information system as a team project

## Part 1: Entity–Relationship Model

The store's domain modelled as an **ER diagram**: customers, orders and sales, products and suppliers, employees, departments and workplaces (offices and warehouses), and payment methods.

<p align="center">
  <img src="docs/er-model.png" alt="Entity-relationship model" width="620">
</p>

It also lists the **integrity constraints** the diagram can't express, such as "a customer can only pay for their own orders" and "an employee works at a workplace only if they belong to a department".

## Part 2: Relational Model and SQL

- Translated the ER model into a **relational schema**, noting which constraints couldn't be carried over
- Wrote queries in **relational algebra**
- Implemented the schema in **SQL** (`CREATE TABLE` with primary, foreign and unique keys) and filled it with sample data
- Answered questions about the data with **SQL queries**

## Part 3: Constraints, Analytics and Application

Built on a schema of 14 tables (customers, orders, payments, employees, workplaces, products, suppliers, deliveries, …).

**Integrity constraints:**
- No employee can be under 18 (a `CHECK` constraint)
- A workplace must be either an office or a warehouse, never both (**triggers** written in PL/pgSQL)
- Every order must contain at least one product (a **trigger**)

**SQL queries**, for example:
- The customers with the highest total value of paid orders
- The employees who processed orders on every day of 2022 that had orders (relational division)
- How many orders were placed but not paid in each month of 2022

**A view** (`product_sales`) that brings together each sale's product, quantity, price, date parts and city, used as the base for analytics.

**OLAP queries** using `GROUPING SETS`, for example total sales per product in 2022, overall and broken down by city, month, day of the month and day of the week.

**Indexes:** which index types (**B-tree** or **hash**) to create, on which attributes, to speed up given queries, with the reasoning behind each choice.

**Web app**, written in Python with **Flask** and **psycopg**, using a connection pool:
- **Products:** list, create and edit products
- **Suppliers** and **Customers:** list, create and delete
- **Orders:** list and delete all orders
- **Customer orders:** a customer's view (a simple login by customer number) to see their orders, check each one's items and total, place new orders and pay

## Running the Web App

Requires PostgreSQL and Python 3.

1. Create a database and load the schema, the sample data and the constraints from `db-03.ipynb` (sections 0, 1 and 3).
2. Set `DATABASE_URL` at the top of `web/app.py` to point to your database.
3. Install the dependencies and start the app:

```bash
cd web
pip install -r requirements.txt
flask --app app run
```

Then open `http://127.0.0.1:5000`.

## Repository Structure

```
db-01.pdf      # Part 1: ER model and integrity constraints (Portuguese)
db-02.ipynb    # Part 2: relational model, relational algebra, schema and SQL queries
db-03.ipynb    # Part 3: constraints, SQL queries, view, OLAP, indexes and app notes
web/           # Part 3: Flask web app (app.py, HTML templates, CSS)
```

## Authors

Group 55
- João Fidalgo
- José Lopes
- Rodrigo Friães
