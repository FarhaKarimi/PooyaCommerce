PooyaCommerce

PooyaCommerce is a scalable, multi-repo e-commerce microservices platform designed as a Minimum Viable Product (MVP) for B2B/B2C businesses. Built with Java 17 and Spring Boot, the platform follows a microservices architecture, enabling scalability, maintainability, and future extensibility.

Key Features (MVP)

Product & Catalog Management – CRUD operations, categories, and attributes.

User Management & Authentication – Registration, login, JWT-based authentication.

Shopping Cart & Order Processing – Add to cart, checkout, and order lifecycle management.

API Gateway – Centralized routing and authentication for all services.

Architecture Highlights

Multi-repo structure: Each service is independent (Auth, Product, Cart, Order, API Gateway).

Database: PostgreSQL for transactional storage.

Security: JWT authentication on protected endpoints.

Future-ready: Designed to integrate Redis, Kafka, Elasticsearch, Docker/Kubernetes.

Services Overview
Service	Purpose	Port
Auth Service	User management, JWT authentication	8080
Product Service	CRUD operations for products and categories	8081
Cart Service	Shopping cart management	8082
Order Service	Order processing and lifecycle	8083
API Gateway	Centralized routing and authentication	8084
Getting Started

Ensure Java 17 and Maven are installed.

Set up PostgreSQL databases for each service:

authdb, productdb, cartdb, orderdb

Update application.yml for each service with correct database credentials and port.

Build and run each service:

cd <service-folder>
mvn clean install
mvn spring-boot:run

Testing the APIs

Use Postman or curl to access endpoints, for example:

GET http://localhost:8081/api/products
POST http://localhost:8081/api/products


JWT authentication is required for protected endpoints:
Obtain token from Auth Service and include in header:

Authorization: Bearer <token>

Future Enhancements

Add Redis caching for performance.

Integrate Kafka for asynchronous event processing.

Add Elasticsearch for advanced search and filtering.

Containerize services with Docker and orchestrate with Kubernetes.

Implement a front-end store using React or Angular.
