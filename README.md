# Student Management REST API

A simple RESTful web application built with Java and Spring Boot that manages student information. It supports the four basic CRUD operations (Create, Read, Update, Delete) through REST endpoints and stores data in memory.

## Features

- Add a new student
- View all students
- View a student by ID
- Update an existing student
- Delete a student
- Input validation with clear error messages
- Proper HTTP status codes (200, 201, 400, 404, 409) using `ResponseEntity`

## Tech Stack

- Java 17
- Spring Boot 3.x (Spring Web)
- Maven
- Postman (API testing)
- Storage: in-memory `LinkedHashMap` (no database)

## Project Structure

```
studentapi
├── pom.xml
└── src/main/java/com/example/studentapi
    └── StudentapiApplication.java
```

`StudentapiApplication.java` contains everything in one file:

| Part | Purpose |
|------|---------|
| `StudentapiApplication` | Main class that starts the Spring Boot app |
| `Student` | Model class with id, name, email, department, semester |
| `StudentController` | REST controller that handles all API requests |

## Getting Started

### Prerequisites

- JDK 17 or higher
- IntelliJ IDEA (or any Java IDE)
- Postman (for testing)

### Run the project

1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/student-management-rest-api.git
   ```
2. Open the project folder in IntelliJ IDEA and wait for Maven to finish loading.
3. Run `StudentapiApplication` (green ▶ button next to `main`).
4. When the console shows `Started StudentapiApplication`, the API is available at `http://localhost:8080`.

You can also run it from the terminal:

```bash
mvn spring-boot:run
```

> Opening `http://localhost:8080` alone shows a "Whitelabel Error Page". That is expected, because the API lives under `/api/students`.

## API Endpoints

| Method | Endpoint | Description | Success Status |
|--------|----------|-------------|----------------|
| POST | `/api/students` | Add a student | 201 Created |
| GET | `/api/students` | Get all students | 200 OK |
| GET | `/api/students/{id}` | Get a student by ID | 200 OK |
| PUT | `/api/students/{id}` | Update a student | 200 OK |
| DELETE | `/api/students/{id}` | Delete a student | 200 OK |

### Error responses

| Status | When it happens |
|--------|-----------------|
| 400 Bad Request | Missing or invalid fields (empty name, email without `@`, id ≤ 0) |
| 404 Not Found | No student exists with the given ID |
| 409 Conflict | A student with the same ID already exists |

### Example

**Request:** `POST /api/students`

```json
{
  "id": 101,
  "name": "Rahim Ahmed",
  "email": "rahim@gmail.com",
  "department": "CSE",
  "semester": "5th"
}
```

**Response:** `201 Created`

```json
{
  "id": 101,
  "name": "Rahim Ahmed",
  "email": "rahim@gmail.com",
  "department": "CSE",
  "semester": "5th"
}
```

## Screenshots

Postman tests for each endpoint:

| Operation | Screenshot |
|-----------|------------|
| Add student (POST) | ![POST](screenshots/01-post.png) |
| Get all students (GET) | ![GET all](screenshots/02-get-all.png) |
| Get student by ID (GET) | ![GET by id](screenshots/03-get-by-id.png) |
| Update student (PUT) | ![PUT](screenshots/04-put.png) |
| Delete student (DELETE) | ![DELETE](screenshots/05-delete.png) |

## What I Learned

- How to create a Spring Boot project and run it with Maven
- How REST APIs work and how HTTP methods map to CRUD operations
- Using `@RestController`, `@RequestMapping`, `@PathVariable`, and `@RequestBody`
- Returning custom status codes and messages with `ResponseEntity`
- Testing APIs with Postman

## Future Improvements

- Store data in a real database (MySQL or PostgreSQL) using Spring Data JPA
- Use Bean Validation annotations (`@Valid`, `@NotBlank`, `@Email`)
- Add a service layer and a global exception handler
- Add pagination and search
- Write unit tests

## Author

**Dipu Mondol**
ICT Student, Mawlana Bhashani Science and Technology University (MBSTU)
GitHub: [your-username](https://github.com/your-username)
