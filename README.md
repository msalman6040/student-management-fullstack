# Student Management System — Full-Stack CRUD App

A full-stack web app for managing student records, built with a **Spring Boot + Hibernate** REST API and an **Angular** front end, backed by **MySQL**.

> Built during the Full Stack Java Developer bootcamp at RajaShekhar Trainings.

## Features
- Add, view, update and delete students (name, email, branch)
- REST API with a layered design: controller → service → DAO
- Hibernate `SessionFactory` persistence to MySQL
- Angular UI with routing, reactive forms, a data table and `HttpClient` services

## Tech stack
| Layer | Technology |
|---|---|
| Backend | Java 8, Spring Boot 2.2, Hibernate 5, Maven |
| Frontend | Angular 7, TypeScript, Bootstrap, angular-datatables |
| Database | MySQL |

## Project structure
```
backend/    Spring Boot REST API (controller, service, dao, model)
frontend/   Angular app (student-list, add-student, student.service)
```

## REST API
Base URL: `http://localhost:8080/api`

| Method | Endpoint | Description |
|---|---|---|
| POST | `/save-student` | Create a student |
| GET | `/students-list` | List all students |
| GET | `/student/{id}` | Get one student |
| POST | `/update-student/{id}` | Update a student |
| DELETE | `/delete-student/{id}` | Delete a student |

## Running locally
**1. Database**
```sql
CREATE DATABASE studentdb;
```
The table is created automatically by Hibernate (`hbm2ddl.auto=update`).

**2. Backend** (port 8080)
```bash
cd backend
# set your MySQL credentials (defaults: user root, empty password)
export DB_USERNAME=root
export DB_PASSWORD=yourpassword
./mvnw spring-boot:run
```

**3. Frontend** (port 4200)
```bash
cd frontend
npm install
npx ng serve
```
Open http://localhost:4200

## What I learned
- Structuring a Spring Boot app into controller, service and DAO layers
- Mapping entities with JPA annotations and querying with Hibernate HQL
- Connecting an Angular front end to a REST API and handling CORS
