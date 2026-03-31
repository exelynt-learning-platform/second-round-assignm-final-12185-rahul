# 🛒 E-Commerce Backend

A production-ready e-commerce REST API built with Spring Boot 4.x.

## Tech Stack
- Java 17 + Spring Boot 4.x
- Spring Security + JWT Authentication
- Spring Data JPA + PostgreSQL
- PayPal Payment Integration
- Maven

## Features
- User Registration and Login with JWT
- Role-based access control (USER, ADMIN)
- Product CRUD (Admin only for write operations)
- Cart Management with stock validation
- Order Management with status tracking
- PayPal Payment Integration
- Global Exception Handling
- 16 Unit Tests passing

## API Endpoints

| Method | Endpoint | Access |
|--------|----------|--------|
| POST | /api/auth/register | Public |
| POST | /api/auth/login | Public |
| GET | /api/products | Public |
| POST | /api/products | ADMIN |
| PUT | /api/products/{id} | ADMIN |
| DELETE | /api/products/{id} | ADMIN |
| GET | /api/cart | USER |
| POST | /api/cart/items | USER |
| POST | /api/orders | USER |
| GET | /api/orders | USER |
| POST | /api/payments/create | USER |

## Setup Instructions

1. Clone the repository
   git clone https://github.com/your-username/ecommerce-backend.git

2. Create PostgreSQL database
   CREATE DATABASE ecommerce_db;

3. Copy application properties template
   cp src/main/resources/application.properties.example src/main/resources/application.properties

4. Fill in your credentials in application.properties

5. Run the application
   mvnw spring-boot:run

## Running Tests
mvnw test

## Database
PostgreSQL 16 running on port 5432