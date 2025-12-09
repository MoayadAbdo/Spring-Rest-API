# Spring REST API – Software Engineers

This is a simple **Spring Boot 4** REST API built with **Java 21**, **Spring Web (MVC)**, **Spring Data JPA**, and **PostgreSQL**.  
It exposes endpoints to manage `SoftwareEngineer` entities and demonstrates a clean layered architecture:

> Controller → Service → Repository → PostgreSQL

---

## 🚀 Features

- Java **21**
- Spring Boot **4.0.0**
- REST API using **spring-boot-starter-webmvc**
- Persistence with **Spring Data JPA**
- **PostgreSQL** database (via Docker)
- Simple layered architecture:
  - `Application` (entry point)
  - `SoftwareEngineerController`
  - `SoftwareEngineerService`
  - `SoftwareEngineerRepository`
  - `SoftwareEngineer` JPA entity
- Example HTTP requests in `requests.http`

---

## 🛠 Tech Stack

- **Language:** Java 21  
- **Framework:** Spring Boot 4.0.0  
- **Web:** Spring Web MVC  
- **Persistence:** Spring Data JPA  
- **Database:** PostgreSQL (Docker container)  
- **Build Tool:** Maven (with Maven Wrapper)  

Main dependencies are configured in `pom.xml`:

- `spring-boot-starter-webmvc`
- `spring-boot-starter-data-jpa`
- `org.postgresql:postgresql` (runtime driver)

---

## 📁 Project Structure

```text
spring-boot/
├── pom.xml
├── docker-compose.yml
├── mvnw / mvnw.cmd
├── .gitignore
├── requests.http
├── src
│   ├── main
│   │   ├── java
│   │   │   └── com/amigoscode/springboot
│   │   │       ├── Application.java
│   │   │       ├── SoftwareEngineer.java
│   │   │       ├── SoftwareEngineerController.java
│   │   │       ├── SoftwareEngineerService.java
│   │   │       └── SoftwareEngineerRepository.java
│   │   └── resources
│   │       ├── application.properties
│   │       ├── static/
│   │       └── templates/
│   └── test
│       └── java/com/amigoscode/springboot/ApplicationTests.java
└── target/ (build output)
