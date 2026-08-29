# API Gateway

Single entry point for the Student Management microservices architecture, built using Spring Cloud Gateway (Servlet/WebMVC based).

## Purpose

Routes incoming requests to the appropriate downstream microservice, so clients only need to interact with one URL instead of tracking individual service ports.

## Routing

| Path | Routed To |
|------|-----------|
| `/students/**` | student-service (port 8081) |
| `/courses/**` | course-service (port 8082) |

## Tech Stack

- Spring Boot
- Spring Cloud Gateway (Server WebMVC)
- Spring Cloud Netflix Eureka Client

## Running

1. Ensure Eureka Server, student-service, and course-service are running
2. Run:
Runs on port `8080`. All requests should go through this port, e.g. `http://localhost:8080/students`.

## Related Repositories

- [eureka-server](https://github.com/anant122006/eureka-server)
- [student-service](https://github.com/anant122006/student-service)
- [course-service](https://github.com/anant122006/course-service)
