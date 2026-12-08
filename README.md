<h3 align="right">Александр Плотников</h3>

<h2 align="center">Backend Developer | C# / .NET | Java / Spring Boot</h2>

<p align="center">
  Разрабатываю backend-сервисы с акцентом на архитектуру, производительность, надёжность и целостность данных.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/C%23-512BD4?logo=dotnet&logoColor=white">
  <img src="https://img.shields.io/badge/.NET_10-512BD4?logo=dotnet&logoColor=white">
  <img src="https://img.shields.io/badge/ASP.NET_Core-512BD4?logo=dotnet&logoColor=white">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white">
  <img src="https://img.shields.io/badge/Kafka-231F20?logo=apachekafka&logoColor=white">
  <img src="https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white">
  <img src="https://img.shields.io/badge/gRPC-244C5A?logoColor=white">
  <img src="https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white">
  <img src="https://img.shields.io/badge/Java_21-ED8B00?logo=openjdk&logoColor=white">
  <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?logo=springboot&logoColor=white">
</p>

---

## Обо мне

Студент третьего курса **Университета ИТМО**, направление «Разработка программного обеспечения».

Основное направление развития — **backend-разработка на C# / .NET**. Также имею практический опыт разработки на Java / Spring Boot и командной разработки на Go.

Интересуюсь распределёнными системами, событийно-ориентированной архитектурой, асинхронным программированием, конкурентным доступом к данным и проектированием надёжных сервисов.

Особое внимание уделяю архитектуре приложений, транзакционности, идемпотентности, производительности и тестированию.

## Технологический стек

| Направление | Технологии |
|---|---|
| **Backend** | C#, .NET 10, ASP.NET Core, Java 21, Spring Boot, Go |
| **Data** | PostgreSQL, SQL, MySQL, Npgsql, Dapper, EF Core, Hibernate, Spring Data JPA |
| **Миграции** | FluentMigrator, Liquibase |
| **Интеграции** | REST API, Apache Kafka, gRPC, Protocol Buffers, Redis |
| **Security** | OAuth 2.0, OpenID Connect, Keycloak, JWT, RBAC |
| **Testing** | xUnit, NSubstitute, JUnit 5, Testcontainers |
| **DevOps** | Docker, Docker Compose, GitHub Actions |
| **Архитектура** | Clean / Hexagonal Architecture, Microservices, Event-Driven Architecture, SOLID, GRASP, DDD |
| **Инженерные подходы** | Transactional Outbox, Unit of Work, Idempotency, Batching, Cache-Aside, Pessimistic Locking |

## Проекты

### [ATM Backend](https://github.com/Alexandr-prog34/aspnet-atm-backend)

Backend банковских операций на **C# / ASP.NET Core** с акцентом на конкурентность и целостность финансовых данных.

- REST API для управления счетами, пополнений, снятий, переводов и истории операций.
- PostgreSQL, Npgsql, Dapper и миграции через FluentMigrator.
- Транзакции с уровнем изоляции Read Committed и пессимистические блокировки SELECT FOR UPDATE.
- Детерминированный порядок захвата блокировок для предотвращения deadlock при встречных переводах.
- Идемпотентность финансовых операций через Idempotency-Key и уникальные ограничения PostgreSQL.
- Управление транзакциями с элементами паттерна Unit of Work.
- Асинхронный доступ к PostgreSQL и пул соединений.
- Clean Architecture, Keycloak, JWT/RBAC, модульные и интеграционные тесты.

`C#` · `.NET 10` · `ASP.NET Core` · `PostgreSQL` · `Npgsql` · `Dapper` · `FluentMigrator` · `Keycloak` · `Docker`

---

### [SellerRevenueService](https://github.com/Alexandr-prog34/SellerRevenueService)

Событийно-ориентированный backend-сервис расчёта выручки продавцов маркетплейса на **C# / .NET 10**.

- Kafka Producer и Consumer для асинхронной обработки событий покупок и возвратов.
- Пакетная обработка событий и предварительная агрегация финансовых показателей в PostgreSQL.
- Идемпотентная обработка событий и транзакционное обновление данных.
- Подтверждение Kafka offsets после успешной записи в PostgreSQL.
- Redis Cache-Aside, TTL и инвалидация кеша при обновлении данных.
- REST и gRPC API с общей прикладной логикой.
- Clean Architecture, фоновые обработчики, модульные и интеграционные тесты.

`C#` · `.NET 10` · `ASP.NET Core` · `PostgreSQL` · `Kafka` · `Redis` · `gRPC` · `Testcontainers` · `Docker`

---

### [Car Dealership Platform](https://github.com/Alexandr-prog34/car-dealership-platform)

Микросервисный backend автосалона на **Java 21 / Spring Boot**.

- Сервисы Order и Storage с независимыми базами PostgreSQL.
- Kafka для асинхронного согласования заказов между сервисами.
- Transactional Outbox и идемпотентная обработка событий.
- gRPC для получения актуальной информации о наличии автомобилей на складе.
- Spring Data JPA, Hibernate и Liquibase.
- Keycloak, JWT/RBAC и интеграционные тесты.

`Java` · `Spring Boot` · `PostgreSQL` · `Kafka` · `gRPC` · `Hibernate` · `Liquibase` · `Docker`

---

### [AI Music Generator](https://github.com/Alexandr-prog34/Ai-Music-App)

Командный проект генерации музыки с использованием AI. Занимался разработкой **backend на Go**.

- Асинхронная обработка задач через Redis и фоновые workers.
- Интеграция с внешним API генерации музыки.
- Обработка callbacks, polling и результатов генерации.
- Хранение состояний задач в PostgreSQL.
- Redis Pub/Sub и WebSocket для обновления статусов на клиенте.

`Go` · `PostgreSQL` · `Redis` · `REST API` · `WebSocket` · `Docker`

## Учебные проекты на C#

[ITMO-OOP](https://github.com/Alexandr-prog34/ITMO-OOP) — учебные проекты по объектно-ориентированному программированию, SOLID, GRASP, паттернам проектирования и модульному тестированию.

## C++ проекты

| Проект | Описание |
|---|---|
| [Interpreter](https://github.com/Alexandr-prog34/Interpreter) | Интерпретатор с лексером, парсером, AST и runtime |
| [TaskScheduler](https://github.com/Alexandr-prog34/TaskScheduler) | Ленивое выполнение задач с графом зависимостей |
| [UnrolledLinkedList-STL](https://github.com/Alexandr-prog34/UnrolledLinkedList-STL) | STL-совместимый контейнер с итераторами и аллокаторами |

## Контакты

[![Telegram](https://img.shields.io/badge/Telegram-Contact-26A5E4?logo=telegram&logoColor=white)](https://t.me/Alexonshh)
[![Email](https://img.shields.io/badge/Email-Contact-EA4335?logo=gmail&logoColor=white)](mailto:slender.0034@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-Profile-181717?logo=github&logoColor=white)](https://github.com/Alexandr-prog34)
