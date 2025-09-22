# Student Records Management System - Database Schema

## 📌 Project Overview
This project implements a **Student Records Management System** using **MySQL**.  
It is designed to store information about students, instructors, departments, courses, and course enrollments.  
The schema follows **database normalization principles (up to 3NF)** to eliminate redundancy and ensure data integrity.

This is the solution for **Assignment – Question 1: Build a Complete Database Management System**.

---

## 🛠️ Database Schema

**Database Name:** `StudentRecordsDB`

### Tables and Relationships
1. **Departments**
   - Stores department/faculty details.
   - One department can have many students and courses.

2. **Instructors**
   - Stores instructor details.
   - Each instructor belongs to one department.
   - One instructor can teach many courses.

3. **Students**
   - Stores student details.
   - Each student belongs to one department.

4. **Courses**
   - Stores course details.
   - Each course belongs to one department and is taught by one instructor.

5. **Enrollments**
   - Junction table to represent **Many-to-Many** relationship between Students and Courses.
   - Tracks when a student enrolled and their grade.

---

## 🔗 ERD (Entity Relationship Diagram)
Departments
├──< Students
├──< Instructors
└──< Courses

Instructors
└──< Courses

Students
└──< Enrollments >── Courses


- `DepartmentID` links **Departments → Students, Instructors, Courses**  
- `InstructorID` links **Instructors → Courses**  
- `Enrollments` bridges **Students ↔ Courses (Many-to-Many)**  

---

## ⚡ How to Run

1. Install MySQL server (local or hosted).
2. Clone this repository:
   ```bash
   git clone https://github.com/<your-username>/student-records-db.git
   cd student-records-db

Switch to the database:

USE StudentRecordsDB;
SHOW TABLES;

✅ Features

Well-structured tables with PRIMARY KEY and FOREIGN KEY constraints.

NOT NULL and UNIQUE constraints for data integrity.

Supports One-to-Many and Many-to-Many relationships.

Indexed for better performance on lookups.

📅 Submission Info

Assignment: Database Management System (Question 1)

Deadline: 25th September 2025

Student: Aisha Muhammad Ibrahim


