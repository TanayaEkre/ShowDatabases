# Student Display using Java JDBC and Oracle 10g

## Project Overview
This project demonstrates how to **connect a Java program to an Oracle 10g database using JDBC** and **display all student records** in a tabular format. This is part of a series of tasks for learning CRUD operations in real-world Java applications.

**Task Objective:**
- Connect Java to Oracle 10g database.
- Retrieve all student records from the `students` table.
- Display the data neatly in the console.
- Understand JDBC `Statement` and `ResultSet` usage.

---

## Table Structure

**Table Name:** `students`

| Column | Data Type    |
|--------|--------------|
| RollNo | NUMBER       |
| name   | VARCHAR2(50) |
| age    | NUMBER       |

**Sample Data Inserted:**
```sql
INSERT INTO students (id, name, age) VALUES (1, 'Tanaya', 21);
INSERT INTO students (id, name, age) VALUES (2, 'Snehal', 21);
INSERT INTO students (id, name, age) VALUES (3, 'Poo', 22);
INSERT INTO students (id, name, age) VALUES (3, 'Anj', 21);
INSERT INTO students (id, name, age) VALUES (3, 'Vaid', 21);
COMMIT;