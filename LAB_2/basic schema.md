CREATE DATABASE StudentPracticeDB;

USE StudentPracticeDB;

-- CREATE TABLE
CREATE TABLE Student
(
    StudentID INT,
    StudentName VARCHAR(50),
    Age INT,
    Gender VARCHAR(10),
    City VARCHAR(50),
    Course VARCHAR(50),
    Fees DECIMAL(10,2)
);

-- INSERT ONE RECORD
INSERT INTO Student
VALUES (101, 'Rahul Patel', 20, 'Male', 'Rajkot', 'Computer Science', 45000.00);

-- INSERT MULTIPLE RECORDS
INSERT INTO Student
VALUES
(102, 'Priya Shah', 19, 'Female', 'Ahmedabad', 'Information Technology', 42000.00),
(103, 'Amit Joshi', 21, 'Male', 'Surat', 'Computer Science', 45000.00),
(104, 'Neha Mehta', 20, 'Female', 'Vadodara', 'Data Science', 48000.00),
(105, 'Karan Dave', 22, 'Male', 'Rajkot', 'Web Development', 40000.00),
(106, 'Riya Patel', 19, 'Female', 'Jamnagar', 'Information Technology', 42000.00);

-- INSERT RECORD WITH SOME MISSING VALUES
INSERT INTO Student (StudentID, StudentName, Age, City)
VALUES (107, 'Dev Sharma', 20, 'Morbi');

-- DISPLAY ALL RECORDS
SELECT * FROM Student;
