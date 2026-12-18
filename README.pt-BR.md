<p align="center">
  <img src="https://img.shields.io/badge/Java-21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java 21" />
  <img src="https://img.shields.io/badge/Spring_Boot-3.5-6DB33F?style=for-the-badge&logo=springboot&logoColor=white" alt="Spring Boot 3.5" />
  <img src="https://img.shields.io/badge/PostgreSQL-16-316192?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white" alt="Maven" />
  <img src="https://img.shields.io/badge/Flyway-CC0200?style=for-the-badge&logo=flyway&logoColor=white" alt="Flyway" />
  <img src="https://img.shields.io/badge/OpenAPI-3.1-85EA2D?style=for-the-badge&logo=swagger&logoColor=black" alt="OpenAPI 3.1" />
  <img src="https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white" alt="JWT" />
  <img src="https://img.shields.io/badge/Licen%C3%A7a-MIT-yellow?style=for-the-badge" alt="Licença MIT" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Em_Desenvolvimento-yellow?style=for-the-badge" alt="Status" />
  <img src="https://img.shields.io/badge/Vers%C3%A3o-v0.1.0-blue?style=for-the-badge" alt="Versão" />
  <img src="https://img.shields.io/badge/Arquitetura-Em_Camadas-blue?style=for-the-badge" alt="Arquitetura" />
  <img src="https://img.shields.io/badge/Padr%C3%A3o-REST_API-green?style=for-the-badge" alt="REST API" />
</p>

<p align="center">
  <a href="README.md">🇺🇸 English</a> · <strong>🇧🇷 Português</strong>
</p>

<h1 align="center">Commerce Management API</h1>

<p align="center">
  Um <strong>backend de plataforma de commerce</strong> com cara de produção, construído com <strong>Java 21</strong> e <strong>Spring Boot 3</strong>.<br/>
  Modela clientes, produtos, pedidos e pagamentos com regras de negócio reais &mdash; não é só CRUD.
</p>

---

## 🧭 Commerce em Poucos Segundos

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

> O cliente envia **intenções** (cliente, produto, quantidade). O servidor é dono do **dinheiro**, do **histórico** e das **transições de estado**.

---

## 📌 Sobre o Projeto

A **Commerce Management API** é um serviço de backend que simula o núcleo de uma operação real de e-commerce. Em vez de expor uma camada ingênua de banco de dados, ela aplica regras de negócio dentro do domínio: preservação de preço histórico, totais calculados no backend, limites de agregado e um ciclo de vida controlado de pagamento.

Construído incrementalmente como **peça de portfólio** para demonstrar maturidade em engenharia backend: arquitetura em camadas, contratos via DTO, validação, tratamento centralizado de exceções, migrações Flyway e agregados transacionais.

### 💡 Por que este projeto não é "só CRUD"

Um backend de commerce precisa responder:

- O que acontece com o total de um pedido quando o preço do produto muda amanhã?
- O cliente pode enviar um preço ou total falso?
- Um produto inativo pode ser comprado?
- Um pagamento pode ser processado duas vezes?
- Um pedido cancelado pode ser cobrado?

Este projeto responde a todas essas perguntas com regras de negócio explícitas e testáveis.

---

## 📑 Sumário

- [✨ Funcionalidades](#-funcionalidades)
- [🏗️ Arquitetura](#️-arquitetura)
- [🗺️ Modelo de Domínio](#️-modelo-de-domínio)
- [🔄 Fluxos de Negócio](#-fluxos-de-negócio)
- [🧰 Tecnologias](#-tecnologias)
- [🚀 Como Executar](#-como-executar)
- [🔐 Autenticação](#-autenticação)
- [📡 Referência da API](#-referência-da-api)
- [🧪 Testes](#-testes)
- [📚 Documentação](#-documentação)
- [🌿 Estratégia de Branches](#-estratégia-de-branches--workflow)
- [🗺️ Roadmap](#️-roadmap)
- [📄 Licença](#-licença)
- [👤 Autor](#-autor)

---

## ✨ Funcionalidades

### ✅ Implementadas

| Módulo | Capacidades |
|---|---|
| **Customer** | Criar, listar com paginação, buscar por ID, buscar por e-mail, atualizar, excluir |
| **Product** | Criar, listar com paginação, buscar por ID, atualizar, ativar/desativar |
| **Order** | Criar (transacional), listar com paginação, buscar por ID, cancelar |
| **Payment** | Criar tentativa para um pedido, processar (aprovar/rejeitar) |
| **Domínio** | Preço histórico por item, totais no backend, agregado `Order`→`OrderItem`, ciclos de status |
| **API** | Padrão DTO, Bean Validation, tratamento centralizado de exceções, paginação e ordenação |
| **Infra** | PostgreSQL, migrações Flyway, OpenAPI / Swagger UI |

### 🚧 Em Andamento

| Capacidade | Status |
|---|---|
| **Autenticação JWT** | Endpoint de login implementado; proteção de endpoints em consolidação |
| **Suíte de testes** | Testes unitários iniciados (`CustomerService`); testes de integração planejados |

### ⏳ Planejadas

| Capacidade | Descrição |
|---|---|
| **Testcontainers** | Testes de integração com PostgreSQL real |
| **Docker + Compose** | Ambiente local com um comando |
| **CI/CD** | Pipeline de build + testes no GitHub Actions |
| **Controle de estoque** | Baixa no pedido, estorno no cancelamento |
| **Optimistic locking** | `@Version` para evitar sobrescrita concorrente |
| **IA / RAG** | Recomendação de produtos por linguagem natural com embeddings (pgvector) |

---

## 🏗️ Arquitetura

A API segue uma **Arquitetura em Camadas** com separação clara de responsabilidades.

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

| Camada | Responsabilidade |
|---|---|
| **Controller** | Expõe endpoints REST, mapeia semântica HTTP, retorna DTOs |
| **Service** | Regras de negócio, orquestração de validações e limites `@Transactional` |
| **Repository** | Acesso a dados via Spring Data JPA |
| **DTO** | Desacopla o contrato da API do modelo de persistência |
| **Entity** | Representa o modelo relacional |
| **Exception** | Exceções de domínio + `@RestControllerAdvice` para erros consistentes |

> **Por que importa:** a API nunca expõe entidades JPA diretamente. Isso evita vazar relacionamentos internos e dá liberdade para evoluir o schema sem quebrar clientes.

---

## 🗺️ Modelo de Domínio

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

**Principais decisões de modelagem**

- `Order` é o **aggregate root**: `OrderItem` só existe dentro de um pedido (cascade + orphan removal).
- `OrderItem.unitPrice` **copia** o preço do produto no momento da compra &rarr; pedidos históricos nunca mudam.
- `Product` e `Customer` são agregados **independentes**, referenciados sem acoplamento de ciclo de vida.

---

## 🔄 Fluxos de Negócio

### Criação de pedido (transacional)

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

**Regras de negócio aplicadas**

- Um pedido pertence a exatamente um cliente.
- Um pedido deve conter pelo menos um item.
- Um item inválido rejeita o pedido **inteiro** (sem persistência parcial).
- Produtos inativos não podem ser comprados.
- O cliente nunca controla `unitPrice`, `subtotal` ou `totalAmount`.

### Ciclo de vida do pagamento

```mermaid
stateDiagram-v2
    [*] --> PENDING: POST /payments
    PENDING --> APPROVED: process · result=APPROVED
    PENDING --> REJECTED: process · result=REJECTED
    APPROVED --> [*]
    REJECTED --> [*]
```

- Um pagamento só é criado para um pedido existente.
- Um pedido com pagamento `APPROVED` não pode receber outro pagamento.
- Um pedido com pagamento `PENDING` não pode criar um segundo pagamento pendente.
- Um pagamento só pode ser processado **enquanto estiver `PENDING`**.

---

## 🧰 Tecnologias

| Camada / Propósito | Tecnologia |
|---|---|
| Linguagem | Java 21 |
| Framework | Spring Boot 3.5 |
| Web | Spring Web (REST) |
| Persistência | Spring Data JPA / Hibernate |
| Banco de dados | PostgreSQL 16 |
| Migrações | Flyway |
| Validação | Jakarta Bean Validation |
| Segurança | Spring Security + JWT (Auth0 `java-jwt`) |
| Documentação | SpringDoc OpenAPI / Swagger UI |
| Build | Maven (wrapper incluído) |
| Boilerplate | Lombok |
| Testes | JUnit 5, Mockito, Spring Boot Test |

---

## 🚀 Como Executar

### Pré-requisitos

- **Java 21+**
- **Maven 3.9+** (ou use o wrapper incluído)
- **PostgreSQL 16** rodando localmente

### 1. Clonar

```bash
git clone https://github.com/SergioFeitosaa/commerce-management-api.git
cd commerce-management-api
```

### 2. Configurar o banco

A aplicação espera uma instância PostgreSQL. Edite `src/main/resources/application.yaml`:

```yaml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5433/customer_management_db
    username: your_user
    password: your_password

api:
  security:
    token:
      secret: ${JWT_SECRET}      # use um segredo forte via variável de ambiente
      expiration: 7200
```

> ⚠️ **Nunca commit credenciais reais.** Use variáveis de ambiente ou um profile local fora do Git.

### 3. Executar

```bash
./mvnw spring-boot:run
```

No Windows:

```bash
mvnw.cmd spring-boot:run
```

### 4. Explorar a API

| Recurso | URL |
|---|---|
| Swagger UI | `http://localhost:8080/swagger-ui/index.html` |
| OpenAPI JSON | `http://localhost:8080/v3/api-docs` |

O Flyway aplica todas as migrações (`V1` → `V6`) automaticamente na inicialização.

---

## 🔐 Autenticação

O projeto inclui um fluxo de login com JWT (`POST /auth/login`) usando Spring Security e codificação de senha BCrypt.

| Etapa | Status |
|---|---|
| Entidade `User` + `UserDetails` | ✅ |
| Endpoint de login + geração de token | ✅ |
| Codificador de senha BCrypt | ✅ |
| Filtro JWT integrado à cadeia de segurança | 🚧 Em andamento |
| Autorização por papel (`ROLE_USER` / `ROLE_ADMIN`) | ⏳ Planejado |

> **Nota honesta:** a base de autenticação está pronta, mas a proteção completa dos endpoints está em consolidação. Veja o [roadmap](./docs/roadmap.md).

---

## 📡 Referência da API

Base URL: `http://localhost:8080`

### Auth

| Método | Endpoint | Descrição |
|---|---|---|
| POST | `/auth/login` | Autentica e retorna um JWT |

### Customers

| Método | Endpoint | Descrição |
|---|---|---|
| GET | `/customers` | Lista paginada (page, size, sort, direction) |
| POST | `/customers` | Cria um cliente |
| GET | `/customers/{id}` | Busca por ID |
| GET | `/customers/email/{email}` | Busca por e-mail |
| PUT | `/customers/{id}` | Atualiza um cliente |
| DELETE | `/customers/{id}` | Exclui um cliente |

### Products

| Método | Endpoint | Descrição |
|---|---|---|
| GET | `/products` | Lista paginada |
| POST | `/products` | Cria um produto |
| GET | `/products/{id}` | Busca por ID |
| PUT | `/products/{id}` | Atualiza um produto |
| PATCH | `/products/{id}/activate` | Ativa um produto |
| PATCH | `/products/{id}/deactivate` | Desativa sem excluir |

### Orders

| Método | Endpoint | Descrição |
|---|---|---|
| GET | `/orders` | Lista paginada |
| POST | `/orders` | Cria um pedido (transacional) |
| GET | `/orders/{id}` | Busca por ID |
| PATCH | `/orders/{id}/cancel` | Cancela um pedido |

### Payments

| Método | Endpoint | Descrição |
|---|---|---|
| POST | `/payments` | Cria uma tentativa de pagamento para um pedido |
| PATCH | `/payments/{id}/processPayment` | Processa um pagamento pendente |

### Exemplo: criar um pedido

**Requisição**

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

**Resposta `201 Created`**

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

### Respostas de erro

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

## 🧪 Testes

| Tipo | Status |
|---|---|
| Testes unitários (`CustomerService`) | ✅ JUnit 5 + Mockito |
| Teste de contexto da aplicação | ✅ `@SpringBootTest` |
| Testes unitários de Order / Payment / Product | ⏳ Planejado |
| Testes de integração com Testcontainers | ⏳ Planejado |
| Relatório de cobertura (JaCoCo) | ⏳ Planejado |

---

## 📚 Documentação

A documentação completa de engenharia está em [`docs/`](./docs/).

| Documento | Propósito |
|---|---|
| [Project Charter](./docs/project-charter.md) | Visão, objetivos SMART, escopo, stakeholders |
| [Requisitos](./docs/requisitos.md) | Requisitos funcionais (RF) e não funcionais (RNF) rastreáveis |
| [Casos de Uso](./docs/casos-de-uso.md) | Atores e fluxos principal/alternativo/exceção |
| [User Stories](./docs/user-stories.md) | Histórias canônicas com critérios de aceite BDD |
| [Arquitetura](./docs/arquitetura.md) | Arquitetura em camadas, visão C4 e modelo ER |
| [Roadmap](./docs/roadmap.md) | Fases, marcos e status de entrega |

---

## 🌿 Estratégia de Branches & Workflow

Este projeto segue um **GitHub Flow pragmático** (recomendado para um projeto solo de portfólio).

```mermaid
gitGraph
    commit id: "ab77950 feat(task-052): JWT filter"
    branch feature/customer-crud
    commit id: "feat: customer endpoints"
    commit id: "test: customer service"
    checkout main
    merge feature/customer-crud id: "Merge PR #1"
    branch feature/product-module
    commit id: "feat: product endpoints"
    checkout main
    merge feature/product-module id: "Merge PR #2"
```

| Regra | Convenção |
|---|---|
| Branch principal | `main` &mdash; sempre estável; **nunca commit direto** |
| Branches de feature | `feature/<issue>-<nome>`, criadas a partir da `main` |
| Hotfixes | `hotfix/<nome>` |
| Integração | Pull Request &rarr; revisão &rarr; merge |
| Formato de commit | **Conventional Commits**: `feat:`, `fix:`, `docs:`, `test:`, `refactor:`, `chore:`, `ci:`, `perf:` |
| Versionamento | **SemVer**: `vMAJOR.MINOR.PATCH` (primeiro marco estável: `v0.1.0`) |
| Rastreabilidade | PR referencia a issue (`Closes #5`) |

```bash
# Fluxo típico de feature
git checkout -b feature/issue-07-order-cancel main
# ... commits atômicos ...
git push origin feature/issue-07-order-cancel
gh pr create --base main --title "feat(orders): add cancellation flow"
```

> **Nota:** este repositório é desenvolvido em um workspace sandbox. O nome da branch usado em sessões automatizadas é gerenciado pela plataforma; o workflow documentado acima é o processo canônico do projeto.

---

## 🗺️ Roadmap

| Fase | Tema | Status |
|---|---|---|
| 1 | Customer API foundation | ✅ Concluída |
| 2 | Product module | ✅ Concluída |
| 3 | Order module (agregado, preço histórico) | ✅ Concluída |
| 4 | Payment module (ciclo de vida) | ✅ Concluída |
| 5 | Security hardening (JWT + method security) | 🚧 Em andamento |
| 6 | Testes automatizados (Testcontainers, cobertura) | ⏳ Próxima |
| 7 | Infraestrutura (Docker, CI/CD, Actuator) | ⏳ Planejada |
| 8 | Profundidade de domínio (estoque, locking, múltiplos pagamentos) | ⏳ Planejada |
| 9 | **IA / RAG** (recomendação por embeddings) | ⏳ Planejada |

Veja o detalhamento completo em [`docs/roadmap.md`](./docs/roadmap.md).

---

## 📄 Licença

Distribuído sob a **Licença MIT**. Veja [LICENSE](./LICENSE) para detalhes.

---

## 👤 Autor

**Sérgio Ricardo Feitosa**

Desenvolvedor Backend Java em formação, em transição de carreira do Direito para engenharia de software. Foco em Java, Spring Boot, arquitetura limpa, design de sistemas backend e IA aplicada.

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
  <sub>Construído incrementalmente, com decisões de engenharia reais e documentação honesta.</sub>
</p>
