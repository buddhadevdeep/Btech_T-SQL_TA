# 📚 DBMS & SQL Server (T-SQL) — Complete Beginner's Guide

> **Learn databases from zero, one small concept at a time.**  
> Beginner-friendly notes with simple explanations, real-life examples, SQL Server syntax, and practice exercises.

![DBMS](https://img.shields.io/badge/Subject-DBMS-blue)
![SQL](https://img.shields.io/badge/Language-SQL-orange)
![T-SQL](https://img.shields.io/badge/SQL%20Dialect-T--SQL-red)
![Level](https://img.shields.io/badge/Level-Beginner-green)

---

## 📑 Table of Contents

1. [How to Use This Guide](#-how-to-use-this-guide)
2. [What Is Data?](#1-what-is-data)
3. [What Is Information?](#2-what-is-information)
4. [What Is a Database?](#3-what-is-a-database)
5. [Why Do We Need Databases?](#4-why-do-we-need-databases)
6. [File System vs Database](#5-file-system-vs-database)
7. [What Is a DBMS?](#6-what-is-a-dbms)
8. [Types of Databases](#7-types-of-databases)
9. [DBMS vs RDBMS](#8-dbms-vs-rdbms)
10. [How a Relational Database Is Organized](#9-how-a-relational-database-is-organized)
11. [What Is SQL?](#10-what-is-sql)
12. [SQL vs DBMS vs RDBMS](#11-sql-vs-dbms-vs-rdbms)
13. [SQL vs T-SQL vs MySQL](#12-sql-vs-t-sql-vs-mysql)
14. [What Is Microsoft SQL Server?](#13-what-is-microsoft-sql-server)
15. [SQL Server, SSMS and T-SQL: How They Work Together](#14-sql-server-ssms-and-t-sql-how-they-work-together)
16. [Database, Schema, Table, Row and Column](#15-database-schema-table-row-and-column)
17. [Data Types](#16-data-types)
18. [Keys in a Database](#17-keys-in-a-database)
19. [Relationships Between Tables](#18-relationships-between-tables)
20. [Constraints](#19-constraints)
21. [Categories of SQL Commands](#20-categories-of-sql-commands)
22. [Your First T-SQL Practice](#21-your-first-t-sql-practice)
23. [Filtering, Sorting and Removing Duplicates](#22-filtering-sorting-and-removing-duplicates)
24. [Aggregate Functions and GROUP BY](#23-aggregate-functions-and-group-by)
25. [Joins](#24-joins)
26. [Subqueries](#25-subqueries)
27. [Views](#26-views)
28. [Stored Procedures and Functions](#27-stored-procedures-and-functions)
29. [Indexes](#28-indexes)
30. [Normalization](#29-normalization)
31. [Transactions and ACID](#30-transactions-and-acid)
32. [NULL Values](#31-null-values)
33. [Common Beginner Mistakes](#32-common-beginner-mistakes)
34. [Suggested Learning Roadmap](#33-suggested-learning-roadmap)
35. [Practice Questions](#34-practice-questions)
36. [Glossary](#35-quick-glossary)

---

# 📌 How to Use This Guide

If you are completely new to databases, read the chapters in order.

For every topic:

1. Read the simple definition.
2. Understand the real-life example.
3. Study the SQL query.
4. Type the query in SQL Server Management Studio (SSMS).
5. Change the values and observe the result.
6. Try the practice questions without looking at the solution.

**Important:** SQL examples in this guide use Microsoft SQL Server syntax (T-SQL), unless a section says otherwise.

---

# 1. What Is Data?

**Data means raw facts or values that have not yet been organized or explained.**

For example:

```text
Rahul
20
CSE
85
```

These are individual values. We do not yet know exactly what each value represents.

Data can be:

- Text: Rahul, Ahmedabad
- Numbers: 20, 85, 50000
- Dates: 2026-12-27
- Images and videos
- Audio files
- Documents
- Location information

### Real-life example

A college collects these details from a student:

| Value | Data |
|---|---|
| Name | Rahul |
| Age | 20 |
| Department | CSE |
| Marks | 85 |

Each value is data.

# 2. What Is Information?

**Information is data that has been organized or processed so that it becomes meaningful.**

Example:

```text
Student Name: Rahul
Age: 20
Department: CSE
Marks: 85
```

Now we understand what each value means.

### Difference between Data and Information

| Data | Information |
|---|---|
| Raw facts | Meaningful, organized data |
| May not have context | Has context |
| Example: `85` | Rahul scored 85 marks |
| Used as an input for processing | Often produced after processing |

**Remember:** Data is the raw material; information is data presented with meaning.

# 3. What Is a Database?

A **database is an organized collection of related data stored so that it can be accessed, managed and updated efficiently.**

Think of a database as a digital cupboard.

A college database might contain:

- Student details
- Teacher details
- Course details
- Attendance
- Examination results
- Fee records

A hospital database might contain:

- Patient details
- Doctor details
- Appointments
- Medicines
- Bills

A database is not necessarily just one table. It can contain many related tables.

# 4. Why Do We Need Databases?

Imagine a college has 10,000 students. If every student's details are maintained manually in notebooks, searching and updating records becomes difficult.

Common problems include:

- Searching takes a long time.
- The same information may be stored repeatedly.
- Updating information in every place is difficult.
- Records may be lost or damaged.
- Controlling access is difficult.
- Multiple people may have trouble working with the same data.

A database system helps organize, search, update, protect and manage large amounts of data.

# 5. File System vs Database

Before database systems became common, applications often stored information in separate files.

Example:

```text
Student.txt
Library.txt
Hostel.txt
Exam.txt
```

Suppose Rahul changes his phone number. The same number may exist in four files. If only three files are updated, the files now disagree.

This is an example of **data inconsistency**.

| File System | Database System |
|---|---|
| Data is kept in files | Data is managed in a database |
| Repeated data can be common | Good design can reduce repetition |
| Searching may require custom code | Query languages make searching easier |
| Relationships are harder to manage | Relationships can be defined and enforced |
| Security must be built around files | Database permissions and security features are available |
| Backup and recovery need separate planning | Database backup and recovery tools are available |

**Note:** A database does not automatically eliminate every problem. Good database design, permissions, backups and application logic are still necessary.

# 6. What Is a DBMS?

DBMS stands for **Database Management System**.

A DBMS is software that helps users and applications create, store, retrieve, update, delete, secure and manage data in a database.

### Simple example

Suppose a college application needs to display Rahul's marks.

```text
Student
   |
   v
College Application
   |
   v
DBMS
   |
   v
Database
   |
   v
Rahul's marks are returned
```

The application sends a request to the DBMS. The DBMS processes the request and works with the stored data.

### Examples of DBMS software

- Microsoft SQL Server
- MySQL
- PostgreSQL
- Oracle Database
- SQLite
- MariaDB

### Main responsibilities of a DBMS

- Store and retrieve data
- Manage users and permissions
- Maintain data integrity
- Handle multiple users
- Support backup and recovery
- Manage transactions
- Process queries

# 7. Types of Databases

There are different ways to organize data.

## 7.1 Relational Database

A relational database stores data mainly in tables. Tables can be connected using keys.

Examples: Microsoft SQL Server, MySQL, PostgreSQL and Oracle Database.

Example:

**Student table**

| StudentID | Name | DepartmentID |
|---:|---|---:|
| 101 | Rahul | 1 |
| 102 | Priya | 2 |

**Department table**

| DepartmentID | DepartmentName |
|---:|---|
| 1 | CSE |
| 2 | IT |

The `DepartmentID` connects students to their departments.

## 7.2 NoSQL Database

NoSQL databases support data models other than the traditional relational table model, such as documents, key-value pairs, graphs or wide-column structures.

Example: MongoDB stores document-oriented data.

A document might look like:

```json
{
  "studentId": 101,
  "name": "Rahul",
  "department": "CSE"
}
```

**Remember:** Relational databases and NoSQL databases solve different data-management needs. Neither is automatically best for every application.

# 8. DBMS vs RDBMS

RDBMS stands for **Relational Database Management System**.

An RDBMS is a type of DBMS that organizes data using relations (commonly represented as tables) and supports relationships between those tables.

| DBMS | RDBMS |
|---|---|
| General term for database management software | A relational type of DBMS |
| May use different data models | Uses a relational model |
| Features depend on the system | Commonly supports tables, keys and relationships |
| Example: the term includes different database systems | Examples: SQL Server, MySQL, PostgreSQL, Oracle |

**Important:** SQL Server, MySQL and PostgreSQL are relational database management systems. In everyday conversation, people often call them databases, but technically they are database management systems.

# 9. How a Relational Database Is Organized

A relational database commonly contains:

```text
College Database
│
├── Student Table
│   ├── StudentID
│   ├── Name
│   └── DepartmentID
│
├── Department Table
│   ├── DepartmentID
│   └── DepartmentName
│
└── Result Table
    ├── ResultID
    ├── StudentID
    └── Marks
```

Tables store records. Columns describe the properties of those records. Keys connect related records across tables.

# 10. What Is SQL?

SQL stands for **Structured Query Language**.

SQL is a language used to communicate with relational database management systems.

Using SQL, we can:

- Create databases and tables
- Insert records
- Retrieve records
- Update records
- Delete records
- Filter and sort results
- Combine data from multiple tables
- Create database objects such as views and procedures

### Simple analogy

Imagine a library.

You ask the librarian, "Find the Java book."

The librarian understands the request and finds the book.

Similarly, an application or database user sends a query to a relational database using SQL. The database system processes it and returns a result when appropriate.

### A simple SQL query

Suppose a table named `Students` contains student records.

```sql
SELECT *
FROM Students;
```

Meaning:

- `SELECT` means retrieve data.
- `*` means all columns.
- `FROM Students` means retrieve the data from the `Students` table.
- `;` marks the end of the statement. It is good practice to use it.

# 11. SQL vs DBMS vs RDBMS

These terms are related, but they do not mean the same thing.

| Term | Meaning | Example |
|---|---|---|
| SQL | Language used to query and manage relational data | `SELECT * FROM Students;` |
| DBMS | Software that manages databases | Database management software |
| RDBMS | A DBMS based on the relational model | SQL Server, MySQL, PostgreSQL |

### Easy analogy

Think about communicating with a person:

- **Language:** The language you use to communicate.
- **Person/system:** The one that understands and responds.
- **SQL:** The language used to send database instructions.
- **RDBMS:** The relational database software that processes those instructions.

SQL is not itself a database, and SQL Server is not the SQL language.

# 12. SQL vs T-SQL vs MySQL

This is one of the most important differences to understand before starting SQL Server.

## 12.1 What Is SQL?

SQL is the standard language used to work with relational databases.

Example:

```sql
SELECT Name
FROM Students;
```

This retrieves the `Name` column from the `Students` table.

## 12.2 What Is T-SQL?

T-SQL stands for **Transact-SQL**.

T-SQL is Microsoft's extension of SQL, primarily used with Microsoft SQL Server and related Microsoft database services.

It includes standard SQL features and additional programming features such as:

- Variables
- `IF...ELSE`
- `WHILE` loops
- Stored procedures
- Error handling with `TRY...CATCH`
- Transaction control

### Example: Standard-style SQL query

```sql
SELECT Name
FROM Students;
```

### Example: T-SQL variable

```sql
DECLARE @StudentName VARCHAR(50);

SET @StudentName = 'Rahul';

SELECT @StudentName AS StudentName;
```

Explanation:

- `DECLARE` creates a variable.
- `@StudentName` is the variable name.
- `VARCHAR(50)` means a variable-length character value with a maximum length of 50.
- `SET` assigns a value.
- `SELECT` displays the value.

### Example: T-SQL IF...ELSE

```sql
DECLARE @Marks INT = 85;

IF @Marks >= 35
BEGIN
    PRINT 'Pass';
END
ELSE
BEGIN
    PRINT 'Fail';
END;
```

Here, SQL Server checks the condition and executes the matching block.

## 12.3 What Is MySQL?

MySQL is a relational database management system.

It is not another name for SQL.

MySQL uses SQL with its own implementation and extensions. Its procedural programming extension is called **MySQL stored program language**, and it is not T-SQL.

### Comparison

| SQL | T-SQL | MySQL |
|---|---|---|
| A standard query language | Microsoft's SQL extension/dialect | A relational DBMS |
| Used across relational database systems | Mainly used with Microsoft SQL Server | Uses SQL to work with MySQL databases |
| Defines common query syntax and concepts | Adds procedural and SQL Server-specific features | Has its own SQL implementation and features |
| Example: `SELECT` | Example: `DECLARE @x INT` | Example: `SELECT` in MySQL |

**Remember these three points:**

1. SQL is a language.
2. T-SQL is Microsoft's extension of SQL.
3. MySQL is database software that uses SQL.

### Do SQL queries work the same everywhere?

Many basic queries are similar, but not every command is identical across database systems.

For example, SQL Server uses:

```sql
SELECT TOP 5 *
FROM Students;
```

MySQL commonly uses:

```sql
SELECT *
FROM Students
LIMIT 5;
```

Both examples retrieve up to five records, but their syntax differs.

# 13. What Is Microsoft SQL Server?

**Microsoft SQL Server** is a relational database management system developed by Microsoft.

It is used to store, manage and retrieve data for applications such as:

- Banking systems
- College management systems
- E-commerce applications
- Restaurant management software
- Business dashboards
- Enterprise applications

SQL Server understands T-SQL.

### Example

A college application can use SQL Server to store:

- Student information
- Course information
- Attendance
- Marks
- Fees

The application sends T-SQL queries to SQL Server to work with this data.

# 14. SQL Server, SSMS and T-SQL: How They Work Together

Beginners often confuse these three names.

| Name | What it is | Purpose |
|---|---|---|
| SQL Server | Database management system | Stores and manages databases |
| SSMS | SQL Server Management Studio, a graphical management tool | Helps you connect to SQL Server and write/run queries |
| T-SQL | Query and programming language | Gives instructions to SQL Server |

### Simple workflow

```text
You
 |
 v
SSMS (where you write the query)
 |
 v
T-SQL query
 |
 v
SQL Server (processes the query)
 |
 v
Database (contains the stored data)
 |
 v
Result displayed in SSMS
```

**Important:** SSMS is a tool; it is not the database engine. Installing SSMS alone does not necessarily install the SQL Server database engine.

# 15. Database, Schema, Table, Row and Column

## 15.1 Database

A database is an organized collection of related data and database objects.

Example: `CollegeDB`.

## 15.2 Schema

A schema is a logical container or namespace for database objects such as tables and views.

In SQL Server, the default schema is commonly `dbo`.

A table can be referred to as:

```sql
dbo.Students
```

Here, `dbo` is the schema and `Students` is the table.

## 15.3 Table

A table stores related data in rows and columns, similar to an Excel worksheet.

Example: `Students`.

| StudentID | Name | Age | Department |
|---:|---|---:|---|
| 101 | Rahul | 20 | CSE |
| 102 | Priya | 21 | IT |
| 103 | Amit | 19 | ECE |

## 15.4 Row / Record

A row represents one complete record.

Example:

| StudentID | Name | Age | Department |
|---:|---|---:|---|
| 101 | Rahul | 20 | CSE |

This row contains information about one student.

## 15.5 Column / Field

A column represents one property or attribute.

In the `Students` table, `StudentID`, `Name`, `Age` and `Department` are columns.

### Quick memory trick

- Database → Collection of related database objects
- Table → Collection of related records
- Row → One record
- Column → One property of a record
- Cell → One value at the intersection of a row and column

# 16. Data Types

A data type defines what kind of value a column or variable can store.

Choosing a suitable data type helps maintain correct data and use storage efficiently.

### Common SQL Server data types

| Data type | Used for | Example |
|---|---|---|
| `INT` | Whole numbers | `20` |
| `BIGINT` | Large whole numbers | `9000000000` |
| `DECIMAL(10,2)` | Exact decimal values | `1250.75` |
| `FLOAT` | Approximate decimal values | `12.345` |
| `VARCHAR(50)` | Variable-length non-Unicode text | `'Rahul'` |
| `NVARCHAR(50)` | Variable-length Unicode text | `N'Rahul'` |
| `CHAR(10)` | Fixed-length non-Unicode text | `'CSE'` |
| `DATE` | Date only | `'2026-12-27'` |
| `TIME` | Time only | `'10:30:00'` |
| `DATETIME2` | Date and time | `'2026-12-27 10:30:00'` |
| `BIT` | Boolean-like 0/1 value | `1` |
| `UNIQUEIDENTIFIER` | GUID value | A globally unique identifier |

### Example

```sql
CREATE TABLE Students
(
    StudentID INT,
    Name VARCHAR(50),
    Age INT,
    Fees DECIMAL(10,2),
    AdmissionDate DATE
);
```

Explanation:

- `StudentID` stores a whole number.
- `Name` stores text.
- `Age` stores a whole number.
- `Fees` stores a decimal amount with two digits after the decimal point.
- `AdmissionDate` stores a date.

**Tip:** For money or values that require exact decimal precision, prefer an appropriate `DECIMAL` type rather than `FLOAT`.

# 17. Keys in a Database

Keys help identify records and connect related tables.

## 17.1 Primary Key

A primary key uniquely identifies each row in a table.

Example:

| StudentID | Name |
|---:|---|
| 101 | Rahul |
| 102 | Priya |
| 103 | Amit |

Here, `StudentID` can be the primary key because every student has a unique ID.

Properties:

- Must be unique.
- Cannot contain `NULL`.
- A table has one primary key constraint, which can contain one or multiple columns.

SQL example:

```sql
CREATE TABLE Students
(
    StudentID INT PRIMARY KEY,
    Name VARCHAR(50)
);
```

## 17.2 Foreign Key

A foreign key connects a column in one table to a candidate key (usually the primary key) in another table.

**Departments**

| DepartmentID | DepartmentName |
|---:|---|
| 1 | CSE |
| 2 | IT |

**Students**

| StudentID | Name | DepartmentID |
|---:|---|---:|
| 101 | Rahul | 1 |
| 102 | Priya | 2 |

`Students.DepartmentID` refers to `Departments.DepartmentID`.

```sql
CREATE TABLE Departments
(
    DepartmentID INT PRIMARY KEY,
    DepartmentName VARCHAR(50)
);

CREATE TABLE Students
(
    StudentID INT PRIMARY KEY,
    Name VARCHAR(50),
    DepartmentID INT,
    FOREIGN KEY (DepartmentID)
        REFERENCES Departments(DepartmentID)
);
```

## 17.3 Candidate Key

A candidate key is a minimal column or combination of columns that can uniquely identify a row.

A table can have multiple candidate keys. One is selected as the primary key.

## 17.4 Alternate Key

A candidate key that is not selected as the primary key is called an alternate key.

## 17.5 Composite Key

A composite key uses two or more columns together to uniquely identify a row.

Example: In an `Enrollment` table, the combination of `StudentID` and `CourseID` may identify one enrollment.

```sql
CREATE TABLE Enrollment
(
    StudentID INT,
    CourseID INT,
    EnrollmentDate DATE,
    PRIMARY KEY (StudentID, CourseID)
);
```

# 18. Relationships Between Tables

Relationships describe how records in different tables are connected.

## 18.1 One-to-One (1:1)

One record in Table A is related to at most one record in Table B, and vice versa.

Example: One person and one passport record in a simplified system.

## 18.2 One-to-Many (1:M)

One record in Table A can be related to many records in Table B.

Example:

- One department has many students.
- Each student belongs to one department in this example.

```text
Departments
    1
    |
    |------< Students
              Many
```

## 18.3 Many-to-Many (M:N)

Many records in Table A can be related to many records in Table B.

Example:

- One student can enroll in many courses.
- One course can have many students.

This is commonly implemented using a junction table:

```text
Students 1 ----< Enrollment >---- 1 Courses
```

`Enrollment` stores the foreign keys `StudentID` and `CourseID`.

# 19. Constraints

Constraints are rules applied to table columns to protect data accuracy and integrity.

| Constraint | Purpose | Example |
|---|---|---|
| `NOT NULL` | Value must be provided | Student name |
| `UNIQUE` | Prevents duplicate values in the constrained key | Email |
| `PRIMARY KEY` | Uniquely identifies each row | StudentID |
| `FOREIGN KEY` | Enforces a relationship | DepartmentID |
| `CHECK` | Requires a condition to be true | Age >= 16 |
| `DEFAULT` | Supplies a default value when one is not provided | Status = 'Active' |

### Example

```sql
CREATE TABLE Students
(
    StudentID INT PRIMARY KEY,
    Name VARCHAR(50) NOT NULL,
    Email VARCHAR(100) UNIQUE,
    Age INT CHECK (Age >= 16),
    Status VARCHAR(20) DEFAULT 'Active'
);
```

A constraint is enforced by the database when data is inserted or updated.

# 20. Categories of SQL Commands

SQL statements are commonly grouped into categories to make them easier to learn.

## 20.1 DDL — Data Definition Language

DDL commands define or change database structures.

Common commands:

- `CREATE` — create an object
- `ALTER` — change an object
- `DROP` — remove an object
- `TRUNCATE` — remove all rows from a table while keeping its structure

Example:

```sql
CREATE TABLE Students
(
    StudentID INT,
    Name VARCHAR(50)
);
```

## 20.2 DML — Data Manipulation Language

DML commands change the data stored in tables.

Common commands:

- `INSERT` — add records
- `UPDATE` — change records
- `DELETE` — remove selected records

Example:

```sql
INSERT INTO Students (StudentID, Name)
VALUES (101, 'Rahul');
```

## 20.3 DQL — Data Query Language

DQL is a commonly used teaching category for retrieving data.

Command:

- `SELECT` — retrieve records

Example:

```sql
SELECT *
FROM Students;
```

Some textbooks group `SELECT` under DML instead. The important thing is to understand what the command does.

## 20.4 DCL — Data Control Language

DCL commands manage permissions.

Common commands:

- `GRANT` — give permission
- `REVOKE` — remove permission

Example:

```sql
GRANT SELECT ON dbo.Students TO StudentReader;
```

This is a SQL Server permission example; the database principal must already exist.

## 20.5 TCL — Transaction Control Language

TCL is a common teaching category for transaction-related commands.

Examples:

- `BEGIN TRANSACTION`
- `COMMIT`
- `ROLLBACK`

Example:

```sql
BEGIN TRANSACTION;

UPDATE Students
SET Name = 'Rahul Patel'
WHERE StudentID = 101;

COMMIT TRANSACTION;
```

This commits the transaction. If something goes wrong before committing, a transaction can be rolled back.

# 21. Your First T-SQL Practice

Now let's create a small database and work with real records.

## Step 1: Create a database

```sql
CREATE DATABASE CollegeDB;
```

This creates a database named `CollegeDB`.

## Step 2: Select the database

```sql
USE CollegeDB;
```

This sets `CollegeDB` as the current database for the following statements in the session.

## Step 3: Create a table

```sql
CREATE TABLE Students
(
    StudentID INT PRIMARY KEY,
    Name VARCHAR(50) NOT NULL,
    Age INT,
    Department VARCHAR(30),
    Marks INT
);
```

## Step 4: Insert records

```sql
INSERT INTO Students (StudentID, Name, Age, Department, Marks)
VALUES
(101, 'Rahul', 20, 'CSE', 85),
(102, 'Priya', 21, 'IT', 92),
(103, 'Amit', 19, 'CSE', 76),
(104, 'Neha', 20, 'ECE', 88),
(105, 'Karan', 22, 'IT', 67);
```

## Step 5: Display all records

```sql
SELECT *
FROM Students;
```

## Step 6: Display selected columns

```sql
SELECT Name, Marks
FROM Students;
```

## Step 7: Update a record

```sql
UPDATE Students
SET Marks = 90
WHERE StudentID = 101;
```

`WHERE` is important. Without it, every row in the table would be updated.

## Step 8: Delete a particular record

```sql
DELETE FROM Students
WHERE StudentID = 105;
```

`WHERE` is important. Without it, all rows would be deleted.

## Step 9: Remove all records but keep the table

```sql
TRUNCATE TABLE Students;
```

**Warning:** This removes all rows. Do not run it on important data just for practice.

# 22. Filtering, Sorting and Removing Duplicates

## WHERE

`WHERE` filters rows based on a condition.

```sql
SELECT *
FROM Students
WHERE Marks > 80;
```

This returns students whose marks are greater than 80.

## AND

Both conditions must be true.

```sql
SELECT *
FROM Students
WHERE Department = 'CSE'
  AND Marks > 80;
```

## OR

At least one condition must be true.

```sql
SELECT *
FROM Students
WHERE Department = 'CSE'
   OR Department = 'IT';
```

## BETWEEN

Checks whether a value is within a range, including both endpoints.

```sql
SELECT *
FROM Students
WHERE Marks BETWEEN 70 AND 90;
```

## IN

Checks whether a value matches one of the listed values.

```sql
SELECT *
FROM Students
WHERE Department IN ('CSE', 'IT');
```

## LIKE

Searches for a text pattern.

```sql
SELECT *
FROM Students
WHERE Name LIKE 'R%';
```

`R%` means the name starts with R.

Other examples:

```sql
-- Name ends with 'a'
WHERE Name LIKE '%a';

-- Name contains 'ha'
WHERE Name LIKE '%ha%';
```

## ORDER BY

Sorts the result.

```sql
SELECT *
FROM Students
ORDER BY Marks DESC;
```

- `ASC` = ascending order (default)
- `DESC` = descending order

## DISTINCT

Returns unique combinations of the selected columns.

```sql
SELECT DISTINCT Department
FROM Students;
```

## TOP

SQL Server uses `TOP` to limit the number of returned rows.

```sql
SELECT TOP 3 *
FROM Students
ORDER BY Marks DESC;
```

This returns the three students with the highest marks. Always use an appropriate `ORDER BY` when you need a predictable top-N result.

# 23. Aggregate Functions and GROUP BY

Aggregate functions calculate a result from multiple rows.

| Function | Meaning |
|---|---|
| `COUNT()` | Counts rows or non-NULL values, depending on the expression |
| `SUM()` | Adds values |
| `AVG()` | Calculates average |
| `MIN()` | Finds the minimum |
| `MAX()` | Finds the maximum |

Examples:

```sql
SELECT COUNT(*) AS TotalStudents
FROM Students;

SELECT SUM(Marks) AS TotalMarks
FROM Students;

SELECT AVG(Marks) AS AverageMarks
FROM Students;

SELECT MIN(Marks) AS LowestMarks,
       MAX(Marks) AS HighestMarks
FROM Students;
```

## GROUP BY

`GROUP BY` groups rows that have the same value in selected columns.

Example: Count students in each department.

```sql
SELECT Department, COUNT(*) AS TotalStudents
FROM Students
GROUP BY Department;
```

## HAVING

`HAVING` filters groups after grouping.

```sql
SELECT Department, AVG(Marks) AS AverageMarks
FROM Students
GROUP BY Department
HAVING AVG(Marks) > 80;
```

### WHERE vs HAVING

| WHERE | HAVING |
|---|---|
| Filters individual rows | Filters groups |
| Applied before grouping | Applied after grouping |
| Commonly used without aggregates | Commonly used with aggregate conditions |

# 24. Joins

A JOIN combines related data from two or more tables.

Create example tables:

```sql
CREATE TABLE Departments
(
    DepartmentID INT PRIMARY KEY,
    DepartmentName VARCHAR(50)
);

CREATE TABLE Students
(
    StudentID INT PRIMARY KEY,
    Name VARCHAR(50),
    DepartmentID INT
);
```

Example records:

```sql
INSERT INTO Departments VALUES
(1, 'CSE'),
(2, 'IT'),
(3, 'ECE');

INSERT INTO Students VALUES
(101, 'Rahul', 1),
(102, 'Priya', 2),
(103, 'Amit', 1);
```

## INNER JOIN

Returns rows where the join condition matches in both tables.

```sql
SELECT s.Name, d.DepartmentName
FROM Students AS s
INNER JOIN Departments AS d
    ON s.DepartmentID = d.DepartmentID;
```

## LEFT JOIN

Returns every row from the left table and matching rows from the right table. If there is no match, right-side columns contain `NULL`.

```sql
SELECT s.Name, d.DepartmentName
FROM Students AS s
LEFT JOIN Departments AS d
    ON s.DepartmentID = d.DepartmentID;
```

## RIGHT JOIN

Returns every row from the right table and matching rows from the left table.

```sql
SELECT s.Name, d.DepartmentName
FROM Students AS s
RIGHT JOIN Departments AS d
    ON s.DepartmentID = d.DepartmentID;
```

## FULL OUTER JOIN

Returns matching rows and non-matching rows from both tables.

```sql
SELECT s.Name, d.DepartmentName
FROM Students AS s
FULL OUTER JOIN Departments AS d
    ON s.DepartmentID = d.DepartmentID;
```

## CROSS JOIN

Returns combinations of every row from the first table with every row from the second table.

```sql
SELECT s.Name, d.DepartmentName
FROM Students AS s
CROSS JOIN Departments AS d;
```

# 25. Subqueries

A subquery is a query placed inside another SQL query.

Example: Find students whose marks are greater than the average marks.

```sql
SELECT Name, Marks
FROM Students
WHERE Marks > (
    SELECT AVG(Marks)
    FROM Students
);
```

The inner query calculates the average. The outer query finds students whose marks are above that average.

# 26. Views

A view is a named query that can be used like a virtual table.

Example:

```sql
CREATE VIEW dbo.TopStudents AS
SELECT StudentID, Name, Marks
FROM dbo.Students
WHERE Marks >= 80;
```

Use the view:

```sql
SELECT *
FROM dbo.TopStudents;
```

A regular view generally stores its query definition, not a separate copy of the result data. SQL Server also supports indexed views, which have additional rules.

# 27. Stored Procedures and Functions

## Stored Procedure

A stored procedure is a saved set of SQL statements that can be executed when needed.

Example:

```sql
CREATE PROCEDURE dbo.GetStudents
AS
BEGIN
    SELECT *
    FROM dbo.Students;
END;
```

Execute it:

```sql
EXEC dbo.GetStudents;
```

A procedure can also accept parameters:

```sql
CREATE PROCEDURE dbo.GetStudentsByDepartment
    @Department VARCHAR(30)
AS
BEGIN
    SELECT *
    FROM dbo.Students
    WHERE Department = @Department;
END;
```

Execute:

```sql
EXEC dbo.GetStudentsByDepartment
    @Department = 'CSE';
```

## Function

A function is a database object that accepts input and returns a value or a table, depending on its type.

Example of a scalar function:

```sql
CREATE FUNCTION dbo.AddNumbers
(
    @A INT,
    @B INT
)
RETURNS INT
AS
BEGIN
    RETURN @A + @B;
END;
```

Use it:

```sql
SELECT dbo.AddNumbers(10, 20) AS Total;
```

**Beginner note:** Procedures and functions have different rules and use cases in SQL Server. Learn their differences after becoming comfortable with basic queries.

# 28. Indexes

An index helps the database find rows more efficiently for suitable queries.

Think of the index at the back of a textbook: instead of checking every page, you can use the index to locate a topic.

Example:

```sql
CREATE INDEX IX_Students_Name
ON dbo.Students(Name);
```

This creates a nonclustered index on `Name`.

Important points:

- Indexes can improve some read queries.
- Indexes use storage.
- Inserts, updates and deletes may become more expensive because indexes also need maintenance.
- Not every column needs an index.
- Index design should be based on actual query patterns and performance testing.

# 29. Normalization

Normalization is the process of organizing relational data to reduce unnecessary duplication and prevent certain data anomalies.

Imagine storing students and department information in one table:

| StudentID | StudentName | DepartmentName | DepartmentHead |
|---:|---|---|---|
| 101 | Rahul | CSE | Mr. Shah |
| 102 | Priya | CSE | Mr. Shah |
| 103 | Amit | IT | Ms. Patel |

The department head is repeated for every student in the same department.

A more organized design separates the information.

**Students**

| StudentID | StudentName | DepartmentID |
|---:|---|---:|
| 101 | Rahul | 1 |
| 102 | Priya | 1 |
| 103 | Amit | 2 |

**Departments**

| DepartmentID | DepartmentName | DepartmentHead |
|---:|---|---|
| 1 | CSE | Mr. Shah |
| 2 | IT | Ms. Patel |

Now department details are stored in one place.

## Common Normal Forms

- **1NF (First Normal Form):** Each column contains a single value for each row; repeating groups are avoided.
- **2NF (Second Normal Form):** The table is in 1NF, and each non-key attribute depends on the whole candidate key, not just part of a composite candidate key.
- **3NF (Third Normal Form):** The table is in 2NF, and non-key attributes do not depend transitively on candidate keys.

Normalization is a design process. It is not simply splitting every column into a separate table.

# 30. Transactions and ACID

A transaction is a group of database operations treated as one logical unit of work.

### Bank transfer example

Suppose Rahul transfers ₹1,000 to Priya.

Two operations are required:

1. Subtract ₹1,000 from Rahul's account.
2. Add ₹1,000 to Priya's account.

Both operations should succeed together. If one fails, the transaction should be rolled back so the transfer is not partially applied.

Example:

```sql
BEGIN TRANSACTION;

UPDATE Accounts
SET Balance = Balance - 1000
WHERE AccountID = 101;

UPDATE Accounts
SET Balance = Balance + 1000
WHERE AccountID = 102;

COMMIT TRANSACTION;
```

This is a simplified example. A real banking application must also validate the account, available balance, concurrency and other business rules.

## ACID Properties

| Property | Meaning | Simple explanation |
|---|---|---|
| Atomicity | All or nothing | Both transfer operations happen, or neither does |
| Consistency | Valid state is maintained | Rules and constraints remain satisfied |
| Isolation | Concurrent transactions are controlled | Simultaneous work should not create invalid results |
| Durability | Committed changes persist | Committed data survives a system restart, subject to the system's durability guarantees |

# 31. NULL Values

`NULL` means a value is missing, unknown or not applicable. It is not the same as zero, an empty string or a space.

Example:

| StudentID | Name | Phone |
|---:|---|---|
| 101 | Rahul | 9876543210 |
| 102 | Priya | NULL |

Priya's phone value is not available in this example.

To find rows with a missing phone:

```sql
SELECT *
FROM Students
WHERE Phone IS NULL;
```

To find rows where a phone is available:

```sql
SELECT *
FROM Students
WHERE Phone IS NOT NULL;
```

Do not write `Phone = NULL`. Use `IS NULL` or `IS NOT NULL`.

# 32. Common Beginner Mistakes

1. **Forgetting `WHERE` in UPDATE or DELETE**

   ```sql
   -- Changes every row: be careful!
   UPDATE Students
   SET Marks = 90;
   ```

   Add a suitable `WHERE` clause when you intend to update only selected rows.

2. **Using `= NULL`**

   Incorrect: `WHERE Phone = NULL`

   Correct: `WHERE Phone IS NULL`

3. **Confusing SQL with SQL Server**

   SQL is a language. SQL Server is database software.

4. **Confusing SSMS with SQL Server**

   SSMS is a management tool. SQL Server is the database engine.

5. **Assuming every SQL dialect is identical**

   Basic syntax is often similar, but features and syntax can differ between SQL Server, MySQL, PostgreSQL and other systems.

6. **Using the wrong data type**

   Choose a type that matches the values you need to store.

7. **Forgetting relationships**

   Related data should be connected through appropriate keys and constraints.

8. **Not testing queries**

   Practice with sample data before running data-changing commands on important databases.

# 33. Suggested Learning Roadmap

Follow this order rather than trying to learn every advanced topic on the first day.

| Stage | Topics | Goal |
|---|---|---|
| 1. Foundations | Data, information, database, DBMS, RDBMS | Understand what databases are |
| 2. Database structure | Tables, rows, columns, schemas, data types | Understand how data is organized |
| 3. Database design | Primary keys, foreign keys, relationships, constraints | Design connected tables |
| 4. Basic T-SQL | CREATE, INSERT, SELECT, UPDATE, DELETE | Perform basic operations |
| 5. Querying | WHERE, AND, OR, LIKE, IN, BETWEEN, ORDER BY, DISTINCT, TOP | Find the required records |
| 6. Grouping | COUNT, SUM, AVG, MIN, MAX, GROUP BY, HAVING | Generate summaries |
| 7. Combining data | Joins and subqueries | Query multiple tables |
| 8. Programmability | Variables, IF...ELSE, loops, procedures, functions | Write more powerful T-SQL |
| 9. Database concepts | Views, indexes, normalization, transactions | Understand database design and behavior |
| 10. Advanced SQL Server | CTEs, window functions, triggers, execution plans, security and backup | Build stronger practical skills |

# 34. Practice Questions

Try these questions using the `Students` table created earlier.

## Beginner

1. What is data?
2. What is information?
3. What is a database?
4. What is the full form of DBMS?
5. What is the difference between DBMS and RDBMS?
6. What is SQL?
7. What is T-SQL?
8. What is the difference between SQL and SQL Server?
9. What is a table?
10. What is the difference between a row and a column?

## SQL Practice

Assume the `Students` table contains `StudentID`, `Name`, `Age`, `Department` and `Marks`.

1. Display all students.
2. Display only student names.
3. Find students who scored more than 80 marks.
4. Find students from the CSE department.
5. Display students in descending order of marks.
6. Find the highest marks.
7. Count the total number of students.
8. Display the unique department names.
9. Find students whose names start with `A`.
10. Find the average marks of all students.

## Conceptual Practice

1. What is a primary key?
2. What is a foreign key?
3. What is a composite key?
4. What is a constraint?
5. Explain one-to-one, one-to-many and many-to-many relationships.
6. What is normalization?
7. What is an index?
8. What is a transaction?
9. Explain ACID properties.
10. What is the difference between DELETE, TRUNCATE and DROP?

# 35. Quick Glossary

| Term | Simple meaning |
|---|---|
| Data | Raw facts and values |
| Information | Data with meaning |
| Database | Organized collection of related data |
| DBMS | Software that manages databases |
| RDBMS | DBMS based on the relational model |
| SQL | Structured Query Language |
| T-SQL | Microsoft's SQL extension |
| SQL Server | Microsoft's relational database management system |
| SSMS | Tool for managing and querying SQL Server |
| Table | Data organized in rows and columns |
| Row | One record |
| Column | One attribute or property |
| Schema | Logical namespace for database objects |
| Primary Key | Key that uniquely identifies a row |
| Foreign Key | Key that references a key in another table |
| Constraint | Rule enforced on data |
| Query | Request or instruction sent to a database |
| Join | Combines related rows from tables |
| View | Named query that can be used like a virtual table |
| Stored Procedure | Saved group of SQL statements |
| Function | Database object that returns a value or table |
| Index | Data structure that can help queries find rows efficiently |
| Transaction | Logical unit of database work |
| Normalization | Organizing data to reduce duplication and anomalies |
| NULL | Missing, unknown or not-applicable value |

---

## 🎯 Final Advice

Do not try to memorize every SQL command. First understand **why** a command is used, then practice writing it.

A good beginner learning sequence is:

**Understand DBMS → Understand RDBMS → Learn SQL → Learn T-SQL → Practice SQL Server queries → Build a small database project.**

The best way to learn is to create your own small `CollegeDB` database, add students and departments, connect the tables, and solve questions using queries.

**Happy Learning! 🚀**
