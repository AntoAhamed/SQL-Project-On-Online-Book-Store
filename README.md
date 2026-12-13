# Online Bookstore SQL Project

## Project Overview

This project focuses on managing and analyzing an Online Bookstore database using SQL. It involves creating a relational database, designing tables, importing datasets from CSV files, and executing SQL queries to extract meaningful business insights.

The project includes **20 SQL queries**, divided into 11 Basic SQL queries and 9 Advanced SQL queries, covering various database operations and data analysis techniques.

## Database Structure

The database consists of three relational tables:

### 1. Books Table

Stores information about books available in the online bookstore.

| Column | Description |
|---|---|
| Book_ID | Unique identifier for each book |
| Title | Title of the book |
| Author | Name of the book's author |
| Genre | Book category or genre |
| Published_Year | Year the book was published |
| Price | Price of the book |
| Stock | Available stock quantity |

### 2. Customers Table

Stores customer information.

| Column | Description |
|---|---|
| Customer_ID | Unique identifier for each customer |
| Name | Customer's name |
| Email | Customer's email address |
| Phone | Customer's phone number |
| City | Customer's city |
| Country | Customer's country |

### 3. Orders Table

Stores customer order and transaction information.

| Column | Description |
|---|---|
| Order_ID | Unique identifier for each order |
| Customer_ID | Reference to the customer who placed the order |
| Book_ID | Reference to the ordered book |
| Order_Date | Date of the order |
| Quantity | Number of books ordered |
| Total_Amount | Total amount of the order |

### Database Relationships

- **Books → Orders:** One book can appear in multiple orders.
- **Customers → Orders:** One customer can place multiple orders.
- **Orders:** Connects the Books and Customers tables through Customer_ID and Book_ID.

## Project Files

| File | Description |
|---|---|
| `Books.csv` | Dataset containing book information. |
| `Customers.csv` | Dataset containing customer information. |
| `Orders.csv` | Dataset containing order information. |
| `Online_Bookstore.sql` | SQL script containing database creation, table creation, CSV import instructions, and all 20 SQL queries. |

## SQL Queries & Concepts

### Basic SQL Queries (11)

- SELECT and DISTINCT
- WHERE conditions
- ORDER BY
- Aggregate Functions (COUNT, SUM, AVG, MIN, MAX)
- GROUP BY and HAVING
- JOIN operations
- Data filtering and sorting

### Advanced SQL Queries (9)

- Subqueries
- Common Table Expressions (CTEs)
- Window Functions
- Ranking Functions
- Self Joins
- Advanced data filtering and analysis

## Project Workflow

1. **Database Creation:** Created the Online Bookstore database.
2. **Table Creation:** Designed three relational tables: Books, Customers, and Orders.
3. **Data Import:** Imported data from three CSV files into their respective tables.
4. **Basic SQL Analysis:** Executed 11 basic SQL queries to retrieve and analyze data.
5. **Advanced SQL Analysis:** Executed 9 advanced SQL queries to perform more complex data analysis.

## Tools & Technologies

- **Database Management System:** [Add your DBMS]
- **Query Language:** SQL
- **Data Format:** CSV

## Learning Outcomes

Through this project, I gained practical experience in:

- Creating and managing relational databases.
- Designing database tables and understanding relationships.
- Importing and managing CSV datasets.
- Writing basic and advanced SQL queries.
- Using JOINs, Subqueries, CTEs, and Window Functions.
- Analyzing bookstore data to extract meaningful business insights.

## Author

**Anto Ahamed**

GitHub: [AntoAhamed](https://github.com/AntoAhamed)