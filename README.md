# Employee Management System

A Java command-line application for managing employee records in a MySQL database.

## Features

- Add, update, search, and delete employees
- Update salary ranges with percentage increases
- Generate reports by job title, division, or full employee list

## Prerequisites

- Java JDK 8+
- MySQL Server 5.7+
- MySQL Connector/J (included in `lib/`)

## Setup

1. **Create the database:**
   ```sql
   CREATE DATABASE Presha;
   USE Presha;
   
   CREATE TABLE Employees (
       emp_id INT AUTO_INCREMENT PRIMARY KEY,
       first_name VARCHAR(50) NOT NULL,
       last_name VARCHAR(50) NOT NULL,
       ssn VARCHAR(11) NOT NULL UNIQUE,
       job_title VARCHAR(50),
       division VARCHAR(50),
       email VARCHAR(100),
       phone_number VARCHAR(20),
       hire_date DATE,
       salary DECIMAL(10, 2)
   );
   ```

2. **Update database credentials in `src/Main.java`:**
   ```java
   String url = "jdbc:mysql://localhost:3306/Presha";
   String user = "root";
   String password = "YOUR_PASSWORD";
   ```

## Running the Application

**Compile:**
```bash
javac -cp "lib/mysql-connector-j-8.2.0.jar" src/*.java
```

**Run:**
```bash
java -cp "lib/mysql-connector-j-8.2.0.jar:src" src.Main
```

On Windows, use semicolon instead of colon:
```bash
java -cp "lib/mysql-connector-j-8.2.0.jar;src" src.Main
```

## Menu Options

1. Add Employee
2. Update Employee
3. Search Employee (by ID, SSN, or name)
4. Update Salary Range
5. Delete Employee
6. Generate Report (Job Title)
7. Generate Report (Division)
8. Generate Full Employee Report
9. Exit

## Project Structure

- `src/Main.java` - Main application and menu
- `src/Employee.java` - Employee data model
- `src/EmployeeManager.java` - Database operations
- `src/ReportGenerator.java` - Report generation
- `lib/mysql-connector-j-8.2.0.jar` - MySQL JDBC driver

## Troubleshooting

- **Connection errors:** Check MySQL is running and credentials are correct
- **Table not found:** Verify the `Employees` table exists in `Presha` database
- **Compilation errors:** Ensure Java JDK is installed and JAR file path is correct
