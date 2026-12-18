<p align="center">
  <img src="https://img.shields.io/badge/Java-21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java 21" />
  <img src="https://img.shields.io/badge/Spring_Boot-3.5-6DB33F?style=for-the-badge&logo=springboot&logoColor=white" alt="Spring Boot 3.5" />
  <img src="https://img.shields.io/badge/PostgreSQL-16-316192?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white" alt="Maven" />
  <img src="https://img.shields.io/badge/Flyway-CC0200?style=for-the-badge&logo=flyway&logoColor=white" alt="Flyway" />
  <img src="https://img.shields.io/badge/OpenAPI-3.1-85EA2D?style=for-the-badge&logo=swagger&logoColor=black" alt="OpenAPI 3.1" />
  <img src="https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white" alt="JWT" />
  <img src="https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge" alt="License MIT" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Under_Development-yellow?style=for-the-badge" alt="Status" />
  <img src="https://img.shields.io/badge/Version-v0.1.0-blue?style=for-the-badge" alt="Version" />
  <img src="https://img.shields.io/badge/Architecture-Layered-blue?style=for-the-badge" alt="Architecture" />
  <img src="https://img.shields.io/badge/Pattern-REST_API-green?style=for-the-badge" alt="REST API" />
</p>

<p align="center">
  <strong>English</strong> · <a href="README.pt-BR.md">Português</a>
</p>

<h1 align="center">Commerce Management API</h1>

<p align="center">
  A production-minded backend for a commerce platform, built with <strong>Java 21</strong> and <strong>Spring Boot 3</strong>.
</p>

---

## About

Commerce Management API is a backend service for commerce operations, covering customers, products, orders and payments.

The system is designed around explicit business rules and transactional boundaries. Monetary values are calculated by the server, purchase prices are preserved at order creation time, and order and payment lifecycles are driven by state transitions instead of ad-hoc updates.

The codebase follows a layered architecture with a clear separation of concerns: controllers expose REST endpoints, services own business rules and transactions, and repositories handle persistence with Spring Data JPA on PostgreSQL. Database changes are versioned with Flyway, and the API is documented with OpenAPI / Swagger UI.

---

## High-Level Design

```mermaid
flowchart LR
    C[Customer] -->|places| O[Order]
    O -->|contains| I[OrderItem]
    I -->|references| P[Product]
    O -->|paid by| PG[Payment]
    P -.->|price frozen at purchase| I
    PG -->|APPROVED / REJECTED| O

    classDef core fill:#0f766e,color:#ffffff,stroke:#134e4a,stroke-width:2px;
    classDef money fill:#1e3a8a,color:#ffffff,stroke:#1e40af,stroke-width:2px;
    class C,O,I,P core;
    class PG money;
```

---

## Getting Started

### Prerequisites

- **Java 21+**
- **Maven 3.9+** (or use the bundled wrapper)
- **PostgreSQL 16** running locally

### 1. Clone

```bash
git clone https://github.com/SergioFeitosaa/commerce-management-api.git
cd commerce-management-api
```

### 2. Configure the database

The application expects a PostgreSQL instance. Edit `src/main/resources/application.yaml`:

```yaml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5433/customer_management_db
    username: your_user
    password: your_password

api:
  security:
    token:
      secret: ${JWT_SECRET}
      expiration: 7200
```

Never commit real credentials. Use environment variables or a local profile excluded from Git.

### 3. Run

```bash
./mvnw spring-boot:run
```

On Windows:

```bash
mvnw.cmd spring-boot:run
```

### 4. Explore the API

| Resource | URL |
|---|---|
| Swagger UI | `http://localhost:8080/swagger-ui/index.html` |
| OpenAPI JSON | `http://localhost:8080/v3/api-docs` |

Flyway applies all migrations (`V1` to `V6`) automatically on startup.

---

## Architecture

The API follows a **Layered Architecture** with a clear separation of responsibilities.

```mermaid
flowchart TD
    subgraph Client
        C[HTTP Client / Swagger]
    end

    subgraph API
        CTRL[Controller Layer<br/>HTTP mapping, status codes]
        SVC[Service Layer<br/>business rules, transactions]
        REPO[Repository Layer<br/>Spring Data JPA]
    end

    subgraph Database
        FLY[Flyway migrations]
        DB[(PostgreSQL)]
    end

    C -->|Request DTO| CTRL
    CTRL --> SVC
    SVC --> REPO
    REPO --> DB
    FLY --> DB
    SVC -->|Response DTO| CTRL
    CTRL -->|JSON| C

    classDef layer fill:#0f766e,color:#ffffff,stroke:#134e4a,stroke-width:2px;
    classDef store fill:#1e3a8a,color:#ffffff,stroke:#1e40af,stroke-width:2px;
    class CTRL,SVC,REPO layer;
    class DB,FLY store;
```

| Layer | Responsibility |
|---|---|
| **Controller** | Exposes REST endpoints, maps HTTP semantics, returns DTOs |
| **Service** | Holds business rules, validation orchestration and `@Transactional` boundaries |
| **Repository** | Data access via Spring Data JPA |
| **DTO** | Decouples the API contract from the persistence model |
| **Entity** | Represents the relational model |
| **Exception** | Domain exceptions plus `@RestControllerAdvice` for consistent errors |

The API never exposes JPA entities directly. This prevents leaking internal relationships and gives the service freedom to evolve the schema without breaking clients.

---

## Domain Model

```mermaid
erDiagram
    CUSTOMER ||--o{ ORDER : places
    CUSTOMER ||--o| USER : authenticates
    ORDER ||--|{ ORDER_ITEM : contains
    PRODUCT ||--o{ ORDER_ITEM : referenced_by
    ORDER ||--o| PAYMENT : has

    CUSTOMER {
        bigint id PK
        string name
        string email UK
        string cpf UK
        string phone_number
    }
    PRODUCT {
        bigint id PK
        string name
        string description
        decimal price
        boolean active
        timestamp created_at
        timestamp updated_at
    }
    ORDER {
        bigint id PK
        bigint customer_id FK
        decimal total_amount
        string status
        timestamp created_at
    }
    ORDER_ITEM {
        bigint id PK
        bigint order_id FK
        bigint product_id FK
        int quantity
        decimal unit_price
        decimal subtotal
    }
    PAYMENT {
        bigint id PK
        bigint order_id FK
        decimal amount
        string method
        string status
        timestamp created_at
        timestamp processed_at
    }
    USER {
        bigint id PK
        string email UK
        string password
        bigint customer_id FK
    }
```

**Key modeling decisions**

- `Order` is the **aggregate root**: `OrderItem` exists only inside an order (cascade and orphan removal).
- `OrderItem.unitPrice` **copies** the product price at purchase time, so historical orders never change.
- `Product` and `Customer` are **independent** aggregates, referenced without lifecycle coupling.

---

## Business Flows

### Order creation (transactional)

```mermaid
flowchart TD
    A[POST /orders] --> B{Bean Validation}
    B -->|invalid| C[400 Bad Request]
    B -->|valid| D{Customer exists?}
    D -->|no| E[404 Customer not found]
    D -->|yes| F[Create Order · PENDING_PAYMENT]
    F --> G[For each requested item]
    G --> H{Product exists?}
    H -->|no| I[404 Product not found]
    H -->|yes| J{Product active?}
    J -->|no| K[400 Product inactive]
    J -->|yes| L[Copy price into unitPrice]
    L --> M[subtotal = quantity x unitPrice]
    M --> N{More items?}
    N -->|yes| G
    N -->|no| O[totalAmount = sum of subtotals]
    O --> P[Save aggregate in one transaction]
    P --> Q[201 Created]
```

**Business rules enforced**

- An order belongs to exactly one customer.
- An order must contain at least one item.
- One invalid item rejects the **entire** order (no partial persistence).
- Inactive products cannot be purchased.
- The client never controls `unitPrice`, `subtotal` or `totalAmount`.

### Payment lifecycle

```mermaid
stateDiagram-v2
    [*] --> PENDING: POST /payments
    PENDING --> APPROVED: process · result=APPROVED
    PENDING --> REJECTED: process · result=REJECTED
    APPROVED --> [*]
    REJECTED --> [*]
```

- A payment is created only for an existing order.
- An order with an `APPROVED` payment cannot receive another payment.
- An order with a `PENDING` payment cannot create a duplicate pending payment.
- A payment can be processed **only while `PENDING`**.

---

## Tech Stack

| Concern | Technology |
|---|---|
| Language | Java 21 |
| Framework | Spring Boot 3.5 |
| Web | Spring Web (REST) |
| Persistence | Spring Data JPA / Hibernate |
| Database | PostgreSQL 16 |
| Migrations | Flyway |
| Validation | Jakarta Bean Validation |
| Security | Spring Security + JWT (Auth0 `java-jwt`) |
| Documentation | SpringDoc OpenAPI / Swagger UI |
| Build | Maven (wrapper included) |
| Boilerplate | Lombok |
| Testing | JUnit 5, Mockito, Spring Boot Test |

---

## Authentication

The project includes a JWT-based login flow (`POST /auth/login`) using Spring Security and BCrypt password encoding.

| Stage | Status |
|---|---|
| `User` entity + `UserDetails` | Done |
| Login endpoint + token generation | Done |
| BCrypt password encoder | Done |
| JWT validation filter wired into the security chain | In progress |
| Role-based authorization (`ROLE_USER` / `ROLE_ADMIN`) | Planned |

The authentication foundation is in place, but full endpoint protection is being consolidated. See the [roadmap](./docs/roadmap.md).

---

## API Reference

Base URL: `http://localhost:8080`

### Auth

| Method | Endpoint | Description |
|---|---|---|
| POST | `/auth/login` | Authenticate and return a JWT |

### Customers

| Method | Endpoint | Description |
|---|---|---|
| GET | `/customers` | Paginated list (page, size, sort, direction) |
| POST | `/customers` | Create a customer |
| GET | `/customers/{id}` | Find by ID |
| GET | `/customers/email/{email}` | Find by email |
| PUT | `/customers/{id}` | Update a customer |
| DELETE | `/customers/{id}` | Delete a customer |

### Products

| Method | Endpoint | Description |
|---|---|---|
| GET | `/products` | Paginated list |
| POST | `/products` | Create a product |
| GET | `/products/{id}` | Find by ID |
| PUT | `/products/{id}` | Update a product |
| PATCH | `/products/{id}/activate` | Activate a product |
| PATCH | `/products/{id}/deactivate` | Deactivate without deleting |

### Orders

| Method | Endpoint | Description |
|---|---|---|
| GET | `/orders` | Paginated list |
| POST | `/orders` | Create an order (transactional) |
| GET | `/orders/{id}` | Find by ID |
| PATCH | `/orders/{id}/cancel` | Cancel an order |

### Payments

| Method | Endpoint | Description |
|---|---|---|
| POST | `/payments` | Create a payment attempt for an order |
| PATCH | `/payments/{id}/processPayment` | Process a pending payment |

### Example: create an order

**Request**

```json
POST /orders
Content-Type: application/json

{
  "customerId": 1,
  "items": [
    { "productId": 1, "quantity": 2 },
    { "productId": 2, "quantity": 1 }
  ]
}
```

**Response `201 Created`**

```json
{
  "id": 1,
  "customerId": 1,
  "customerName": "João Silva",
  "totalAmount": 349.70,
  "status": "PENDING_PAYMENT",
  "createdAt": "2026-07-17T10:30:00",
  "items": [
    { "productId": 1, "productName": "Mouse Gamer", "quantity": 2, "unitPrice": 149.90, "subtotal": 299.80 },
    { "productId": 2, "productName": "Teclado", "quantity": 1, "unitPrice": 49.90, "subtotal": 49.90 }
  ]
}
```

### Error responses

```json
{
  "status": 404,
  "message": "Product not found with id: 1",
  "timestamp": "2026-07-17T10:00:00"
}
```

```json
{
  "status": 400,
  "message": "Validation failed",
  "errors": [
    "items: Order items are required",
    "quantity: Quantity must be greater than zero"
  ],
  "timestamp": "2026-07-17T10:00:00"
}
```

---

## Testing

| Type | Status |
|---|---|
| Unit tests (`CustomerService`) | Done &mdash; JUnit 5 + Mockito |
| Application context test | Done &mdash; `@SpringBootTest` |
| Order / Payment / Product unit tests | Planned |
| Integration tests with Testcontainers | Planned |
| Coverage report (JaCoCo) | Planned |

---

## Roadmap

| Phase | Theme | Status |
|---|---|---|
| 1 | Customer API foundation | Done |
| 2 | Product module | Done |
| 3 | Order module (aggregate, historical price) | Done |
| 4 | Payment module (lifecycle) | Done |
| 5 | Security hardening (JWT + method security) | In progress |
| 6 | Automated tests (Testcontainers, coverage) | Next |
| 7 | Infrastructure (Docker, CI/CD, Actuator) | Planned |
| 8 | Domain depth (stock, optimistic locking, multi-method payments) | Planned |
| 9 | AI / RAG (product recommendations with embeddings) | Planned |

Full breakdown in [`docs/roadmap.md`](./docs/roadmap.md).

---

## Links

- [Project Charter](./docs/project-charter.md)
- [Requirements (RF/RNF)](./docs/requisitos.md)
- [Use Cases](./docs/casos-de-uso.md)
- [User Stories](./docs/user-stories.md)
- [Architecture](./docs/arquitetura.md)
- [Roadmap](./docs/roadmap.md)
- [Changelog](./CHANGELOG.md) · [Contributing](./CONTRIBUTING.md) · [Security](./SECURITY.md)
- [License](./LICENSE)

---

## Author

**Sérgio Ricardo Feitosa**

Backend Java Developer | Spring Boot, System Design & Applied AI (LLM/RAG)

<p>
  <a href="https://www.linkedin.com/in/s%C3%A9rgiofeitosa/">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="https://github.com/SergioFeitosaa">
    <img src="https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
  </a>
</p>

---

<p align="center">
  <sub>Built incrementally, with real engineering decisions and honest documentation.</sub>
</p>
