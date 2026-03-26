# Student Management System

## Description
This is a desktop-based Student Management System built using Java Swing. It allows users to manage student records with CRUD operations: add, update, delete, and view student data. All data is stored in a MySQL database for persistence. The system emphasizes modular design, clean UI, and robust database interaction.

## Features
- Add new student records
- Update existing student records
- Delete student records
- View all students in a tabular format
- Search/filter students (optional to implement)
- Data persistence with MySQL database

## Technologies Used
- *Language:* Java (JDK 8+)
- *UI:* Swing for desktop GUI
- *Database:* MySQL
- *Database Connectivity:* JDBC

## Project Structure
- *StudentManagementSystem.java* – Main GUI class, handles UI and event interactions  
- *StudentDAO.java* – Data Access Object for interacting with the database  
- *Student.java* – Student model class with getters/setters  
- *DBConnection.java* – Database connection utility  

## Database Setup
```sql
CREATE DATABASE student_db;

USE student_db;

CREATE TABLE students (
    id INT PRIMARY KEY AUTO_INCREMENT,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    age INT NOT NULL,
    course VARCHAR(100) NOT NULL
);
