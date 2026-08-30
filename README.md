# Student Management System

A simple Java console application for managing student records, built with JDBC and MySQL. It provides a menu-driven interface to add, update, delete, search, and export student data.

## Features

- **Add Student** — Create a new student record with details such as ID, name, and other academic information.
- **Update Student** — Modify existing student records.
- **Delete Student** — Remove a student record from the database.
- **View Students** — List all student records currently stored.
- **Search** — Look up a student by ID or name.
- **CSV Export** — Export student records to a CSV file for offline reporting and record-keeping.

## Tech Stack

- **Language:** Java
- **Database:** MySQL
- **Connectivity:** JDBC
- **Interface:** Command-line (menu-driven)

## Project Structure

```
Student-Management/
├── src/                # Java source files
├── sql/                # Database schema / setup scripts (if applicable)
├── README.md
└── ...
```

> Update this section to match the actual folder layout in the repository.

## Getting Started

### Prerequisites

- Java JDK 8 or higher
- MySQL Server
- MySQL Connector/J (JDBC driver)

### Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/gnaneswar666/Student-Management.git
   cd Student-Management
   ```

2. Create the database and required tables in MySQL. Update the connection details (URL, username, password) in the JDBC connection class to match your local MySQL setup.

3. Compile and run the application:
   ```bash
   javac -d bin src/*.java
   java -cp bin:lib/mysql-connector-j.jar Main
   ```
   *(Adjust the classpath and main class name to match your actual project structure.)*

4. Follow the on-screen menu to add, update, delete, search, or export student records.

## Sample Menu

```
===== STUDENT MANAGEMENT SYSTEM =====
1. Add Student
2. View Students
3. Update Student
4. Delete Student
5. Search Student
6. Export to CSV
7. Exit
Select an option:
```

## Future Improvements

- Add a graphical user interface (JavaFX / Swing)
- Add input validation and better error handling
- Add authentication for admin access
- Support for course/attendance management

## Author

**C. Gnaneswar Reddy**
[GitHub](https://github.com/gnaneswar666) · [LinkedIn](https://www.linkedin.com/in/gnaneswar-reddy-5549662b9/)

## License

This project is open source and available for educational use.
