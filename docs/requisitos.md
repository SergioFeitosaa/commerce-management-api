# Requisitos — Commerce Management API

> Requisitos funcionais (RF) e não funcionais (RNF), numerados e rastreáveis.
> Status: ✅ Implementado · 🚧 Em andamento · ⏳ Planejado

---

## 1. Requisitos Funcionais (RF)

### 1.1 Módulo Customer

| ID | Descrição | Prioridade | Status |
|---|---|---|---|
| **RF01** | O sistema deve permitir cadastrar um cliente com nome, e-mail, CPF e telefone. | Alta | ✅ |
| **RF02** | O sistema deve listar os clientes com paginação e ordenação. | Alta | ✅ |
| **RF03** | O sistema deve buscar um cliente pelo seu ID. | Alta | ✅ |
| **RF04** | O sistema deve buscar um cliente pelo seu e-mail. | Média | ✅ |
| **RF05** | O sistema deve permitir atualizar os dados de um cliente. | Alta | ✅ |
| **RF06** | O sistema deve permitir excluir um cliente. | Média | ✅ |
| **RF07** | O sistema deve validar os dados do cliente (nome 3–100, e-mail válido, CPF com 11 dígitos, telefone 10–11 dígitos). | Alta | ✅ |

### 1.2 Módulo Product

| ID | Descrição | Prioridade | Status |
|---|---|---|---|
| **RF08** | O sistema deve permitir cadastrar um produto com nome, descrição e preço. | Alta | ✅ |
| **RF09** | O sistema deve listar os produtos com paginação e ordenação. | Alta | ✅ |
| **RF10** | O sistema deve buscar um produto pelo seu ID. | Alta | ✅ |
| **RF11** | O sistema deve permitir atualizar os dados de um produto. | Alta | ✅ |
| **RF12** | O sistema deve permitir ativar um produto. | Média | ✅ |
| **RF13** | O sistema deve permitir desativar um produto sem excluí-lo do banco. | Alta | ✅ |

### 1.3 Módulo Order

| ID | Descrição | Prioridade | Status |
|---|---|---|---|
| **RF14** | O sistema deve permitir criar um pedido para um cliente existente com um ou mais itens. | Alta | ✅ |
| **RF15** | O sistema deve listar os pedidos com paginação e ordenação. | Alta | ✅ |
| **RF16** | O sistema deve buscar um pedido pelo seu ID. | Alta | ✅ |
| **RF17** | O sistema deve permitir cancelar um pedido. | Alta | ✅ |
| **RF18** | O sistema deve preservar o preço do produto no momento da compra (`unitPrice`). | Alta | ✅ |
| **RF19** | O sistema deve calcular `subtotal` e `totalAmount` no backend. | Alta | ✅ |
| **RF20** | O sistema deve rejeitar produtos inativos em novos pedidos. | Alta | ✅ |
| **RF21** | O sistema deve rejeitar a criação de um pedido inválido de forma transacional (sem persistência parcial). | Alta | ✅ |

### 1.4 Módulo Payment

| ID | Descrição | Prioridade | Status |
|---|---|---|---|
| **RF22** | O sistema deve permitir criar uma tentativa de pagamento para um pedido existente. | Alta | ✅ |
| **RF23** | O sistema deve processar um pagamento pendente (aprovar ou rejeitar). | Alta | ✅ |
| **RF24** | O sistema deve impedir a criação de um segundo pagamento pendente para o mesmo pedido. | Alta | ✅ |
| **RF25** | O sistema deve impedir pagamento de pedido já pago (`APPROVED`). | Alta | ✅ |
| **RF26** | O sistema deve impedir o processamento de um pagamento que não está `PENDING`. | Alta | ✅ |

### 1.5 Autenticação & Infra

| ID | Descrição | Prioridade | Status |
|---|---|---|---|
| **RF27** | O sistema deve autenticar um usuário e emitir um token JWT. | Alta | ✅ |
| **RF28** | O sistema deve documentar a API com OpenAPI/Swagger. | Alta | ✅ |
| **RF29** | O sistema deve aplicar migrações de banco de dados com Flyway. | Alta | ✅ |
| **RF30** | O sistema deve tratar erros de forma centralizada e consistente. | Alta | ✅ |
| **RF31** | O sistema deve proteger os endpoints com autenticação JWT. | Alta | 🚧 |
| **RF32** | O sistema deve implementar controle de estoque (baixa/estorno). | Média | ⏳ |
| **RF33** | O sistema deve recomendar produtos em linguagem natural (RAG/IA). | Baixa | ⏳ |

---

## 2. Requisitos Não Funcionais (RNF)

| ID | Categoria | Descrição | Status |
|---|---|---|---|
| **RNF01** | Persistência | Usar PostgreSQL como fonte única de verdade, com integridade referencial. | ✅ |
| **RNF02** | Segurança | Senhas com BCrypt; JWT com segredo externo (variável de ambiente); nenhum segredo em texto puro no repositório. | 🚧 |
| **RNF03** | Desempenho | Endpoints de listagem paginados; consultas via Spring Data JPA; índices para chaves únicas. | ✅ |
| **RNF04** | Manutenibilidade | Arquitetura em camadas; separação DTO/Entity; exceções de domínio. | ✅ |
| **RNF05** | Testabilidade | Testes unitários e de integração automatizados. | 🚧 |
| **RNF06** | Portabilidade | Maven Wrapper; ambiente reproduzível com Docker/Compose. | ⏳ |
| **RNF07** | Usabilidade | Contratos de API claros, mensagens de erro consistentes e documentadas. | ✅ |
| **RNF08** | Observabilidade | Health check, logs estruturados e métricas. | ⏳ |
| **RNF09** | Documentação | OpenAPI + `docs/` sincronizados com o código. | ✅ |
| **RNF10** | Confiabilidade | Transações ACID para operações que alteram múltiplos registros. | ✅ |

---

## 3. Rastreabilidade

| Requisito | Código | Teste / Documentação |
|---|---|---|
| RF01–RF07 | `CustomerController`, `CustomerService`, `CustomerRequestDTO` | `CustomerServiceTest` |
| RF08–RF13 | `ProductController`, `ProductService` | Swagger |
| RF14–RF21 | `OrderController`, `OrderService`, `OrderItem` | Swagger |
| RF22–RF26 | `PaymentController`, `PaymentService`, `Payment` | Swagger |
| RF27 | `AuthenticationController`, `TokenService`, `SecurityConfiguration` | Swagger |
| RF28 | `OpenApiConfig` | `swagger-ui/index.html` |
| RF29 | `src/main/resources/db/migration/V1..V6` | — |
| RF30 | `GlobalExceptionHandler` | Swagger (erros) |
