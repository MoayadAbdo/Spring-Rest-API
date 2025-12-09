# 📘 Spring REST API – Demo Project

This project is a simple and clean **Spring Boot REST API** built using **Java 21**, **Spring Boot 4**, and **PostgreSQL**.  
It’s designed as a lightweight starter template for learning backend development and understanding how controllers, services, repositories, and the database all work together in a Spring application.

The API revolves around a single model — `SoftwareEngineer` — and demonstrates how to build and expose CRUD-like functionality in a clean, structured way.

---

## 🚀 Features

- Modern **Java 21** + **Spring Boot 4** setup  
- REST API built with **Spring Web (MVC)**  
- Database persistence via **Spring Data JPA**  
- **PostgreSQL** integration using Docker  
- Clean layered architecture:
  - **Controller → Service → Repository → Database**
- Simple domain model for easy learning and extension  
- Example API requests included (`requests.http`)  

---

## 🧰 Tech Stack

- **Java:** 21  
- **Framework:** Spring Boot 4  
- **Web:** Spring Web MVC  
- **Database:** PostgreSQL  
- **ORM:** JPA / Hibernate  
- **Build Tool:** Maven  

Dependencies are defined in `pom.xml` and kept intentionally minimal so the project stays easy to understand and modify.

---

## 📁 Project Structure

```text
src/
└── main/
    ├── java/com/amigoscode/springboot/
    │   ├── Application.java
    │   ├── SoftwareEngineer.java
    │   ├── SoftwareEngineerController.java
    │   ├── SoftwareEngineerService.java
    │   └── SoftwareEngineerRepository.java
    └── resources/
        ├── application.properties
        ├── static/
        └── templates/
