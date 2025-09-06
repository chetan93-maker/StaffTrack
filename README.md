StaffTrack - Employee Management System
📌 Overview

StaffTrack is a Spring Boot–based Employee Management System designed to manage employee records efficiently.
It provides a set of REST APIs for HR/Admins to add, update, view, and delete employees, ensuring smooth integration with databases and easy scalability.

🚀 Features

Add new employees with details (Name, Department, Phone, Status, Country, etc.)

Update employee records (audit fields: created/updated timestamps, createdBy, updatedBy)

Fetch employees by ID or list all employees

Soft delete / deactivate employees

Foreign key relation with Country entity

Exception handling & transaction management via Spring Boot

API-first design for easy frontend (React/Angular) integration

🛠️ Tech Stack

Backend: Java, Spring Boot, Spring Data JPA

Database: MySQL

Build Tool: Maven

Server: Embedded Tomcat (default in Spring Boot)

API Testing: Postman / Swagger

📂 Project Structure
StaffTrack/
├── src/main/java/com/stafftrack/
│   ├── controller/        # REST controllers (EmployeeController, CountryController)
│   ├── service/           # Business logic
│   ├── repository/        # Spring Data JPA repositories
│   ├── entity/            # JPA entities (Employee, Country)
│   └── StaffTrackApp.java # Spring Boot main class
├── src/main/resources/
│   ├── application.properties # DB & server configuration
│   └── data.sql           # Initial data (optional)
├── pom.xml                # Maven dependencies

⚙️ Setup Instructions

Clone the repository

git clone https://github.com/username/StaffTrack.git
cd StaffTrack


Configure Database (MySQL)

CREATE DATABASE employeemanagement;


Update your src/main/resources/application.properties:

spring.datasource.url=jdbc:mysql://localhost:3306/employeemanagement
spring.datasource.username=root
spring.datasource.password=yourpassword
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.database-platform=org.hibernate.dialect.MySQL8Dialect


Build & Run

mvn clean install
mvn spring-boot:run


Access APIs

Base URL: http://localhost:8080/api

Example: http://localhost:8080/api/employees

📖 API Endpoints
Method	Endpoint	Description
POST	/api/employees	Add a new employee
GET	/api/employees	Get all employees
GET	/api/employees/{id}	Get employee by ID
PUT	/api/employees/{id}	Update employee by ID
DELETE	/api/employees/{id}	Delete employee by ID

⚡ This version is modern and ready for GitHub — anyone can clone, run mvn spring-boot:run, and test the REST APIs.
