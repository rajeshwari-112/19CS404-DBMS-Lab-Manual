# Experiment 4: Aggregate Functions, Group By and Having Clause

## AIM
To study and implement aggregate functions, GROUP BY, and HAVING clause with suitable examples.

## THEORY

### Aggregate Functions
These perform calculations on a set of values and return a single value.

- **MIN()** – Smallest value  
- **MAX()** – Largest value  
- **COUNT()** – Number of rows  
- **SUM()** – Total of values  
- **AVG()** – Average of values

**Syntax:**
```sql
SELECT AGG_FUNC(column_name) FROM table_name WHERE condition;
```
### GROUP BY
Groups records with the same values in specified columns.
**Syntax:**
```sql
SELECT column_name, AGG_FUNC(column_name)
FROM table_name
GROUP BY column_name;
```
### HAVING
Filters the grouped records based on aggregate conditions.
**Syntax:**
```sql
SELECT column_name, AGG_FUNC(column_name)
FROM table_name
GROUP BY column_name
HAVING condition;
```

**Question 1**
--
How many medical records were created in each month?

Sample table:MedicalRecords Table



For example:

Result
Month       TotalRecords
----------  ------------
2023-12     2
2024-01     6
2024-02     2


```sql
SELECT strftime('%Y-%m',Date) AS Month,
COUNT(RecordID) AS TotalRecords
FROM MedicalRecords
GROUP BY strftime('%Y-%m',Date)
ORDER BY Month ASC;
```

**Output:**

<img width="705" height="505" alt="image" src="https://github.com/user-attachments/assets/efd94e15-c11e-4902-9c0f-3e74dbff5a19" />

**Question 2**
---
How many prescriptions were written by each doctor?

Sample tablePrescriptions Table



For example:

Result
DoctorID    TotalPrescriptions
----------  ------------------
1           1
2           1
3           1
4           1
5           1
6           1
7           1
8           1
9           1
10          1


```sql
SELECT DoctorID,COUNT(PrescriptionID) AS TotalPrescriptions
FROM Prescriptions
GROUP BY DoctorID;
```

**Output:**

<img width="732" height="822" alt="image" src="https://github.com/user-attachments/assets/64eb22f6-f79d-4258-b78e-26e7ac12a665" />


**Question 3**
---
How many appointments are scheduled for each doctor?

Sample table:Appointments Table



For example:

Result
DoctorID    TotalAppointments
----------  -----------------
3           3
4           2
6           1
7           3
10          1


```sql
SELECT DoctorID,COUNT(AppointmentID) AS TotalAppointments
FROM Appointments
GROUP BY DoctorID;
```

**Output:**

<img width="852" height="700" alt="image" src="https://github.com/user-attachments/assets/a96423d0-efc2-4040-8de8-da7a037601d9" />


**Question 4**
---
Write a SQL query to find the average length of email addresses (in characters):

Table: customer

name        type
----------  ----------
id          INTEGER
name        TEXT
city        TEXT
email       TEXT
phone       INTEGER
For example:

Result
avg_email_length
----------------
15.0


```sql
SELECT AVG(LENGTH(email)) AS avg_email_length
FROM customer;
```

**Output:**

<img width="618" height="372" alt="image" src="https://github.com/user-attachments/assets/b6f11442-4864-4aca-9781-97c38c177ae0" />


**Question 5**
---
Write a SQL query to find  how many employees work in California?

Table: employee

name        type
----------  ----------
id          INTEGER
name        TEXT
age         INTEGER
city        TEXT
income      INTEGER
 

For example:

Result
employees_in_california
-----------------------
2


```sql
SELECT COUNT(*)AS employees_in_california
FROM employee
WHERE city='California';
```

**Output:**

<img width="637" height="371" alt="image" src="https://github.com/user-attachments/assets/8f82cd74-3233-4b7b-a994-0d31b71ed7ca" />

**Question 6**
---
Write a SQL query to find the minimum purchase amount.

Sample table: orders

ord_no      purch_amt   ord_date    customer_id  salesman_id

----------  ----------  ----------  -----------  -----------

70001       150.5       2012-10-05  3005         5002

70009       270.65      2012-09-10  3001         5005

70002       65.26       2012-10-05  3002         5001

 

For example:

Result
MINIMUM
----------
65.26


```sql
SELECT MIN(purch_amt) AS MINIMUM
FROM orders;
```

**Output:**

<img width="517" height="377" alt="image" src="https://github.com/user-attachments/assets/89a50726-7bc6-4fda-8981-23b4012c20d5" />


**Question 7**
---
Write a SQL query to find the number of employees whose age is greater than 32.

Sample table: employee

id

name

age

address

salary

1

Paul

32

California

20000

4

Mark

25

Richtown

65000

5

David

27

Texas

85000

 

For example:

Result
COUNT
----------
5

```sql
SELECT COUNT(*) AS COUNT
FROM employee
WHERE age>32;
```

**Output:**

<img width="573" height="372" alt="image" src="https://github.com/user-attachments/assets/ee2ce449-ed1c-45be-8496-db2dd0ee7112" />


**Question 8**
---
Write the SQL query that accomplishes the grouping of data by age, calculates the maximum income for each age group, and includes only those age groups where the maximum income is greater than 2,000,000.

Sample table: employee



For example:

Result
age         MAX(income)
----------  -----------
35          5000000

```sql
SELECT age, MAX(income)
FROM employee
GROUP BY age
HAVING MAX(income) > 2000000;
```

**Output:**




**Question 9**
---
Write the SQL query that accomplishes the grouping of data by age intervals using the expression (age/5)5, calculates the minimum age for each group, and excludes groups where the minimum age is not less than 25.

Sample table: customer1



For example:

Result
age_group   MIN(age)
----------  ----------
20          22


```sql
SELECT (age/5)*5 AS age_group, MIN(age)
FROM customer1
GROUP BY (age/5)*5
HAVING MIN(age) < 25;
```

**Output:**

<img width="691" height="376" alt="image" src="https://github.com/user-attachments/assets/ee63fa60-da58-406e-bf24-5d91c2465ad5" />


**Question 10**
---
Write a SQL query to identify the cities (addresses) where the average salary is greater than Rs. 5000, as per the "customer1" table.

Sample table: customer1



For example:

Result
address     AVG(salary)
----------  -----------
Bhopal      8500.0
Indore      10000.0
Mumbai      6500.0

```sql
SELECT address, AVG(salary)
FROM customer1
GROUP BY address
HAVING AVG (salary) > 5000;
```

**Output:**

<img width="750" height="500" alt="image" src="https://github.com/user-attachments/assets/18033b25-5b47-4d93-ad7a-a2a637670513" />

## RESULT
Thus, the SQL queries to implement aggregate functions, GROUP BY, and HAVING clause have been executed successfully.
