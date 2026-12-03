# Student Management System (Spring Boot REST API)

A beginner-friendly **Spring Boot** REST API built across **Lab Experiments 3 to 9** for managing students and their enrolled courses using MySQL, Spring Data JPA, validation, automated tests, and Spring Security.

## Repository Structure

```text
.
├── pom.xml
├── application-local.properties.example
├── README.md
└── src
    ├── main
    │   ├── java/com/example/ucs067/studentmanagement
    │   │   ├── StudentManagementApplication.java
    │   │   ├── Student.java
    │   │   ├── Course.java
    │   │   ├── config/SecurityConfig.java
    │   │   ├── controller/HelloController.java
    │   │   ├── exception/GlobalExceptionHandler.java
    │   │   └── repository
    │   │       ├── StudentRepository.java
    │   │       └── CourseRepository.java
    │   └── resources/application.properties
    └── test
        ├── java/com/example/ucs067/studentmanagement/StudentManagementApplicationTests.java
        └── resources/application.properties
```

## Overview of Components

* **`Student.java` & `Course.java`**: JPA entities mapped to MySQL tables with a `One-to-Many` relationship (`@OneToMany` / `@ManyToOne`) and input validation (`@NotBlank`, `@Email`).
* **`repository/`**: `StudentRepository` and `CourseRepository` extending `JpaRepository`, including derived queries (`findByName`, `findByNameContaining`, `findByEmail`).
* **`controller/HelloController.java`**: REST endpoints for Student CRUD, searching, pagination, sorting, and assigning courses to students.
* **`exception/GlobalExceptionHandler.java`**: Centralized `@RestControllerAdvice` handler returning `400 Bad Request` JSON messages when validation fails.
* **`config/SecurityConfig.java`**: HTTP Basic Authentication keeping `GET /hello` public and protecting `/students` and `/courses` (`admin` / `admin123`).

## Setup & Configuration

1. Create a MySQL database named `studentdb`:
   ```sql
   CREATE DATABASE studentdb;
   ```
2. Copy `application-local.properties.example` to `src/main/resources/application-local.properties` and set your MySQL password.
3. Run `StudentManagementApplication.java` in your IDE (server starts on port `8081`).
