# Student & Course Management API

A **Spring Boot** backend project built across **Labs 3–9** to manage student records and course enrollments with **MySQL**, request validation, automated tests, and **Spring Security** basic auth.

## What This Project Covers

- **CRUD & Persistence:** Full create, read, update, and delete operations backed by MySQL via Spring Data JPA
- **Queries & Filtering:** Search by exact name, partial name, or email, plus pagination and alphabetical sorting
- **Relationships:** One-to-many mapping linking a student to multiple courses
- **Validation & Errors:** Field checks (`@NotBlank`, `@Email`) with centralized `400 Bad Request` responses
- **Security & Testing:** HTTP Basic authentication on protected routes alongside JUnit and `MockMvc` tests

## Stack

- **Java 17+** & **Spring Boot** (Spring Web, Data JPA, Validation, Security)
- **MySQL** for relational storage
- **JUnit & MockMvc** for test coverage
- **Maven** for dependency management

## System Flow

```mermaid
flowchart LR
    A[HTTP Client] --> B[Spring Security]
    B --> C[HelloController]
    C --> D[JPA Repositories]
    D --> E[(MySQL)]
    C -. invalid input .-> F[GlobalExceptionHandler]
```

### Tables

```mermaid
erDiagram
    STUDENTS ||--o{ COURSE : has
    STUDENTS {
        int id PK
        string name
        string email
    }
    COURSE {
        int id PK
        string course_name
        int credits
        int student_id FK
    }
```

## Folder Layout

```text
.
├── pom.xml
├── application-local.properties.example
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

## Local Setup

1. Create the database in MySQL:
   ```sql
   CREATE DATABASE studentdb;
   ```
2. Copy `application-local.properties.example` to `src/main/resources/application-local.properties` and set your password:
   ```properties
   spring.datasource.password=YOUR_MYSQL_PASSWORD
   ```
3. Start `StudentManagementApplication.java` (runs on `http://localhost:8081`).

## Endpoints

`GET /hello` is open; all other routes use HTTP Basic auth (`admin` / `admin123`).

| Method | Path | Purpose |
| :--- | :--- | :--- |
| `GET` | `/hello` | Open test endpoint |
| `GET` | `/students` | List all students |
| `GET` | `/students/{id}` | Fetch one student and enrolled courses |
| `POST` | `/students` | Add a student |
| `PUT` | `/students/{id}` | Update a student's name and email |
| `DELETE` | `/students/{id}` | Remove a student |
| `GET` | `/students/page?page=0&size=2` | Paginated student list |
| `GET` | `/students/sort/name` | Students sorted by name |
| `GET` | `/students/search/name/{name}` | Exact name lookup |
| `GET` | `/students/search/name/contains/{keyword}` | Partial name search |
| `GET` | `/students/search/email/{email}` | Email lookup |
| `GET` | `/courses` | List all courses |
| `POST` | `/students/{studentId}/courses` | Add a course under a student |

## Quick Examples

```bash
curl -i http://localhost:8081/hello

curl -i -u admin:admin123 -X POST http://localhost:8081/students \
  -H "Content-Type: application/json" \
  -d "{\"name\":\"Rahul\",\"email\":\"rahul@example.com\"}"

curl -i -u admin:admin123 -X POST http://localhost:8081/students/1/courses \
  -H "Content-Type: application/json" \
  -d "{\"courseName\":\"Enterprise Java\",\"credits\":4}"
```
