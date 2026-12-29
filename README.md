# Employee Database Management System using MySQL

## Project Overview

This project focuses on creating and managing an Employee Database using MySQL. It demonstrates the practical implementation of Data Definition Language (DDL) commands and database constraints to create, modify, and maintain relational database structures. The database consists of three interconnected tables: Employees, Departments, and Location.

## Project Objectives

- Create an Employee Database using MySQL.
- Design and manage relational database tables.
- Establish relationships using Primary Keys and Foreign Keys.
- Perform table modifications using ALTER commands.
- Implement RENAME, TRUNCATE, and DROP operations.
- Apply database constraints to maintain data integrity.
- Understand SQL database management operations.

## Database Structure

The project contains three main tables.

### 1. Departments Table

Stores department-related information.

- department_id – Primary Key
- department_name – Department Name

### 2. Location Table

Stores organizational location details.

- location_id – Primary Key
- location_name – Location Name

### 3. Employees Table

Stores employee-related information.

- employee_id – Primary Key
- employee_name – Employee Name
- gender – Employee Gender
- age – Employee Age
- hire_date – Date of Joining
- designation – Job Designation
- salary – Employee Salary
- department_id – Foreign Key
- location_id – Foreign Key

## SQL Concepts Implemented

### 1. DDL Commands (Data Definition Language)

The following SQL commands were implemented:

- CREATE DATABASE – Creates a new database.
- CREATE TABLE – Creates database tables.
- ALTER TABLE – Modifies existing table structures.
- RENAME TABLE – Renames existing tables.
- TRUNCATE TABLE – Removes all records from a table.
- DROP TABLE – Deletes a table.
- DROP DATABASE – Deletes an entire database.

### 2. Database Constraints

The following constraints were implemented:

| Constraint | Description |
|------------|-------------|
| PRIMARY KEY | Uniquely identifies each record |
| FOREIGN KEY | Establishes relationships between tables |
| NOT NULL | Prevents NULL values |
| UNIQUE | Prevents duplicate values |
| CHECK | Validates data based on a condition |
| DEFAULT | Assigns a default value |
| AUTO_INCREMENT | Automatically generates unique IDs |

## Database Relationships

The Employees table is connected to the Departments and Location tables using Foreign Keys.

- Employees.department_id references Departments.department_id.
- Employees.location_id references Location.location_id.

These relationships help maintain referential integrity and consistency across the database.

## Project Implementation

The project was completed in the following stages:

1. Created the Employee database.
2. Created Departments, Location, and Employees tables.
3. Established relationships using Primary Keys and Foreign Keys.
4. Modified table structures using ALTER commands.
5. Renamed the required tables.
6. Practiced TRUNCATE and DROP commands.
7. Recreated the database to implement constraints.
8. Verified table structures and database objects using SQL queries.

## SQL Verification Commands 

The following SQL commands were used to verify database and table structures.

```sql

USE employee;

SHOW TABLES;

DESC departments;

DESC location;

DESC employees;

SELECT employees;
