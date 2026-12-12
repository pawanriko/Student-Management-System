<h1 align="center">🎓 Student Management System (C++)</h1>

<p align="center"><b>C++ console app + a pretty web face</b> — same records, same rules, same students.txt file.</p>

<p align="center">
  <a href="https://pawanriko.github.io/Student-Management-System/"><img src="https://img.shields.io/badge/Live%20Demo-00599C?style=for-the-badge&logo=githubpages&logoColor=white" alt="Live Demo"></a>
  <img src="https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" alt="C++">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge" alt="MIT License"></a>
</p>

<p align="center">
  <img src=".github/images/animated-header.svg" alt="Student Management System animated banner" width="100%" />
</p>

<p align="center">
  <img src=".github/images/typing.svg" alt="Student Management System rotating taglines" width="620" />
</p>

<img src="screenshots/live.jpg" alt="Student Management System web UI — stats cards, students table and add-student form" width="100%" />

[![My Skills](https://skillicons.dev/icons?i=cpp,html,css,js,git,github)](https://skillicons.dev)

A robust console-based Student Management System built using C++. This project allows users to manage student records efficiently through a simple menu-driven interface while demonstrating core programming concepts such as Object-Oriented Programming, File Handling, Data Validation, and CRUD Operations.

## Try it live

<table>
  <tr>
    <td valign="top">

**🌐 Live (web version):** [pawanriko.github.io/Student-Management-System/](https://pawanriko.github.io/Student-Management-System/) — search, add, edit and delete students right in the browser; import/export works with the same `.txt` records as the console app.

    </td>
    <td align="center" valign="top">
      <img src="docs/qr-live.png" alt="QR code to open the Student Management System live demo" width="150" /><br/>
      <sub><b>Scan to open<br/>on your phone</b></sub>
    </td>
  </tr>
</table>

## How it works

```mermaid
flowchart TD
    Start([Start]) --> Load[Load records from students.txt]
    Load --> Menu[Show menu]
    Menu --> Choice{Choose}
    Choice -->|1 Add| Add[Validate input → append record]
    Choice -->|2 Search| Search[Find by ID]
    Choice -->|3 Update| Update[Edit record]
    Choice -->|4 Delete| Delete[Remove record]
    Choice -->|5 View| View[List all records]
    Choice -->|6 Exit| Save[Save to students.txt]
    Add --> SaveFile[Save to students.txt]
    Update --> SaveFile
    Delete --> SaveFile
    SaveFile --> Menu
    Search --> Menu
    View --> Menu
    Save --> End([Exit])
```
---

<p align="center">
  <img src=".github/images/workflow.svg" alt="Student Management System animated workflow diagram" width="100%" />
</p>

<p align="center">
  <img src=".github/images/demo.svg" alt="Student Management System animated product demo" width="720" />
</p>

## 🚀 Features

### Student Management

* Add new students
* Search students by ID
* Update existing student records
* Delete student records
* View all student records

### Data Validation

* Prevents duplicate student IDs
* Validates numeric inputs
* Restricts age between 1 and 120
* Rejects empty names and courses
* Handles invalid user input gracefully

### File Persistence

* Stores records in a local file (`students.txt`)
* Automatically saves changes
* Loads records on startup

### Error Handling

* Detects malformed records
* Uses exception handling to prevent crashes
* Skips corrupted data safely

---

## 🛠 Technologies Used

[![My Skills](https://skillicons.dev/icons?i=cpp)](https://skillicons.dev)

* C++
* STL (Vector, Algorithm, String)
* File Handling (`fstream`)
* Exception Handling
* Object-Oriented Programming (OOP)

---

## 📂 Project Structure

```text
Student-Management-System/
│
├── StudentManagementSystem.cpp
├── students.txt
├── Description
├── index.html
├── README.md
└── LICENSE
```

---

## 📋 Sample Menu

```text
===============================
   STUDENT MANAGEMENT SYSTEM
===============================
1. Add Student
2. Search Student
3. Update Student
4. Delete Student
5. View All Students
6. Exit
```

---

## 💾 Data Storage Format

Student records are stored in a text file using comma-separated values:

```text
ID, Name, Age, Course
```

Example:

```text
101, John Doe,20, Computer Science
102, Sarah Khan,19, Information Technology
103, Rahul Sharma,21, Electronics
```

---

## 📚 Concepts Demonstrated

* Classes and Objects
* Encapsulation
* Functions and Modular Programming
* STL Vector Container
* Sorting Algorithms
* Searching Techniques
* File Handling
* Exception Handling
* Input Validation
* CRUD Operations

---

## 🔧 How to Compile and Run

### Compile

```bash
g++ StudentManagementSystem.cpp -o sms
```

### Run

```bash
./sms
```

---


## 🎯 Future Improvements

* Student Attendance Tracking
* GPA Management
* Course Management System
* Database Integration (SQLite/MySQL)
* GUI Version
* Export Records to CSV

---

## 👨‍💻 Author

**Pawan**

Built as a portfolio project to practice C++ programming, file handling, input validation, and software design fundamentals.

---

## ⭐ If you found this project useful, consider giving it a star.
