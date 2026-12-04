# SQL Practice Assignment — Solutions

**SQL Dialect:** MySQL 8.0+    
**Total Questions:** 45

> Assume tables already exist with the given sample data whenever a question states so. All queries follow MySQL 8.0+ syntax.

---

## Q1–Q10: CREATE TABLE

### Q1 — College Course Catalog
```sql
CREATE TABLE courses (
    course_id INT,
    course_name VARCHAR(100),
    duration_months INT,
    course_fee DECIMAL(10, 2)
);
```
**Explanation:**  
Creates a table named `courses` with four columns based on the ER diagram: `course_id` and `duration_months` store whole numbers (`INT`), `course_name` stores text up to 100 characters (`VARCHAR(100)`), and `course_fee` stores money amounts with up to 10 digits total and 2 digits after the decimal point (`DECIMAL(10, 2)`).

---

### Q2 — Hospital Patient Records
```sql
CREATE TABLE patients (
    patient_id INT,
    patient_name VARCHAR(100),
    age INT,
    gender VARCHAR(20),
    city VARCHAR(50)
);
```
**Explanation:**  
Creates the `patients` table with five columns matching the ER diagram: `patient_id` and `age` use `INT` for whole numbers, while `patient_name`, `gender`, and `city` use `VARCHAR` with their respective maximum character lengths.

---

### Q3 — Employee Management
```sql
CREATE TABLE employees (
    employee_id INT PRIMARY KEY,
    employee_name VARCHAR(100),
    department VARCHAR(50),
    salary DECIMAL(10, 2)
);
```
**Explanation:**  
Creates the `employees` table and marks `employee_id` as the `PRIMARY KEY`, which guarantees that every employee has a unique, non-null ID.

---

### Q4 — Online Product Catalog
```sql
CREATE TABLE products (
    product_id INT PRIMARY KEY,
    product_name VARCHAR(100) NOT NULL,
    category VARCHAR(50),
    price DECIMAL(10, 2)
);
```
**Explanation:**  
Creates the `products` table with `product_id` as the `PRIMARY KEY` and adds `NOT NULL` on `product_name` so every product must have a name (matching the `NN` badge in the ER diagram).

---

### Q5 — Library Member Registration
```sql
CREATE TABLE library_members (
    member_id INT PRIMARY KEY,
    member_name VARCHAR(100) NOT NULL,
    email VARCHAR(150) NOT NULL UNIQUE,
    phone VARCHAR(15)
);
```
**Explanation:**  
Creates the `library_members` table where `member_id` is the `PRIMARY KEY`. Both `member_name` and `email` are required (`NOT NULL`), `email` is also `UNIQUE` so no two members can share an email address, and `phone` has no `NOT NULL` constraint so it stays optional.

---

### Q6 — Bank Account Management
```sql
CREATE TABLE bank_accounts (
    account_id INT PRIMARY KEY,
    customer_name VARCHAR(100) NOT NULL,
    account_number VARCHAR(20) NOT NULL UNIQUE,
    balance DECIMAL(12, 2),
    status VARCHAR(20) DEFAULT 'Active'
);
```
**Explanation:**  
Creates the `bank_accounts` table with `account_id` as the `PRIMARY KEY`, required `customer_name`, required and unique `account_number`, an optional `balance` (`DECIMAL(12, 2)` as shown in the ER diagram), and `status` which automatically defaults to `'Active'` when omitted.

---

### Q7 — Employee Attendance System
```sql
CREATE TABLE attendance (
    attendance_id INT PRIMARY KEY,
    employee_id INT NOT NULL,
    attendance_percentage DECIMAL(5, 2) CHECK (attendance_percentage >= 0 AND attendance_percentage <= 100),
    attendance_status VARCHAR(20) DEFAULT 'Present'
);
```
**Explanation:**  
Creates the `attendance` table with `attendance_id` as the `PRIMARY KEY` and `employee_id` as `NOT NULL`. The `CHECK` constraint enforces that `attendance_percentage` stays between `0` and `100` (inclusive), and `DEFAULT 'Present'` sets `attendance_status` to `'Present'` if no value is provided.

---

### Q8 — Customer and Order Management
```sql
CREATE TABLE customers (
    customer_id INT PRIMARY KEY,
    customer_name VARCHAR(100) NOT NULL,
    email VARCHAR(150) NOT NULL UNIQUE
);

CREATE TABLE orders (
    order_id INT PRIMARY KEY,
    customer_id INT NOT NULL,
    order_amount DECIMAL(10, 2) CHECK (order_amount >= 0),
    order_status VARCHAR(20) DEFAULT 'Pending',
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
);
```
**Explanation:**  
Creates `customers` first so `orders` can reference it. In `orders`, `customer_id` is `NOT NULL` and linked to `customers(customer_id)` using a `FOREIGN KEY` so every order belongs to an existing customer. `CHECK (order_amount >= 0)` prevents negative amounts, and `order_status` defaults to `'Pending'`.

---

### Q9 — Department and Employee Management
```sql
CREATE TABLE departments (
    department_id INT PRIMARY KEY,
    department_name VARCHAR(100) NOT NULL UNIQUE,
    location VARCHAR(100)
);

CREATE TABLE employees (
    employee_id INT PRIMARY KEY,
    employee_name VARCHAR(100) NOT NULL,
    email VARCHAR(150) NOT NULL UNIQUE,
    department_id INT NOT NULL,
    salary DECIMAL(10, 2) CHECK (salary >= 0),
    employment_status VARCHAR(20) DEFAULT 'Active',
    FOREIGN KEY (department_id) REFERENCES departments(department_id)
);
```
**Explanation:**  
Creates `departments` first with a unique `department_name` and optional `location`. Then creates `employees` with a unique `email`, a `CHECK` constraint ensuring `salary` is non-negative, a default `employment_status` of `'Active'`, and a `FOREIGN KEY` linking `department_id` to `departments(department_id)`.

---

### Q10 — Student Course Enrollment System
```sql
CREATE TABLE students (
    student_id INT PRIMARY KEY,
    student_name VARCHAR(100) NOT NULL,
    email VARCHAR(150) NOT NULL UNIQUE,
    age INT CHECK (age >= 17)
);

CREATE TABLE courses (
    course_id INT PRIMARY KEY,
    course_name VARCHAR(100) NOT NULL UNIQUE,
    duration_months INT CHECK (duration_months > 0)
);

CREATE TABLE enrollments (
    enrollment_id INT PRIMARY KEY,
    student_id INT NOT NULL,
    course_id INT NOT NULL,
    enrollment_status VARCHAR(20) DEFAULT 'Active',
    FOREIGN KEY (student_id) REFERENCES students(student_id),
    FOREIGN KEY (course_id) REFERENCES courses(course_id),
    UNIQUE (student_id, course_id)
);
```
**Explanation:**  
Creates `students` (with `age >= 17`) and `courses` (with `duration_months > 0`) before `enrollments`. The `enrollments` table connects students and courses via two foreign keys, uses `UNIQUE (student_id, course_id)` so the same student cannot enroll in the same course twice, and sets `'Active'` as the default `enrollment_status`.

---

## Q11–Q15: INSERT INTO

### Q11 — College Course Registration
```sql
INSERT INTO courses (course_id, course_name, duration_months, course_fee)
VALUES
    (101, 'Python Programming', 6, 25000.00),
    (102, 'Data Science', 8, 35000.00),
    (103, 'Machine Learning', 10, 45000.00);
```
**Explanation:**  
Inserts all three course records into the `courses` table in one `INSERT INTO` statement by listing the target columns and separating each row with a comma.

---

### Q12 — Hospital Patient Registration
```sql
INSERT INTO patients (patient_id, patient_name, age, gender, city)
VALUES
    (201, 'Arun Kumar', 35, 'Male', 'Chennai'),
    (202, 'Priya Sharma', 29, 'Female', 'Coimbatore'),
    (203, 'Karthik Raj', 42, 'Male', 'Madurai');
```
**Explanation:**  
Adds the three new patient rows into the `patients` table, matching each value to its corresponding column in order.

---

### Q13 — Employee Salary Records
```sql
INSERT INTO employees (employee_id, employee_name, department, salary)
VALUES
    (301, 'Meena Krishnan', 'HR', 42000.00),
    (302, 'Rahul Kumar', 'IT', 58000.00),
    (303, 'Divya Raj', 'Finance', 51000.00);
```
**Explanation:**  
Inserts three new employee rows into `employees`, giving each employee a unique `employee_id`, name, department, and salary.

---

### Q14 — Bank Account Registration
```sql
INSERT INTO bank_accounts (account_id, customer_name, account_number, balance)
VALUES
    (401, 'Suresh Kumar', 'ACC10001', 25000.00),
    (402, 'Anitha Devi', 'ACC10002', 45000.00),
    (403, 'Mohan Raj', 'ACC10003', 18000.00);
```
**Explanation:**  
Inserts the three bank accounts without mentioning the `status` column. Because `status` is omitted, MySQL automatically fills it with the table's default value (`'Active'`).

---

### Q15 — Student Course Enrollment
```sql
INSERT INTO students (student_id, student_name, email, age)
VALUES
    (501, 'Arun Prakash', 'arun@example.com', 20),
    (502, 'Kavya Devi', 'kavya@example.com', 19),
    (503, 'Rohit Kumar', 'rohit@example.com', 21);

INSERT INTO courses (course_id, course_name, duration_months)
VALUES
    (601, 'Python Programming', 6),
    (602, 'Data Science', 8);

INSERT INTO enrollments (enrollment_id, student_id, course_id)
VALUES
    (701, 501, 601),
    (702, 502, 601),
    (703, 503, 602);
```
**Explanation:**  
Inserts into `students` and `courses` first so that the referenced `student_id` and `course_id` values exist before inserting into `enrollments` (otherwise the foreign keys would reject the enrollments). Omitting `enrollment_status` lets MySQL apply the default `'Active'`.

---

## Q16–Q25: SELECT

### Q16 — Find Active Employees
```sql
SELECT employee_id, employee_name, department
FROM employees
WHERE status = 'Active';
```
**Explanation:**  
Selects only the `employee_id`, `employee_name`, and `department` columns from `employees` and uses `WHERE` to keep only rows whose `status` equals `'Active'`.

---

### Q17 — Find Employees from Selected Departments
```sql
SELECT employee_name, department, salary
FROM employees
WHERE department IN ('IT', 'Finance');
```
**Explanation:**  
Displays the name, department, and salary of employees where `department` matches any value inside `IN ('IT', 'Finance')`, which is a clean shorthand for `department = 'IT' OR department = 'Finance'`.

---

### Q18 — Find Products Within a Price Range
```sql
SELECT product_name, price
FROM products
WHERE price BETWEEN 1000.00 AND 5000.00;
```
**Explanation:**  
Uses `BETWEEN 1000.00 AND 5000.00` to find products whose `price` is at least `1000.00` and at most `5000.00` (both endpoints are included).

---

### Q19 — Find Customers by Name Pattern
```sql
SELECT customer_id, customer_name
FROM customers
WHERE customer_name LIKE 'A%';
```
**Explanation:**  
Uses `LIKE 'A%'` to match names starting with `A`. The `%` wildcard stands for zero or more characters following `A`.

---

### Q20 — Find Employees Within Salary Range and Department
```sql
SELECT employee_name, department, salary
FROM employees
WHERE department IN ('IT', 'Finance')
  AND salary BETWEEN 50000.00 AND 80000.00;
```
**Explanation:**  
Combines two conditions with `AND`: the employee must belong to `'IT'` or `'Finance'` **and** earn a `salary` from `50000.00` through `80000.00`.

---

### Q21 — Find Products by Category and Name Pattern
```sql
SELECT product_name, category, price
FROM products
WHERE category IN ('Laptop', 'Mobile')
  AND product_name LIKE '%Pro%';
```
**Explanation:**  
Filters for products in either `'Laptop'` or `'Mobile'` whose `product_name` contains `Pro` anywhere in the text (`%Pro%` allows characters both before and after `Pro`).

---

### Q22 — Find Orders Within Amount Range
```sql
SELECT order_id, customer_name, total_amount
FROM orders
WHERE order_year = 2025
  AND total_amount BETWEEN 2000.00 AND 10000.00;
```
**Explanation:**  
Selects `order_id`, `customer_name`, and `total_amount` for orders placed in `2025` whose `total_amount` is between `2000.00` and `10000.00` inclusive.

---

### Q23 — Find Customers by City and Name Pattern
```sql
SELECT customer_id, customer_name, city
FROM customers
WHERE city IN ('Chennai', 'Coimbatore')
  AND customer_name LIKE '%a';
```
**Explanation:**  
Filters for customers located in `'Chennai'` or `'Coimbatore'` whose `customer_name` ends with `a` (`%a` matches any characters followed by `a` at the end).

---

### Q24 — Find Employees Using Multiple Conditions
```sql
SELECT employee_name, department, experience_years, salary
FROM employees
WHERE department IN ('IT', 'Data Science', 'Engineering')
  AND experience_years BETWEEN 3 AND 8
  AND employee_name LIKE '%a%';
```
**Explanation:**  
Checks three conditions together using `AND`: the department is in the specified list, `experience_years` is from `3` to `8`, and `employee_name` contains the letter `a` anywhere (`'%a%'`).

---

### Q25 — Find Suitable Products for a Promotion
```sql
SELECT product_id, product_name, category, price
FROM products
WHERE category IN ('Electronics', 'Accessories', 'Computer')
  AND price BETWEEN 2000.00 AND 50000.00
  AND (product_name LIKE 'Smart%' OR product_name LIKE 'Pro%');
```
**Explanation:**  
Checks the category and price range, and uses parentheses around `(product_name LIKE 'Smart%' OR product_name LIKE 'Pro%')` so the `OR` is evaluated as a single group together with the other `AND` conditions.

---

## Q26–Q35: UPDATE

### Q26 — Correct Patient Contact Number
```sql
UPDATE patients
SET contact_number = '9876543212'
WHERE patient_id = 1003;
```
**Explanation:**  
Updates `contact_number` to `'9876543212'` only for the row where `patient_id` is `1003`, leaving all other patients unchanged.

---

### Q27 — Update Employee Department
```sql
UPDATE employees
SET department = 'Customer Success'
WHERE department = 'Support';
```
**Explanation:**  
Changes `department` to `'Customer Success'` for every employee currently assigned to `'Support'`.

---

### Q28 — Increase Product Price
```sql
UPDATE products
SET price = ROUND(price * 1.08, 2)
WHERE category = 'Laptop';
```
**Explanation:**  
Multiplies the current `price` by `1.08` (an 8% increase), rounds to 2 decimal places, and applies the change only to rows where `category = 'Laptop'`.

---

### Q29 — Update Delivery Charges
```sql
UPDATE orders
SET delivery_charge = 75.00
WHERE total_amount BETWEEN 1000.00 AND 5000.00;
```
**Explanation:**  
Sets `delivery_charge` to `75.00` for orders whose `total_amount` falls within `1000.00` to `5000.00` inclusive (`BETWEEN` includes both boundary values).

---

### Q30 — Upgrade Customer Membership
```sql
UPDATE customers
SET membership = 'Gold',
    discount = 15.00
WHERE total_spent >= 75000.00;
```
**Explanation:**  
Updates two columns at once (`membership` and `discount`) separated by a comma, affecting only customers who spent `75000.00` or more.

---

### Q31 — Update Library Book Availability
```sql
UPDATE books
SET available_copies = 5
WHERE category IN ('Programming', 'Database');
```
**Explanation:**  
Sets `available_copies` to `5` for every book whose `category` is either `'Programming'` or `'Database'`.

---

### Q32 — Update Employee Bonus
```sql
UPDATE employees
SET bonus = ROUND(salary * 0.10, 2)
WHERE experience_years BETWEEN 3 AND 6;
```
**Explanation:**  
Calculates 10% of each qualifying employee's `salary` (`salary * 0.10`), rounds to 2 decimal places, and stores it in `bonus` for employees with `3` to `6` years of experience (inclusive).

---

### Q33 — Update Flight Status
```sql
UPDATE flights
SET status = 'Delayed'
WHERE source_city IN ('Chennai', 'Coimbatore')
  AND status = 'Scheduled';
```
**Explanation:**  
Updates `status` to `'Delayed'` only when the flight departs from `'Chennai'` or `'Coimbatore'` **and** its current `status` is `'Scheduled'` (so flights with status `'Boarding'` are not touched).

---

### Q34 — Update Employee Designation and Salary
```sql
UPDATE employees
SET designation = 'Senior Software Engineer',
    salary = ROUND(salary * 1.12, 2)
WHERE designation = 'Software Engineer'
  AND experience_years >= 5;
```
**Explanation:**  
Promotes employees who currently hold the `'Software Engineer'` title and have at least 5 years of experience by updating their `designation` and increasing their `salary` by 12% (`salary * 1.12`).

---

### Q35 — Update Product Stock and Status
```sql
UPDATE inventory
SET stock_quantity = stock_quantity + 20,
    status = 'In Stock'
WHERE category IN ('Electronics', 'Accessories')
  AND stock_quantity < 10;
```
**Explanation:**  
Adds `20` to the existing `stock_quantity` and changes `status` to `'In Stock'` for items in `'Electronics'` or `'Accessories'` that currently have fewer than `10` units in stock.

---

## Q36–Q45: JOINS AND AGGREGATIONS

### Q36 — INNER JOIN
```sql
SELECT e.employee_name, d.department_name
FROM employees e
INNER JOIN departments d ON e.department_id = d.department_id;
```
**Explanation:**  
Joins `employees` (`e`) and `departments` (`d`) where `department_id` matches in both tables. `INNER JOIN` returns only employees who have a matching department.

---

### Q37 — LEFT JOIN
```sql
SELECT c.customer_name, o.order_id
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id;
```
**Explanation:**  
`LEFT JOIN` keeps every row from the left table (`customers`), even if there is no matching row in `orders`. Customers without orders appear with `NULL` for `order_id`.

---

### Q38 — GROUP BY and COUNT
```sql
SELECT department, COUNT(*) AS employee_count
FROM employees
GROUP BY department;
```
**Explanation:**  
Groups rows by `department` and uses `COUNT(*)` to count how many employees belong to each group.

---

### Q39 — GROUP BY, COUNT and HAVING
```sql
SELECT department, COUNT(*) AS employee_count
FROM employees
GROUP BY department
HAVING COUNT(*) > 2;
```
**Explanation:**  
Groups employees by `department` and counts them, then uses `HAVING COUNT(*) > 2` to filter the grouped results (whereas `WHERE` filters individual rows before grouping, `HAVING` filters groups after aggregation).

---

### Q40 — GROUP BY and SUM
```sql
SELECT product_name, ROUND(SUM(amount), 2) AS total_sales
FROM sales
GROUP BY product_name;
```
**Explanation:**  
Groups all rows in `sales` by `product_name` and adds up the `amount` for each product with `SUM(amount)`, formatted to 2 decimal places using `ROUND(..., 2)`.

---

### Q41 — GROUP BY, AVG and HAVING
```sql
SELECT department, ROUND(AVG(salary), 2) AS average_salary
FROM employees
GROUP BY department
HAVING AVG(salary) > 60000;
```
**Explanation:**  
Calculates the average salary per department using `AVG(salary)`, keeps only departments where the average exceeds `60000` via `HAVING`, and rounds the displayed average to 2 decimal places.

---

### Q42 — RIGHT JOIN
```sql
SELECT e.employee_name, d.department_name
FROM employees e
RIGHT JOIN departments d ON e.department_id = d.department_id;
```
**Explanation:**  
`RIGHT JOIN` keeps all rows from the right table (`departments`), even if no employee is assigned to a department. Departments with no employees (such as `Sales`) show `NULL` for `employee_name`.

---

### Q43 — LEFT JOIN, COUNT and SUM
```sql
SELECT c.customer_name,
       COUNT(o.order_id) AS order_count,
       ROUND(COALESCE(SUM(o.amount), 0.00), 2) AS total_spending
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
GROUP BY c.customer_id, c.customer_name;
```
**Explanation:**  
Uses `LEFT JOIN` so customers with no orders remain in the result. `COUNT(o.order_id)` counts only actual orders (ignoring `NULL`, so a customer with no orders gets `0`), and `COALESCE(SUM(o.amount), 0.00)` replaces `NULL` with `0.00` before rounding to 2 decimal places.

---

### Q44 — INNER JOIN, GROUP BY, SUM and HAVING
```sql
SELECT d.department_name, ROUND(SUM(s.amount), 2) AS total_sales
FROM departments d
INNER JOIN employees e ON d.department_id = e.department_id
INNER JOIN sales s ON e.employee_id = s.employee_id
GROUP BY d.department_id, d.department_name
HAVING SUM(s.amount) > 50000;
```
**Explanation:**  
Chains two `INNER JOIN`s to connect `departments` → `employees` → `sales`, sums all sales per department, and uses `HAVING SUM(s.amount) > 50000` to keep only departments whose total sales exceed `50000`.

---

### Q45 — FULL JOIN Equivalent in MySQL
```sql
SELECT COALESCE(c.customer_id, o.customer_id) AS customer_id,
       c.customer_name,
       o.order_id,
       o.amount
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id

UNION

SELECT COALESCE(c.customer_id, o.customer_id) AS customer_id,
       c.customer_name,
       o.order_id,
       o.amount
FROM customers c
RIGHT JOIN orders o ON c.customer_id = o.customer_id;
```
**Explanation:**  
MySQL does not have a built-in `FULL OUTER JOIN` keyword, so you simulate it by combining a `LEFT JOIN` (all customers plus matching orders) and a `RIGHT JOIN` (all orders plus matching customers) with `UNION`. `UNION` automatically removes duplicate matched rows, `COALESCE(c.customer_id, o.customer_id)` displays the ID even when an order's customer is missing from `customers`, and unmatched sides display `NULL`.
