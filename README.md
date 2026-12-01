# Student Management System

A Java console application for managing student records with MySQL persistence through JDBC.

## Features
- Add student records
- View all students
- Search by name, email, or course
- Update student details
- Delete student records
- Prepared statements for database operations

## Technology
Java 17, Maven, MySQL, JDBC

## Setup
1. Install JDK 17+, Maven, and MySQL.
2. Run `database/schema.sql` in MySQL Workbench or the MySQL command line.
3. Set database environment variables if your local credentials differ:
   - `DB_URL` (default: `jdbc:mysql://localhost:3306/student_db?useSSL=false&serverTimezone=UTC`)
   - `DB_USER` (default: `root`)
   - `DB_PASSWORD` (default: empty)
4. From this folder, run `mvn compile`.
5. Run the main class `com.sumit.students.Main` from your IDE, or use your preferred Maven exec configuration.

## Notes
This is a learning/portfolio project. Test the database connection and each CRUD operation in your own environment before describing it as fully tested.
