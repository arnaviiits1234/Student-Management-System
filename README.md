# Student Management System

EJ Lab work including Lab experiments 3-9

## Features

- Create, read, update, and delete (CRUD) students
- Enroll students in courses (One-to-Many relationship)
- Search students by name, partial name, or email
- Pagination and alphabetical sorting
- Input validation with clean error messages
- HTTP Basic authentication with Spring Security
- Automated tests using JUnit and MockMvc

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Language** | Java 17+ |
| **Framework** | Spring Boot (Web MVC, Data JPA, Security, Validation) |
| **Database** | MySQL 8 |
| **Testing** | JUnit, MockMvc |
| **Build Tool** | Maven |

## How It Works

```mermaid
flowchart LR
    Client[Client: Browser / cURL] --> Security[Spring Security<br/>HTTP Basic]
    Security --> Controller[HelloController<br/>REST Endpoints]
    Controller --> Repo[Spring Data JPA<br/>Repositories]
    Repo --> DB[(MySQL Database)]
    Controller -. validation errors .-> Handler[GlobalExceptionHandler]
```

### Database Relationship

```mermaid
erDiagram
    STUDENTS ||--o{ COURSE : enrolls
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

## Project Structure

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

## Quick Setup

1. **Create the MySQL database:**
   ```sql
   CREATE DATABASE studentdb;
   ```
2. **Add your database password:**  
   Copy `application-local.properties.example` to `src/main/resources/application-local.properties` and set your MySQL root password:
   ```properties
   spring.datasource.password=YOUR_MYSQL_PASSWORD
   ```
3. **Run the app:**  
   Open the project in IntelliJ IDEA and run `StudentManagementApplication.java` (starts at `http://localhost:8081`).

## API Endpoints

All endpoints except `GET /hello` require HTTP Basic authentication (`admin` / `admin123`).

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/hello` | Public welcome endpoint (no auth required) |
| `GET` | `/students` | Get all students |
| `GET` | `/students/{id}` | Get a student and their courses |
| `POST` | `/students` | Create a new student |
| `PUT` | `/students/{id}` | Update a student |
| `DELETE` | `/students/{id}` | Delete a student |
| `GET` | `/students/page?page=0&size=2` | Get paginated students |
| `GET` | `/students/sort/name` | Get students sorted by name |
| `GET` | `/students/search/name/{name}` | Search by exact name |
| `GET` | `/students/search/name/contains/{keyword}` | Search by partial name |
| `GET` | `/students/search/email/{email}` | Search by email |
| `GET` | `/courses` | Get all courses |
| `POST` | `/students/{studentId}/courses` | Assign a course to a student |

### Sample cURL Commands

```bash
# Public endpoint
curl -i http://localhost:8081/hello

# Create a student
curl -i -u admin:admin123 -X POST http://localhost:8081/students \
  -H "Content-Type: application/json" \
  -d "{\"name\":\"Rahul\",\"email\":\"rahul@example.com\"}"

# Add a course to Student 1
curl -i -u admin:admin123 -X POST http://localhost:8081/students/1/courses \
  -H "Content-Type: application/json" \
  -d "{\"courseName\":\"Enterprise Java\",\"credits\":4}"
```
