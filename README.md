# Student Management System

A web-based Student Management System built with **JSP**, **Servlets**, and **Filters**, backed by **MySQL** through **JDBC**. It provides a browser-based interface for managing student records — add, update, delete, view, and search — with a servlet-driven backend and filter-based request handling.

## Features

- **Student Records Management** — Add, update, delete, and view student records through JSP forms and pages.
- **Servlet-Based Controllers** — Business logic and request/response handling implemented via Java Servlets.
- **Filters** — Cross-cutting concerns such as authentication and request/session validation handled through Servlet Filters.
- **MySQL Integration** — Persistent storage of student data via JDBC.
- **Dynamic JSP Views** — Server-rendered pages for forms and tabular record views.

## Tech Stack

- **Language:** Java
- **Web Layer:** JSP (Java Server Pages)
- **Controllers:** Servlets
- **Request Handling:** Servlet Filters
- **Database:** MySQL
- **Connectivity:** JDBC
- **Server:** Apache Tomcat (or any Servlet-compatible container)

## Project Structure

```
Student-Management/
├── src/                    # Java source files (Servlets, DAO, model classes)
├── WebContent/ (or webapp) # JSP pages, static assets
│   ├── WEB-INF/
│   │   └── web.xml         # Servlet & filter mappings
│   └── *.jsp                # JSP pages (forms, list views, etc.)
├── sql/                    # Database schema / setup scripts (if applicable)
└── README.md
```



## Getting Started

### Prerequisites

- Java JDK 8 or higher
- Apache Tomcat (or another Servlet/JSP container)
- MySQL Server
- MySQL Connector/J (JDBC driver)

### Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/gnaneswar666/Student-Management.git
   cd Student-Management
   ```

2. Create the required database and tables in MySQL, and update the database connection details (URL, username, password) in the JDBC connection class/config to match your local setup.

3. Import the project into your IDE (Eclipse / IntelliJ) as a Dynamic Web Project, or build it with your preferred build tool.

4. Deploy the application to Apache Tomcat (or your configured servlet container).

5. Start the server and open the application in your browser, e.g.:
   ```
   http://localhost:8080/Student-Management/
   ```

6. Use the web interface to add, update, delete, view, and search student records.

## Future Improvements

- Add proper authentication/authorization (login, roles)
- Add input validation on both client and server side
- Migrate to a modern frontend (React/Angular) with a REST API backend
- Add pagination and search filters for large record sets
- Containerize with Docker for easier deployment

## Author

**C. Gnaneswar Reddy**
[GitHub](https://github.com/gnaneswar666) · [LinkedIn](https://www.linkedin.com/in/gnaneswar-reddy-5549662b9/)

## License

This project is open source and available for educational use.
