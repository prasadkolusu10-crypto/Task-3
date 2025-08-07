##  Objective
The objective of this project is to practice and understand how to retrieve data from a MySQL database using the `SELECT` statement along with filtering, sorting, and limiting results.

---

##  Tools Used
- **MySQL
- **MySQL Workbench

---

##  Project Files
- `basic_select_queries.sql`: SQL script to create a table, insert data, and perform queries.
- `README.md`: This documentation file explaining the project and how to use it.

---

##  Database Schema
create database if not exists company;
use company;
create table if not exists employees (id int auto_increment primary key, first_name varchar(50), last_name varchar(50), department varchar(50), salary decimal(10,2), hire_date date);

**Table:** `employees`

| Column Name | Data Type     | Description            |
|-------------|---------------|------------------------|
| `id`        | INT (Primary Key, Auto Increment) | Employee ID |
| `first_name`| VARCHAR(50)   | First Name             |
| `last_name` | VARCHAR(50)   | Last Name              |
| `department`| VARCHAR(50)   | Department Name        |
| `salary`    | DECIMAL(10,2) | Employee Salary        |
| `hire_date` | DATE          | Date of Hiring         |

---

### 🔹 SELECT Queries

```sql
-- Select all columns
select * from employees;

-- Select specific columns
select first_name, salary from employees;
select * from employees where department = 'IT';
select * from employees where department = 'IT' AND salary < 400000;
select * from employees where department = 'HR' OR department = 'Finance';
select * from employees where last_name LIKE 'k%';
select * from employees where salary BETWEEN 50000 AND 55000;
select * from employees ORDER BY salary DESC;
select * from employees ORDER BY salary DESC LIMIT 2;
