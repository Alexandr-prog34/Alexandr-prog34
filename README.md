<h1 align="center">Hi, I'm Alexandr</h1>

<h3 align="center">Java Backend Developer</h3>

<p align="center">
  I build backend systems with Java and Spring, focusing on clear service boundaries,
  reliable data flows, and maintainable code.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-21-ED8B00?logo=openjdk&logoColor=white" alt="Java 21">
  <img src="https://img.shields.io/badge/Spring-Boot-6DB33F?logo=springboot&logoColor=white" alt="Spring Boot">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/Apache%20Kafka-231F20?logo=apachekafka&logoColor=white" alt="Apache Kafka">
  <img src="https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white" alt="Redis">
  <img src="https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white" alt="Docker">
</p>

## About me

I am a backend developer focused on **Java and Spring**. I build service-oriented applications with relational databases, messaging, security, and containerized infrastructure.

I also have practical experience with **Go**, **C++**, and backend development with **C# and ASP.NET**.

## Core stack

| Area | Technologies |
|---|---|
| Backend | Java 21, Spring Boot, Spring Web, Spring Data JPA |
| Data | PostgreSQL, SQL, JPA, Hibernate, Liquibase |
| Security | Spring Security, OAuth 2.0, Keycloak, JWT, RBAC |
| Messaging and caching | Apache Kafka, Redis |
| Communication | REST API, gRPC, Protocol Buffers |
| Architecture and design | Microservices, DDD, SOLID, OOP, Layered Architecture, Hexagonal Architecture |
| Reliability patterns | Transactional Outbox, idempotent event processing |
| Testing | JUnit 5, Spring Boot Test, Testcontainers |
| Infrastructure | Docker, Docker Compose |
| Build and CI | Gradle, GitHub Actions | Cmake
| Additional experience | Go, C++, C#, ASP.NET |

## Featured projects

### [Car Dealership Platform](https://github.com/Alexandr-prog34/car-dealership-platform)

A Java 21 and Spring Boot microservice backend for a multi-brand car dealership.

- separate Order and Storage services with independent PostgreSQL databases;
- Hexagonal Architecture with explicit ports and adapters;
- asynchronous order approval through Kafka;
- Transactional Outbox Pattern and idempotent event processing;
- synchronous inventory queries through gRPC;
- authentication and RBAC authorization with Spring Security, OAuth 2.0, Keycloak, and JWT;
- persistence with Spring Data JPA and Hibernate;
- versioned PostgreSQL schemas with Liquibase;
- integration testing with PostgreSQL and Kafka Testcontainers;
- complete local environment with Docker Compose.

`Java 21` · `Spring Boot` · `Spring Security` · `PostgreSQL` · `Kafka` · `gRPC` · `Keycloak` · `Docker`

### [AI Music Generator](https://github.com/Alexandr-prog34/Ai-Music-App)

A full-stack application for asynchronous AI music generation. My main responsibility in the team was the **Go backend generation flow**:

- accepting generation requests and persisting jobs in PostgreSQL;
- publishing job identifiers to a Redis queue;
- implementing worker-side queue consumption and job processing;
- calling the external Suno-compatible generation API;
- handling completion callbacks and updating job and track state;
- delivering generation updates back to the client.

`Go` · `PostgreSQL` · `Redis` · `REST API` · `Worker` · `Docker`

## C++ projects

| Project | Description |
|---|---|
| [Interpreter](https://github.com/Alexandr-prog34/Interpreter) | Interpreter with a lexer, parser, AST, runtime values, functions, collections, and control flow |
| [TaskScheduler](https://github.com/Alexandr-prog34/TaskScheduler) | Lazy dependency-based computation graph with typed future results and memoized execution |
| [UnrolledLinkedList-STL](https://github.com/Alexandr-prog34/UnrolledLinkedList-STL) | STL-compatible unrolled linked list with iterators, allocators, and exception-safety tests |

## Engineering focus

- maintainable Spring applications with clear domain and service boundaries;
- layered and Hexagonal Architecture, DDD, SOLID, OOP, and design patterns;
- secure REST APIs and role-based access control;
- reliable database and event consistency through transactions, outbox, and idempotency;
- synchronous and asynchronous communication with REST, gRPC, Kafka, and Redis;
- integration testing against real infrastructure with Testcontainers.

## Contacts

<p align="center">
  <a href="mailto:slender.0034@gmail.com">
    <img src="https://img.shields.io/badge/Email-Contact%20me-EA4335?logo=gmail&logoColor=white" alt="Email">
  </a>
  <a href="https://t.me/Alexonshh">
    <img src="https://img.shields.io/badge/Telegram-Message%20me-26A5E4?logo=telegram&logoColor=white" alt="Telegram">
  </a>
</p>
