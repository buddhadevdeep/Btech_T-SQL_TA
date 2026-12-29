
# DBMS Basics – SQL Server

## Introduction

This README explains the basics of DBMS and SQL Server in simple language.

You will learn:

1. What is a database?
2. How to create and manage a database.
3. What is a table?
4. How to create and manage a table.
5. How to insert data into a table.

---

## 1. What is a Database?

A **database** is a place where we store data in an organized way.

For example, a college needs to store:
- Student details
- Teacher details
- Course details
- Exam results

We can store all this information in one database named `CollegeDB`.

### Example

```text
CollegeDB
    |
    |---- Students
    |---- Teachers
    |---- Courses
    |---- Results
```

A database contains tables, and tables contain data.

### What is SQL Server?

**Microsoft SQL Server** is software used to store and manage databases.

We use SQL commands to communicate with SQL Server.

### Important Terms

| Term | Meaning |
|---|---|
| DBMS | Software used to manage databases |
| SQL | Language used to work with databases |
| T-SQL | Microsoft's version of SQL used in SQL Server |
| SQL Server | Microsoft's database management system |
| SSMS | Software used to connect to SQL Server and write queries |

### How to Execute a Query?

1. Open SQL Server Management Studio (SSMS).
2. Connect to your SQL Server.
3. Click on **New Query**.
4. Write your SQL command.
5. Press `F5` or click **Execute**.

---

## 2. Database Commands

### 2.1 Create a Database

The `CREATE DATABASE` command creates a new database.

**Syntax:**

```sql
CREATE DATABASE database_name;
```

**Example:**

```sql
CREATE DATABASE CollegeDB;
```

Now a database named `CollegeDB` is created.

### 2.2 View All Databases

To see all databases available in SQL Server:

```sql
SELECT name FROM sys.databases;
```

### 2.3 Select a Database

The `USE` command selects the database in which you want to work.

```sql
USE CollegeDB;
```

After executing this command, your queries will work with `CollegeDB` unless you select another database.

### 2.4 Rename a Database

Use `ALTER DATABASE` to rename a database.

```sql
ALTER DATABASE CollegeDB
MODIFY NAME = StudentDB;
```

Now the database name is `StudentDB`.

### 2.5 Delete a Database

The `DROP DATABASE` command permanently deletes a database.

```sql
DROP DATABASE StudentDB;
```

**Important:** This deletes the database and its data. Be careful when using this command.

---

## 3. What is a Table?

A **table** is used to store data in rows and columns.

For example, a Students table:

| StudentID | Name | Age | City |
|---|---|---|---|
| 1 | Rahul | 20 | Rajkot |
| 2 | Amit | 21 | Ahmedabad |
| 3 | Priya | 19 | Surat |

### Important Terms

- **Table:** Collection of related data.
- **Column:** Represents one type of information, such as Name or Age.
- **Row:** Contains complete information about one record.
- **Cell:** One individual value in a table.

### 3.1 Common Data Types

Data types define what kind of information a column can store.

| Data Type | Use | Example |
|---|---|---|
| INT | Whole numbers | 10, 20 |
| VARCHAR(50) | Text | Rahul |
| CHAR(10) | Fixed-length text | ABC |
| DATE | Date | 2026-12-29 |
| DECIMAL(10,2) | Decimal numbers | 4500.50 |
| BIT | True or False | 1 or 0 |

---

## 4. Table Constraints

Constraints are rules applied to table columns to control the data.

| Constraint | Meaning |
|---|---|
| PRIMARY KEY | Uniquely identifies each row |
| NOT NULL | Does not allow empty values |
| UNIQUE | Does not allow duplicate values |
| FOREIGN KEY | Connects two tables |
| DEFAULT | Adds a default value |
| CHECK | Allows values that satisfy a condition |

### Example

```sql
CREATE TABLE Students (
    StudentID INT PRIMARY KEY,
    Name VARCHAR(50) NOT NULL,
    Email VARCHAR(100) UNIQUE,
    Age INT CHECK (Age >= 18),
    City VARCHAR(50) DEFAULT 'Rajkot'
);
```

Here:

- `StudentID` must be unique and cannot be NULL.
- `Name` cannot be NULL.
- `Email` cannot contain duplicate values.
- `Age` must be 18 or above.
- `City` will be Rajkot if no value is provided.

---

## 5. Create a Table

The `CREATE TABLE` command creates a new table inside a database.

**Syntax:**

```sql
CREATE TABLE table_name (
    column1 datatype,
    column2 datatype
);
```

### Example

First, select the database:

```sql
USE CollegeDB;
```

Now create a Students table:

```sql
CREATE TABLE Students (
    StudentID INT,
    Name VARCHAR(50),
    Age INT,
    City VARCHAR(50)
);
```

Your table is now created.

### 5.1 View Table Structure

To see the columns and data types:

```sql
EXEC sp_help 'Students';
```

### 5.2 Add a New Column

Use `ALTER TABLE` to change an existing table.

```sql
ALTER TABLE Students
ADD Email VARCHAR(100);
```

Now the Students table has a new Email column.

### 5.3 Delete a Column

```sql
ALTER TABLE Students
DROP COLUMN Email;
```

### 5.4 Delete a Table

The `DROP TABLE` command deletes the complete table and its data.

```sql
DROP TABLE Students;
```

**Remember:** `DROP TABLE` deletes the table, not just its records.

---

## 6. Insert Data into a Table

The `INSERT INTO` command is used to add new records (rows) to a table.

### 6.1 Insert One Record

**Syntax:**

```sql
INSERT INTO table_name
VALUES (value1, value2, value3);
```

**Example:**

```sql
INSERT INTO Students
VALUES (1, 'Rahul', 20, 'Rajkot');
```

One student record is inserted.

### 6.2 Insert Data with Column Names

This is the recommended way to insert data.

```sql
INSERT INTO Students
(StudentID, Name, Age, City)
VALUES
(2, 'Amit', 21, 'Ahmedabad');
```

Here, we clearly mention which value belongs to which column.

### 6.3 Insert Multiple Records

We can insert multiple rows using one INSERT statement.

```sql
INSERT INTO Students
(StudentID, Name, Age, City)
VALUES
(3, 'Priya', 19, 'Surat'),
(4, 'Jay', 22, 'Rajkot'),
(5, 'Neha', 20, 'Vadodara');
```

All three records are inserted together.

### 6.4 Insert Data into Selected Columns

You do not need to provide values for every column if the other columns allow NULL or have a DEFAULT value.

```sql
INSERT INTO Students
(StudentID, Name)
VALUES
(6, 'Ravi');
```

The Age and City columns will receive their default values or NULL, depending on how the table was created.

### 6.5 Insert Default Values

If a column has a DEFAULT constraint, SQL Server can automatically use that value.

Example:

```sql
CREATE TABLE Employees (
    EmployeeID INT PRIMARY KEY,
    Name VARCHAR(50),
    City VARCHAR(50) DEFAULT 'Rajkot'
);
```

Insert without providing City:

```sql
INSERT INTO Employees
(EmployeeID, Name)
VALUES
(1, 'Karan');
```

City will automatically become `Rajkot`.

### 6.6 Insert Default Values for All Columns

If all columns have default values or allow NULL, you can use:

```sql
INSERT INTO Employees
DEFAULT VALUES;
```

### 6.7 Insert Data from Another Table

We can copy data from one table to another using `INSERT INTO ... SELECT`.

```sql
INSERT INTO NewStudents (StudentID, Name)
SELECT StudentID, Name
FROM Students;
```

The selected records from Students are inserted into NewStudents.

---

## 7. Important Rules of INSERT

Remember these rules while inserting data:

1. The number of values must match the number of specified columns.
2. Values must be in the same order as the column names.
3. Text values must be written inside single quotes (`' '`).
4. Numeric values usually do not need quotes.
5. Date values should be written in a valid date format, preferably `YYYY-MM-DD`.
6. A PRIMARY KEY cannot contain duplicate values.
7. A PRIMARY KEY cannot contain NULL.
8. A NOT NULL column must receive a value.
9. A UNIQUE column cannot contain duplicate values.
10. A FOREIGN KEY value must match an existing referenced value, unless NULL is allowed.
11. Values must satisfy CHECK constraints.
12. If a column has a DEFAULT value, you can skip it to use the default.
13. Always mention column names when possible.
14. Do not insert text into an incompatible numeric column.
15. If a column uses IDENTITY, SQL Server automatically generates its value.

---

## 8. What is IDENTITY?

`IDENTITY` automatically generates numbers for a column.

Example:

```sql
CREATE TABLE Students (
    StudentID INT IDENTITY(1,1) PRIMARY KEY,
    Name VARCHAR(50),
    Age INT
);
```

Here:

- First `1` = starting number.
- Second `1` = increase by 1 for every new record.

Now insert data:

```sql
INSERT INTO Students (Name, Age)
VALUES ('Rahul', 20);
```

SQL Server automatically generates StudentID.

For the next record, it generates the next identity value.

**Important:** Do not provide the StudentID manually during a normal INSERT into an IDENTITY column.

---

## 9. View Inserted Data

Use the `SELECT` command to see the records stored in a table.

### View All Columns

```sql
SELECT * FROM Students;
```

### View Selected Columns

```sql
SELECT Name, Age
FROM Students;
```

### View Records with a Condition

```sql
SELECT *
FROM Students
WHERE Age >= 20;
```

---

## 10. Complete Practical Example

Follow these steps in SSMS.

### Step 1: Create Database

```sql
CREATE DATABASE CollegeDB;
```

### Step 2: Select Database

```sql
USE CollegeDB;
```

### Step 3: Create Table

```sql
CREATE TABLE Students (
    StudentID INT PRIMARY KEY,
    Name VARCHAR(50) NOT NULL,
    Age INT,
    City VARCHAR(50)
);
```

### Step 4: Insert Records

```sql
INSERT INTO Students
(StudentID, Name, Age, City)
VALUES
(1, 'Rahul', 20, 'Rajkot'),
(2, 'Amit', 21, 'Ahmedabad'),
(3, 'Priya', 19, 'Surat');
```

### Step 5: Display Records

```sql
SELECT * FROM Students;
```

### Expected Output

| StudentID | Name | Age | City |
|---|---|---|---|
| 1 | Rahul | 20 | Rajkot |
| 2 | Amit | 21 | Ahmedabad |
| 3 | Priya | 19 | Surat |

Congratulations! You have created a database, created a table and inserted records.

---

## 11. Practice Questions

Try these questions yourself:

1. Create a database named `SchoolDB`.
2. Create a table named `Teachers`.
3. Add columns: TeacherID, Name, Subject and Salary.
4. Insert at least five teacher records.
5. Display all teacher records.
6. Display only Name and Subject.
7. Add a new column named Email.
8. Delete the Email column.
9. Create another table named `Courses`.
10. Insert three course records.

Try solving these questions without copying the examples.

---

## 12. Quick Revision

| Command | Purpose |
|---|---|
| CREATE DATABASE | Creates a database |
| USE | Selects a database |
| ALTER DATABASE | Changes database settings or name |
| DROP DATABASE | Deletes a database |
| CREATE TABLE | Creates a table |
| ALTER TABLE | Changes table structure |
| DROP TABLE | Deletes a table |
| INSERT INTO | Adds records |
| SELECT | Displays records |

### Remember This

- Database = Collection of organized data.
- Table = Data stored in rows and columns.
- Row = One complete record.
- Column = One type of information.
- Constraint = Rule applied to data.
- INSERT = Adds new records.
- SELECT = Displays records.

**Tip:** Practice every SQL query in SSMS. Writing and executing queries yourself is the best way to learn SQL.
