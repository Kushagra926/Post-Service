# Post Service 

## 📌 Overview

The **Post Service** is a RESTful backend application built using **Spring Boot** and **PostgreSQL**. It allows users to create, view, and manage posts with optional media attachments. The application follows **clean layered architecture**, implements **JWT-based authentication**, and enforces **role-based authorization**.

This project is designed as a **real-world backend service** and demonstrates best practices such as DTO-based API design, global exception handling, pagination, and secure authentication.

---

## 🎯 Features

### 🔐 Authentication & Authorization

* User registration and login
* Password encryption using BCrypt
* JWT-based stateless authentication
* Role-based authorization (`USER`, `ADMIN`)
* Secure endpoints using Spring Security

### 📝 Post Management

* Create a post with optional media (image/video)
* Fetch all posts (public)
* Fetch a single post by ID
* Delete a post
* Ownership validation (users can delete only their own posts)
* Admin privilege to delete any post

### 🖼️ Media Handling

* Upload media using multipart requests
* Store files on local file system
* Persist media file path in database

### 📄 Pagination & Sorting

* Fetch posts with pagination support
* Sort posts by creation date

### 🧱 Clean Architecture & Best Practices

* Layered architecture (Controller → Service → Repository)
* DTO-based request/response handling
* Global exception handling with proper HTTP status codes
* Input validation

---

## 🏗️ High-Level Architecture

```
Client (Frontend / Postman)
        ↓
Spring Security (JWT Filter)
        ↓
Controller Layer (REST APIs)
        ↓
Service Layer (Business Logic)
        ↓
Repository Layer (JPA / Hibernate)
        ↓
PostgreSQL Database
        ↓
Local File System (Media Storage)
```

---

## 🔐 JWT Authentication Flow

1. User logs in using credentials
2. Server validates credentials
3. JWT token is generated and returned
4. Client sends JWT in `Authorization` header
5. JWT filter validates token on every request
6. Authorized request proceeds to controller

---

## 🚀 How to Run the Project

1. Clone the repository

```bash
git clone https://github.com/Kushagra926/Post-Service.git
```

2. Configure PostgreSQL database
3. Update `application.properties`
4. Run the application

```bash
mvn spring-boot:run
```

5. Test APIs using Postman

---

## 🛠️ Tech Stack

* Java
* Spring Boot
* Spring Security
* JWT
* Spring Data JPA
* PostgreSQL
* Maven
* IntelliJ IDEA
* Git & GitHub


---

## ⭐ Conclusion

This project demonstrates real-world backend development using Spring Boot, focusing on clean architecture, security, and scalability. It is well-suited for learning purposes as well as backend developer interviews.
