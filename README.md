# GESCOM · Backend

REST API for **GESCOM**, a CRM (customer relationship management) application for sales teams. It was the final project of my Master's Degree in Programming and Web Application Development, built as a team between June and July 2025.

The Angular frontend lives in [crm-frontend](https://github.com/guillermorejon/crm-frontend).

## Features

- **Customers and contacts:** create, edit, search and delete customers and their contact people.
- **Sales tasks:** create and track tasks by customer, by user and by status.
- **Master data:** brands, chains, sectors and zones to classify customers.
- **Users and roles:** sign-up, login and user management with different roles.

## Tech stack

- **Java 21** and **Spring Boot 3.4**
- **Spring Web** for the REST API
- **Spring Data JPA** with Hibernate and **MySQL**
- **Spring Security** with **JWT** (JSON Web Token) stored in an `httpOnly` cookie
- Passwords hashed with **BCrypt**
- **springdoc-openapi** for API documentation with Swagger UI
- **Docker** and Docker Compose
- Maven and Lombok

## Project structure

```
src/main/java/org/ediae/tfm/crmapi
├── controller   → REST endpoints for each entity
├── service      → business logic (interfaces and implementations)
├── repository   → data access with Spring Data JPA
├── entity       → JPA entities (Customer, Contact, Task, AppUser, Role…)
├── security     → JWT generation, validation and authentication filter
├── config       → security and CORS configuration
├── dto          → request objects (e.g. LoginRequest)
└── exception    → general exception and error handling
```

## Authentication

1. The user logs in at `POST /appUser/login`.
2. The backend checks the credentials and returns the JWT in an `httpOnly` cookie.
3. On every request, a filter (`JwtAuthFilter`) reads the cookie, validates the token and authenticates the user.
4. Every route is protected except login, sign-up and logout.

## Running locally

Requirements: Java 21, Maven and MySQL (or Docker).

1. Create a MySQL database called `crm_db`.
2. Set the database credentials as environment variables:

```bash
export DB_USERNAME=root        # optional, defaults to root
export DB_PASSWORD=your_password
```

3. Start the application:

```bash
mvn spring-boot:run
```

The API runs at `http://localhost:8081` and the Swagger documentation at `http://localhost:8081/crm_db.html`.
