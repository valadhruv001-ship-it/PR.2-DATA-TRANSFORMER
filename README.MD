MySQL Data Transformer
📌 Project Overview

This project demonstrates fundamental and intermediate SQL concepts using MySQL. It focuses on database creation, table management, data manipulation, querying, joins, subqueries, date functions, string functions, window functions, and conditional statements.

The project uses a sample database named data_transformer containing three tables: customers, orders, and employees.

🛠️ Technologies Used
MySQL
SQL (Structured Query Language)
MySQL Workbench (Optional)
📂 Database Structure

Database Name: data_transformer

1. Customers Table

Stores customer information.

Column	Data Type	Description
CustomerID	INT	Primary Key, Auto Increment
FirstName	VARCHAR(50)	Customer first name
LastName	VARCHAR(50)	Customer last name
Email	VARCHAR(100)	Customer email
RegistrationDate	DATE	Customer registration date
2. Orders Table

Stores customer order information.

Column	Data Type	Description
OrderID	INT	Primary Key
CustomerID	INT	Customer reference
Orderdate	DATE	Order date
Totalamount	DECIMAL(10,2)	Total order amount
3. Employees Table

Stores employee information.

Column	Data Type	Description
EmployeeID	INT	Primary Key
FirstName	VARCHAR(50)	Employee first name
LastName	VARCHAR(50)	Employee last name
Department	VARCHAR(50)	Employee department
Hiredate	DATE	Employee hiring date
Salary	DECIMAL(10,2)	Employee salary
📚 SQL Concepts Covered
1. Database and Table Management
SHOW DATABASES
CREATE DATABASE
USE DATABASE
CREATE TABLE
2. Data Manipulation
INSERT INTO
SELECT
WHERE
3. SQL Joins
INNER JOIN
LEFT JOIN
RIGHT JOIN
FULL OUTER JOIN using UNION
4. Subqueries
IN operator
AVG() aggregate function
Nested SELECT statements
Finding customers with above-average orders
Finding employees earning above-average salaries
5. Date Functions
YEAR()
MONTH()
DATEDIFF()
DATE_FORMAT()
CURDATE()
6. String Functions
CONCAT()
REPLACE()
UPPER()
LOWER()
TRIM()
7. Window Functions
SUM() OVER()
Running Total
RANK()
8. Conditional Statements
CASE WHEN
Discount classification
Employee salary classification
📊 Sample Data

The project includes sample records:

2 customers
2 orders
2 employees

Sample customer names:

John Doe
Jane Smith

Sample employee names:

Mark Johnson
Susan Lee
🚀 How to Run the Project
Install MySQL Server.
Open MySQL Workbench or MySQL Command Line.
Create a new SQL query.
Copy the SQL script into the query editor.
Execute the script.
Run the SELECT statements to view the results.
🎯 Project Objectives
Understand relational database concepts.
Practice SQL queries and data retrieval.
Learn different types of SQL joins.
Work with subqueries and aggregate functions.
Perform date and string transformations.
Understand window functions and ranking.
Apply conditional logic using CASE statements.
👨‍💻 Author

Created as a hands-on MySQL practice project to strengthen SQL and database management skills.

📝 Conclusion

This project provides practical experience with MySQL and demonstrates how SQL can be used to manage, retrieve, transform, and analyze relational data.