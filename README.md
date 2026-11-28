# 🏨 Starlight Stays & Resorts
### Multi-Property Hospitality Reservation & Management System

Starlight Stays & Resorts is a microservices-based hotel reservation and management platform designed to simplify hotel discovery, room availability checking, reservations, payments, and property management.

The platform uses a distributed microservices architecture to provide modularity, scalability, service discovery, and secure communication between services.

## ✨ Key Features

- **User Authentication:** Secure registration and login using JWT authentication.
- **Role-Based Access Control:** Separate access permissions for customers and administrators.
- **Hotel Management:** Create, view, search, and manage hotel properties.
- **Room Management:** Manage room details, pricing, capacity, and availability.
- **Reservation Management:** Search room availability and create hotel bookings.
- **Double-Booking Prevention:** Validate reservation date ranges to prevent overlapping bookings.
- **Payment Management:** Simulated payment processing and refund functionality.
- **Booking Cancellation:** Allow customers to cancel eligible reservations.
- **Service Discovery:** Automatically register and discover microservices using Netflix Eureka.
- **API Gateway:** Centralized API routing through Spring Cloud Gateway.

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Backend | Java 17, Spring Boot |
| Microservices | Spring Cloud |
| Service Discovery | Netflix Eureka |
| API Gateway | Spring Cloud Gateway |
| Security | Spring Security, JWT |
| Database | MySQL |
| ORM | Spring Data JPA, Hibernate |
| Frontend | React, Vite, Tailwind CSS |
| API Testing | Postman |
| Build Tool | Maven |
| Version Control | Git, GitHub |

## 🏗️ System Architecture

The application follows a microservices architecture with independent services communicating through REST APIs.

```text
                    Client / React Frontend
                              |
                              v
                    API Gateway (:8080)
                              |
          +-------------------+-------------------+
          |                   |                   |
          v                   v                   v
     User Service        Hotel Service        Room Service
       (:8081)             (:8082)              (:8083)
          |                   |                   |
          v                   v                   v
      User DB              Hotel DB              Room DB

          +-------------------+-------------------+
                              |
                    +---------+---------+
                    |                   |
                    v                   v
              Booking Service      Payment Service
                 (:8084)              (:8085)
                    |                   |
                    v                   v
                Booking DB           Payment DB


                Netflix Eureka Server
                       (:8761)
```

### Microservices

| Service | Port | Responsibility |
|---|---:|---|
| Eureka Server | 8761 | Service registration and discovery |
| API Gateway | 8080 | Centralized routing and request handling |
| User Service | 8081 | User registration, login, and authentication |
| Hotel Service | 8082 | Hotel and property management |
| Room Service | 8083 | Room management and availability |
| Booking Service | 8084 | Reservations, cancellations, and booking validation |
| Payment Service | 8085 | Payment processing and refunds |

Each business microservice maintains its own MySQL database to support service-level data isolation.

## 🔐 Security

- JWT-based authentication for secure API access.
- Password encryption using BCrypt.
- Role-based authorization for customer and administrator operations.
- Protected endpoints for sensitive operations.
- Centralized API access through the API Gateway.

## 📅 Double-Booking Prevention

The Booking Service validates room availability before confirming a reservation.

- Checks the requested check-in and check-out dates.
- Detects overlapping reservations for the same room.
- Prevents conflicting bookings.
- Updates reservation status based on the payment result.

This helps ensure that the same room cannot be reserved by multiple customers for overlapping dates.

## 🚀 Getting Started

### Prerequisites

Install the following before running the project:

- Java 17 or later
- Maven
- MySQL Server
- Node.js and npm
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/starlight-stays-microservices.git
cd starlight-stays-microservices
```

### 2. Configure MySQL

Create the following
