# Arquitetura — Commerce Management API

> Visão arquitetural, camadas, modelo de dados e diagramas de fluxo.

---

## 1. Visão Geral

O projeto usa **arquitetura em camadas** com **Spring Boot 3** e **Java 21**, persistindo em **PostgreSQL** com migrações **Flyway**. O design favorece:

- **Separação de responsabilidades** (Controller → Service → Repository).
- **Contratos via DTO** (a API nunca expõe entidades JPA).
- **Regras de negócio no domínio** (não no controller).
- **Transações explícitas** nos serviços.

---

## 2. Modelo C4 (simplificado)

### 2.1 Context (Nível 1)

```mermaid
flowchart LR
    U[Usuário / Cliente HTTP] -->|HTTPS JSON| API[Commerce Management API]
    API -->|JDBC| DB[(PostgreSQL)]
    API -->|SQL versionado| FLY[Flyway]
    DEV[Desenvolvedor] -->|git push| GH[GitHub]
    GH -->|CI| CI[GitHub Actions]
```

### 2.2 Container (Nível 2)

```mermaid
flowchart LR
    subgraph Frontend
      SW[Swagger UI]
    end
    subgraph Backend
      APP[Spring Boot App<br/>REST + JPA + Security]
    end
    subgraph Data
      DB[(PostgreSQL)]
    end
    SW -->|HTTP| APP
    APP -->|JDBC| DB
    APP -->|migrations| DB
```

### 2.3 Component (Nível 3)

```mermaid
flowchart TD
    subgraph Controllers
      A[AuthenticationController]
      C[CustomerController]
      P[ProductController]
      O[OrderController]
      PG[PaymentController]
    end
    subgraph Services
      AS[AuthenticationService]
      CS[CustomerService]
      PS[ProductService]
      OS[OrderService]
      PGS[PaymentService]
    end
    subgraph Repositories
      UR[UserRespository]
      CR[CustomerRepository]
      PR[ProductRepository]
      OR[OrderRepository]
      PGR[PaymentRepository]
    end
    A --> AS --> UR
    C --> CS --> CR
    P --> PS --> PR
    O --> OS --> OR
    O --> PR
    O --> CR
    PG --> PGS --> OR
```

---

## 3. Camadas

```mermaid
flowchart LR
    CLIENT[HTTP Client] -->|Request DTO| CTRL[Controller]
    CTRL --> SVC[Service]
    SVC --> REPO[Repository]
    REPO --> DB[(PostgreSQL)]
    SVC -->|Response DTO| CTRL
    CTRL -->|JSON| CLIENT
```

| Camada | Pacote | Responsabilidade |
|---|---|---|
| Controller | `controller` | Endpoints, status HTTP, documentação OpenAPI |
| Service | `service` | Regras de negócio, transações, orquestração |
| Repository | `database.repository` | Acesso a dados (Spring Data JPA) |
| Entity | `database.entity` | Modelo relacional |
| DTO | `dto` | Contratos de entrada/saída |
| Enum | `enums` | Status e tipos de negócio |
| Exception | `exception` | Exceções de domínio + handler global |
| Config | `config` | OpenAPI, Security, filtros |

---

## 4. Modelo Entidade-Relacionamento (DER)

```mermaid
erDiagram
    CUSTOMER ||--o{ ORDER : "places"
    CUSTOMER ||--o| USER : "authenticates"
    ORDER ||--|{ ORDER_ITEM : "contains"
    PRODUCT ||--o{ ORDER_ITEM : "referenced_by"
    ORDER ||--o| PAYMENT : "has"

    CUSTOMER {
        bigint id PK
        varchar name
        varchar email UK
        varchar cpf UK
        varchar phone_number
    }
    PRODUCT {
        bigint id PK
        varchar name
        varchar description
        numeric price
        boolean active
        timestamp created_at
        timestamp updated_at
    }
    ORDER {
        bigint id PK
        bigint customer_id FK
        numeric total_amount
        varchar status
        timestamp created_at
    }
    ORDER_ITEM {
        bigint id PK
        bigint order_id FK
        bigint product_id FK
        int quantity
        numeric unit_price
        numeric subtotal
    }
    PAYMENT {
        bigint id PK
        bigint order_id FK
        numeric amount
        varchar method
        varchar status
        timestamp created_at
        timestamp processed_at
    }
    USER {
        bigint id PK
        varchar email UK
        varchar password
        bigint customer_id FK
    }
```

### 4.1 Relacionamentos

| Relação | Cardinalidade | Observação |
|---|---|---|
| Customer → Order | 1:N | Um cliente tem vários pedidos |
| Order → OrderItem | 1:N | Agregado com cascade + orphan removal |
| Product → OrderItem | 1:N | Referência ao catálogo; preço copiado no item |
| Order → Payment | 1:N | Um pedido pode ter tentativas de pagamento |
| Customer → User | 1:1 | Usuário de autenticação |

### 4.2 Decisões de modelagem

- **`OrderItem.unitPrice`** copia o preço do produto no momento da compra → imutabilidade histórica.
- **`Order` como aggregate root** → itens só existem dentro do pedido.
- **`Product.active`** é soft-delete sem perder histórico.
- **`Payment.status`** é uma máquina de estados controlada.

---

## 5. Fluxos

### 5.1 Criação de pedido (transacional)

```mermaid
flowchart TD
    A[POST /orders] --> B{Validação}
    B -->|inválido| C[400]
    B -->|válido| D{Cliente existe?}
    D -->|não| E[404]
    D -->|sim| F[Cria Order PENDING_PAYMENT]
    F --> G[Para cada item]
    G --> H{Produto existe?}
    H -->|não| I[404]
    H -->|sim| J{Ativo?}
    J -->|não| K[400]
    J -->|sim| L[Copia unitPrice]
    L --> M[subtotal = qtd x unitPrice]
    M --> N{Mais itens?}
    N -->|sim| G
    N -->|não| O[totalAmount = soma]
    O --> P[(Save transacional)]
    P --> Q[201 Created]
```

### 5.2 Ciclo de vida do pagamento

```mermaid
stateDiagram-v2
    [*] --> PENDING: POST /payments
    PENDING --> APPROVED: result = APPROVED
    PENDING --> REJECTED: result = REJECTED
    APPROVED --> [*]
    REJECTED --> [*]
```

### 5.3 Ciclo de vida do pedido

```mermaid
stateDiagram-v2
    [*] --> PENDING_PAYMENT: POST /orders
    PENDING_PAYMENT --> CANCELED: PATCH /orders/{id}/cancel
    PENDING_PAYMENT --> [*]
    CANCELED --> [*]
```

---

## 6. Padrões & Práticas

| Prática | Aplicação |
|---|---|
| **DTO Pattern** | `dto/*RequestDTO`, `*ResponseDTO` |
| **Bean Validation** | Anotações `@NotBlank`, `@Email`, `@Positive`, `@Pattern` |
| **Exception Handler** | `@RestControllerAdvice` com respostas consistentes |
| **Paginação** | `Pageable` + `@PageableDefault` |
| **Migrações** | Flyway `V1..V6` |
| **Documentação** | SpringDoc OpenAPI + Swagger UI |
| **Segurança** | Spring Security + JWT (em consolidação) |

---

## 7. Diagramas auxiliares

Os diagramas em PNG versionados estão em [`docs/diagrams/`](../docs/diagrams) e as capturas do Swagger em [`docs/images/`](../docs/images).
