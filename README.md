# 🏨 Hotel Booking System – Microservices Architecture

A **Hotel Booking System** developed using Java and Spring Boot Microservices. The application is designed with independently deployable services for managing users, hotels, and ratings, with centralized service discovery, API Gateway, and configuration management.

## 🚀 Project Overview

This project demonstrates a microservices-based architecture in which different business functionalities are separated into independent services.

The system consists of three core business services:

- **User Service:** Manages user information and user-related operations.
- **Hotel Service:** Manages hotel information and hotel details.
- **Rating Service:** Manages user ratings and feedback for hotels.

Supporting services handle service discovery, API routing, and centralized configuration.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Java | Backend programming |
| Spring Boot | Microservices development |
| Spring Cloud | Microservices infrastructure |
| Spring Cloud Gateway | API routing |
| Netflix Eureka | Service discovery |
| Spring Cloud Config | Centralized configuration |
| Spring Data JPA | Database operations |
| Hibernate | ORM |
| REST APIs | Inter-service communication |
| Redis | Rate limiting (if enabled in your implementation) |
| Apache JMeter | API performance testing |

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[Client / Frontend] --> B[API Gateway]

    B --> C[User Service]
    B --> D[Hotel Service]
    B --> E[Rating Service]

    C --> F[(User Database)]
    D --> G[(Hotel Database)]
    E --> H[(Rating Database)]

    C --> I[Eureka Server]
    D --> I
    E --> I
    B --> I

    J[Config Server] --> C
    J --> D
    J --> E
    J --> B
```

## 📦 Microservices

### 1. User Service
Responsible for managing user information.

**Responsibilities:**
- Create and retrieve users.
- Manage user details.
- Integrate user information with hotel and rating services.

### 2. Hotel Service
Responsible for managing hotel information.

**Responsibilities:**
- Add hotel details.
- Retrieve hotel information.
- Provide hotel data to other services.

### 3. Rating Service
Responsible for managing hotel ratings.

**Responsibilities:**
- Submit ratings.
- Retrieve ratings.
- Associate ratings with users and hotels.
- Provide feedback information.

### 4. API Gateway
Acts as the single entry point for client requests.

**Responsibilities:**
- Route incoming requests.
- Forward requests to appropriate microservices.
- Centralize API access.

### 5. Service Registry (Eureka)
Provides service discovery.

**Responsibilities:**
- Register microservices.
- Maintain service instances.
- Enable service-to-service discovery.

### 6. Config Server
Provides centralized configuration management for microservices.

## 🗄️ Database Design

The application follows a database-per-service approach conceptually.

Core entities:

**User Service – User**
- userId (Primary Key)
- name
- email
- about

**Hotel Service – Hotel**
- hotelId (Primary Key)
- name
- location
- about

**Rating Service – Rating**
- ratingId (Primary Key)
- userId
- hotelId
- rating
- feedback

User IDs and hotel IDs in Rating Service represent references to entities managed by other services, rather than necessarily being cross-database foreign keys.

*Note: Confirm these fields and database technologies against the actual entity classes and configuration files.*

## 🔄 Inter-Service Communication

The microservices communicate through REST APIs.

The User Service can retrieve related hotel and rating information from the respective services.

Service discovery through Eureka helps services locate one another without hardcoding service instance addresses.

## ⚙️ Project Structure

```text
Microservices-Tutorial-Series/
│
├── ApiGateway/
│   └── ApiGateway/
│
├── ConfigServer/
│   └── ConfigServer/
│
├── HotelService/
│   └── HotelService/
│
├── RatingService/
│   └── RatingService/
│
├── ServiceRegistry/
│   └── ServiceRegistry/
│
└── UserService/
    └── UserService/
```

## ▶️ Running the Project

Start the services in the following order:

1. Config Server
2. Eureka Service Registry
3. Hotel Service
4. Rating Service
5. User Service
6. API Gateway

Ensure that database configurations and service ports are correctly configured in the application configuration files.

## 🧪 API Testing

Use Postman to test REST API endpoints.

Apache JMeter can be used for:
- Load testing.
- Concurrent request testing.
- API response-time analysis.
- Rate-limiting verification.

## 🎯 Key Concepts Demonstrated

- Microservices Architecture
- Service Discovery
- API Gateway Pattern
- Centralized Configuration
- RESTful Communication
- Database-per-Service Pattern
- Distributed System Design
- Inter-Service Communication

## 👨‍💻 Author

**Yuvraj Prabhakar Bulbule**

Computer Engineering Student | Java Backend Developer

GitHub: [Add your GitHub Profile]

LinkedIn: [Add your LinkedIn Profile]

---

⭐ If you find this project useful, consider giving the repository a star.
