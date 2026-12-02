🚀 CivicPulse – Spring Boot Civic Grievance Management System

📌 Project Overview

CivicPulse is a modern, enterprise-grade Civic Grievance Management System built using Java (JavaSE-25) and Spring Boot.

The application empowers citizens and municipal administrators to submit, categorize, track, update, and resolve public grievances efficiently through RESTful APIs.

The project demonstrates how to build a scalable backend application using:

Java (JavaSE-25)

Spring Boot

Spring Web (REST APIs)

Spring Data JPA / Hibernate

MySQL Database

Lombok (@Getter, @Setter)

Global Exception Handling (@RestControllerAdvice)

Layered N-Tier Architecture

Maven

The application follows a clean, decoupled architecture where GrievanceController handles incoming HTTP requests, GrievanceServiceImp1 executes business logic, GrievanceRepo communicates with the MySQL database via Spring Data JPA, and GlobalExceptionHandler ensures standardized JSON error responses.

🎯 Project Objective

The main objective of this project is to develop a robust Civic Grievance Management backend where users and administrators can:

Submit new civic grievances with citizen details, category, severity, location, and reported date

Persist grievance records securely in a MySQL database (grievance73 table)

Retrieve all registered grievances

Fetch specific grievance details by grievanceId

Filter and retrieve grievances by category

Update existing grievance records

Delete resolved or invalid grievances

Handle missing records gracefully with custom exceptions (GrievanceNotFoundException)

🏗️ Architecture

The project follows the Spring Boot Layered Architecture (Controller → Service → Repository → Database) with Centralized Exception Handling.

               CLIENT / FRONTEND
             (Postman / React / Web)
                        |
                        ↓
             ┌─────────────────────┐
             │     CONTROLLER      │
             │ GrievanceController │  ←── Intercepted by ──┐
             └─────────────────────┘                        │
                        |                        ┌──────────────────────┐
                        ↓                        │ GlobalExceptionHandler│
             ┌─────────────────────┐             │  (& ErrorResponse)   │
             │       SERVICE       │             └──────────────────────┘
             │  GrievanceService   │
             │ GrievanceServiceImp1│
             └─────────────────────┘
                        |
                        ↓
             ┌─────────────────────┐
             │     REPOSITORY      │
             │    GrievanceRepo    │
             │  (Spring Data JPA)  │
             └─────────────────────┘
                        |
                        ↓
             ┌─────────────────────┐
             │       MODEL         │
             │   Grievance.java    │
             │  (Table:grievance73)│
             └─────────────────────┘
                        |
                        ↓
             ┌─────────────────────┐
             │      DATABASE       │
             │        MySQL        │
             └─────────────────────┘


🛠️ Technologies Used

Technology

Purpose

Java (JavaSE-25)

Core programming language

Spring Boot

Application framework & auto-configuration

Spring Web

Building RESTful APIs (@RestController)

Spring Data JPA

ORM & custom query methods (findByCategory)

Hibernate

JPA provider for database persistence

MySQL

Relational database management

Lombok

Reducing boilerplate code (@Getter, @Setter)

Embedded Tomcat

Built-in application server (Port 7777)

Exception Handling

@RestControllerAdvice & custom ErrorResponse

Maven

Dependency management & build automation

📂 Project Structure

CivicPulse [repositoryCivicPulse]
│
├── src/main/java
│   └── com/vcube/CivicPulse
│       │
│       ├── CivicPulseApplication.java          # Main Spring Boot Entry Point
│       │
│       ├── controller
│       │   └── GrievanceController.java        # REST API Endpoints (/grievance)
│       │
│       ├── exception
│       │   ├── ErrorResponse.java              # Standardized JSON Error Payload
│       │   ├── GlobalExceptionHandler.java     # @RestControllerAdvice Handler
│       │   └── GrievanceNotFoundException.java # Custom RuntimeException
│       │
│       ├── model
│       │   └── Grievance.java                  # JPA Entity (@Table: grievance73)
│       │
│       ├── repository
│       │   └── GrievanceRepo.java              # JpaRepository + findByCategory()
│       │
│       └── service
│           ├── GrievanceService.java           # Service Interface
│           └── GrievanceServiceImp1.java       # Service Implementation
│
├── src/main/resources
│   ├── static/                                 # Static web assets
│   ├── templates/                              # Server-side templates
│   └── application.properties                  # Database & server configurations
│
├── src/test/java                               # Unit & Integration Tests
├── mvnw & mvnw.cmd                             # Maven Wrapper scripts
├── HELP.md                                     # Spring Boot reference guide
└── pom.xml                                     # Maven dependencies & plugins


🔄 Grievance Creation & Resolution Flow

The request processing lifecycle works as follows:

Citizen / Client
  ↓
POST http://localhost:7777/grievance/crGri (JSON Payload)
  ↓
GrievanceController.createGrievance()
  ↓
GrievanceServiceImp1.createGrievence()
  ↓
GrievanceRepo.save(grievance)
  ↓
MySQL Database (Table: grievance73)
  ↓
Saved Grievance Returned (HTTP 201 Created)
  ↓
(If ID not found on GET/PUT)
  ↓
Throws GrievanceNotFoundException
  ↓
Caught by GlobalExceptionHandler → Returns Formatted ErrorResponse JSON (HTTP 404)


🎮 Controller, Model & Exception Handling Layer

Grievance.java (Entity)

Maps directly to the grievance73 database table using Jakarta Persistence and Lombok:

@Entity
@Table(name="grievance73")
@Setter
@Getter
public class Grievance {

	@Id
	@GeneratedValue(strategy = GenerationType.IDENTITY)
	private Long grievanceId;
	private String citizenName;
	private String category;
	private String description;
	private String severity;
	private String location;
	private LocalDate reportedDate;
	
}


GrievanceController.java

Exposes REST endpoints under the base path /grievance:

@RestController
@RequestMapping("/grievance")
public class GrievanceController {
	
	@Autowired
	GrievanceService grievanceService;
	
	@GetMapping("/hello")
	String hello() {
		return "Civicpulse tracker created successfully";
	}
	
	@PostMapping("/crGri")
	ResponseEntity<Grievance> createGrievance(@RequestBody Grievance grievance) {
		return ResponseEntity.status(HttpStatus.CREATED)
			.body(grievanceService.createGrievence(grievance));
	}
	
	@GetMapping("/getGrievanceByCategory/{category}")
	List<Grievance> getGrievaceByCategory(@PathVariable String category){
		return grievanceService.getGrievaceByCategory(category);
	}
}


GlobalExceptionHandler.java

Centralized exception handler returning structured ErrorResponse details (timestamp, status, error, message, path):

@RestControllerAdvice
public class GlobalExceptionHandler {
	
	@ExceptionHandler(GrievanceNotFoundException.class)
	public ResponseEntity<ErrorResponse> handleGrievanceNotFound(
			GrievanceNotFoundException ge,
			WebRequest request) {				
		
		ErrorResponse error = new ErrorResponse(
			LocalDateTime.now(), 
			HttpStatus.NOT_FOUND.value(), 
			HttpStatus.NOT_FOUND.getReasonPhrase(), 
			ge.getMessage(), 
			request.getDescription(false).replace("uri=", "")
		);
		
		return new ResponseEntity<>(error, HttpStatus.NOT_FOUND);
	}
}


🗄️ MySQL Database Setup

Create a database in MySQL:

CREATE DATABASE sbdata;


Select the database:

USE sbdata;


Table schema (grievance73 – auto-generated by Hibernate when ddl-auto=update is enabled):

CREATE TABLE grievance73 (
    grievance_id BIGINT PRIMARY KEY AUTO_INCREMENT,
    citizen_name VARCHAR(150),
    category VARCHAR(100),
    description VARCHAR(500),
    severity VARCHAR(50),
    location VARCHAR(200),
    reported_date DATE
);


📊 Sample Grievance Data

INSERT INTO grievance73
(citizen_name, category, description, severity, location, reported_date)
VALUES
(
    'Rahul Sharma',
    'Electricity',
    'Street light near Main Park has not been working for 3 days',
    'High',
    'Sector 12, Main Road',
    '2026-12-02'
);


Another example:

INSERT INTO grievance73
(citizen_name, category, description, severity, location, reported_date)
VALUES
(
    'Priya Nair',
    'Water Supply',
    'Heavy water pipeline leakage causing road blockage near Metro Station',
    'Critical',
    'MG Road, Block B',
    '2026-12-02'
);


🔌 Application & Database Configuration

The application runs on port 7777 and uses Spring Data JPA configured via src/main/resources/application.properties:

# Server Configuration
server.port=7777

# MySQL Database Configuration
spring.datasource.url=jdbc:mysql://localhost:3306/sbdata
spring.datasource.username=root
spring.datasource.password=root
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver

# JPA / Hibernate Configuration
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQLDialect


🧩 Service & Repository Layer

GrievanceRepo.java

Extends JpaRepository<Grievance, Long> and includes a custom derived query method:

@Repository
public interface GrievanceRepo extends JpaRepository<Grievance, Long> {
	public abstract List<Grievance> findByCategory(String category);
}


GrievanceService.java & GrievanceServiceImp1.java

Encapsulates all business operations:

createGrievence(Grievance grievance)
getAllGrievances()
getAllGrievaceById(Long id)
updateGrivenceById(Grievance grievance, Long id)
deleteGrievanceById(Long id)
getGrievaceByCategory(String category)


📋 REST API Endpoints (CRUD Operations)

Base URL: http://localhost:7777/grievance

HTTP Method

Endpoint

Operation

Description

GET

/grievance/hello

Health Check

Verify API is running

POST

/grievance/crGri

Create

Register a new civic grievance (201 Created)

GET

/grievance/getGrievance

Read All

Fetch all registered grievances

GET

/grievance/getGrievanceById/{id}

Read by ID

Fetch a single grievance by grievanceId

GET

/grievance/getGrievanceByCategory/{category}

Filter

Fetch grievances matching a specific category

PUT

/grievance/updateGrivanceById/{id}

Update

Update existing grievance details by ID

DELETE

/grievance/deleteGrievanceById/{id}

Delete

Delete a grievance record by ID

POST (/crGri) ──→ GET (/getGrievance) ──→ PUT (/updateGrivanceById/{id}) ──→ DELETE (/deleteGrievanceById/{id})


🔄 Grievance Severity & Resolution Workflow

REPORTED BY CITIZEN
       ↓
CATEGORIZED (Roads / Water / Electricity / Sanitation)
       ↓
SEVERITY ASSESSED (Low → Medium → High → Critical)
       ↓
IN PROGRESS / UPDATED
       ↓
RESOLVED / CLOSED


📊 Civic Dashboard Metrics (Concept)

Total Grievances      Critical Severity       High Severity        Low/Medium
+--------------+      +---------------+      +--------------+      +--------------+
|     120      |      |      18       |      |      42      |      |      60      |
+--------------+      +---------------+      +--------------+      +--------------+


🚀 Future Enhancements

The following features can be added to scale CivicPulse into a full-stack smart-city platform:

🔐 Spring Security & JWT Authentication (Citizen, Municipal Officer, and Admin roles)

🌐 Frontend Integration using React / Angular or Thymeleaf templates

📌 Status Tracking Field (OPEN, IN_PROGRESS, RESOLVED) on the Grievance entity

📍 Geolocation & Google Maps Integration for pinpointing grievance coordinates

📸 Image/Evidence Upload using AWS S3 or Cloudinary

🔔 Automated Email & SMS Notifications on grievance updates

✅ Bean Validation (@Valid, @NotBlank) for request payload validation

▶️ How to Run the Project

Step 1 – Clone the Repository

git clone https://github.com/<your-username>/repositoryCivicPulse.git
cd CivicPulse


Step 2 – Create MySQL Database

CREATE DATABASE sbdata;


Step 3 – Configure Database & Port

Ensure src/main/resources/application.properties has server.port=7777 and your valid MySQL credentials.

Step 4 – Build & Run Using Maven Wrapper

# Linux / macOS
./mvnw spring-boot:run

# Windows
mvnw.cmd spring-boot:run


Step 5 – Verify Server Health

Open your browser or Postman and send a GET request to:

http://localhost:7777/grievance/hello


Expected output:

Civicpulse tracker created successfully


🧪 Example API Requests & Responses

1. Create Grievance (POST /grievance/crGri)

Request URL:

POST http://localhost:7777/grievance/crGri
Content-Type: application/json


Request Body:

{
  "citizenName": "Ananya Rao",
  "category": "Roads",
  "description": "Large pothole causing traffic congestion near toll plaza",
  "severity": "High",
  "location": "NH-44, Exit 5",
  "reportedDate": "2026-12-02"
}


Response (201 Created):

{
  "grievanceId": 1,
  "citizenName": "Ananya Rao",
  "category": "Roads",
  "description": "Large pothole causing traffic congestion near toll plaza",
  "severity": "High",
  "location": "NH-44, Exit 5",
  "reportedDate": "2026-12-02"
}


2. Get Grievances by Category (GET /grievance/getGrievanceByCategory/{category})

Request URL:

GET http://localhost:7777/grievance/getGrievanceByCategory/Roads


3. Error Response Example (404 Not Found)

When querying a non-existent ID (GET http://localhost:7777/grievance/getGrievanceById/99):

{
  "timestamp": "2026-12-02T20:10:15.123456",
  "status": 404,
  "error": "Not Found",
  "message": "Expense not found with ID: 99",
  "path": "/grievance/getGrievanceById/99"
}


💼 Resume Description

CivicPulse – Civic Grievance Management REST API

Developed a scalable Civic Grievance Management System using Java (JavaSE-25), Spring Boot, Spring Data JPA, Lombok, and MySQL following a clean N-Tier Layered Architecture. Implemented full CRUD RESTful endpoints, custom category-based JPA queries (findByCategory), and centralized exception handling (@RestControllerAdvice) with structured error payloads.

🎤 Interview Explanation

"I developed CivicPulse, a RESTful backend application for tracking civic grievances using Java and Spring Boot. I structured the application using a clean layered architecture separating Controller, Service, Repository, Model, and Exception packages. GrievanceController exposes REST endpoints under /grievance on port 7777, GrievanceServiceImp1 handles the business logic, and GrievanceRepo extends JpaRepository with custom finder methods like findByCategory mapped to the grievance73 MySQL table. Furthermore, I built a GlobalExceptionHandler using @RestControllerAdvice to catch GrievanceNotFoundException and return a standardized ErrorResponse JSON containing the timestamp, HTTP status, error reason, message, and request URI."

👨‍💻 Author

K.Ranga Shiva Raju

Java Full Stack Developer

Technologies:
Java | Spring Boot | Spring Data JPA | REST APIs | MySQL | Lombok | Microservices

⭐ Project Tagline

CivicPulse – Report. Track. Resolve. Empowering Smarter Communities.
