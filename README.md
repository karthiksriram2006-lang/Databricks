# SQL Practice Queries

## Overview

This project contains SQL practice questions and solutions using an `Employees` table. It is designed for beginners to practice SQL concepts such as `SELECT`, `WHERE`, `GROUP BY`, `HAVING`, `TOP`, `DISTINCT`, comparison operators, logical operators, `IN`, `BETWEEN`, and `LIKE`.

The project includes:

* Table creation script
* Sample employee data
* SQL queries for each topic
* Well-commented SQL code for easy understanding

## Table Structure

The project uses a table named `Employees` with the following columns:

| Column Name | Data Type   | Description         |
| ----------- | ----------- | ------------------- |
| emp_id      | INT         | Employee ID         |
| emp_name    | VARCHAR(50) | Employee Name       |
| department  | VARCHAR(50) | Department Name     |
| salary      | INT         | Employee Salary     |
| city        | VARCHAR(50) | City                |
| experience  | INT         | Years of Experience |

## SQL Topics Covered

* SELECT
* WHERE
* GROUP BY
* HAVING
* TOP
* DISTINCT
* Comparison Operators
* Logical Operators
* IN and NOT IN
* BETWEEN
* LIKE Operator

## Practice Questions

The project contains 50+ SQL practice questions covering:

* Displaying records
* Filtering data
* Grouping records
* Aggregate functions
* Sorting and selecting top records
* Removing duplicate values
* Using comparison operators
* Using logical operators
* Working with IN and NOT IN
* Using BETWEEN
* Pattern matching with LIKE

## Files

* `employees.sql` – Creates the Employees table and inserts sample data.
* `practice_queries.sql` – Contains all SQL practice queries with comments.

## How to Use

1. Create a new database.
2. Execute the `employees.sql` file to create the table and insert sample data.
3. Run the queries from `practice_queries.sql`.
4. Observe the output and modify the queries for additional practice.

## Learning Outcomes

After completing this project, you will be able to:

* Write basic SQL queries.
* Retrieve specific records using filters.
* Perform grouping and aggregation.
* Use aggregate functions such as SUM, AVG, COUNT, MAX, and MIN.
* Apply HAVING with GROUP BY.
* Use DISTINCT to remove duplicate values.
* Filter records using comparison and logical operators.
* Use IN, NOT IN, BETWEEN, and LIKE effectively.

## Database Compatibility

The queries are written for **SQL Server**.

If you are using **MySQL**, replace the `TOP` keyword with the `LIMIT` clause.

Example:

SQL Server

```sql
SELECT TOP 5 * FROM Employees ORDER BY salary DESC;
```

MySQL

```sql
SELECT * FROM Employees ORDER BY salary DESC LIMIT 5;
```

## Author

Karthik S

## License

This project is created for educational and practice purposes only.
