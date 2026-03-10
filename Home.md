# Banking Microservices Technical Test

This project implements a banking backend using a **microservices architecture** built with **Spring Boot**, **PostgreSQL**, **RabbitMQ**, and **Docker**.

The system is composed of two main services:

- **customer-service**
- **account-service**

These services communicate asynchronously using **RabbitMQ events**, allowing decoupled synchronization of client data between services.

Main features implemented:

- JWT authentication
- Client management (CRUD)
- Bank account management
- Movements (transactions)
- Account statement reports
- Event-driven synchronization between services
- Integration tests
- Dockerized deployment
- Swagger API documentation

---

## Deployment

The entire system can be deployed using **Docker Compose** without the need of an IDE.

For a **step-by-step deployment guide**, please visit the project Wiki:

➡ **Project Wiki:**  
`https://github.com/<your-user>/<your-repo>/wiki`

The Wiki contains instructions for:

- Environment setup
- Docker deployment
- RabbitMQ configuration
- API testing with Postman
- Swagger documentation access
