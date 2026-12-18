# Casos de Uso — Commerce Management API

> Especificação dos atores e dos fluxos principais, alternativos e de exceção.

---

## 1. Atores

| Ator | Descrição |
|---|---|
| **Cliente** | Pessoa que compra; representado pelos dados de `Customer`. |
| **Administrador / Operador** | Usuário autenticado que gerencia produtos, pedidos e pagamentos. |
| **Sistema de Pagamento (simulado)** | Componente interno que registra o resultado do processamento do pagamento. |
| **Sistema** | A própria API executando regras de negócio e persistência. |

---

## 2. Diagrama de Casos de Uso

```mermaid
flowchart LR
    CLI[Cliente] --> UC1[UC01 Autenticar]
    ADM[Administrador] --> UC2[UC02 Gerenciar Clientes]
    ADM --> UC3[UC03 Gerenciar Produtos]
    ADM --> UC4[UC04 Criar Pedido]
    ADM --> UC5[UC05 Cancelar Pedido]
    ADM --> UC6[UC06 Criar Pagamento]
    ADM --> UC7[UC07 Processar Pagamento]
    SYS[Sistema de Pagamento] --> UC7
```

---

## 3. Especificações

### UC01 — Autenticar

**Ator:** Administrador

**Fluxo principal**
1. O usuário envia `email` e `password` para `POST /auth/login`.
2. O sistema consulta o usuário pelo e-mail.
3. O sistema valida a senha com BCrypt.
4. O sistema gera um token JWT.
5. O sistema retorna `200 OK` com o token.

**Fluxo alternativo**
- 3a. Usuário não encontrado → `401/403` de autenticação.

**Fluxo de exceção**
- E1. Senha incorreta → autenticação falha.
- E2. Dados inválidos → `400 Bad Request`.

---

### UC02 — Gerenciar Clientes

**Ator:** Administrador

**Fluxo principal**
1. Administrador envia os dados do cliente (`POST /customers`).
2. O sistema valida os campos (nome, e-mail, CPF, telefone).
3. O sistema persiste o cliente.
4. O sistema retorna `201 Created`.

**Fluxo alternativo**
- 1a. Consulta por ID, e-mail ou lista paginada (`GET`).
- 1b. Atualização (`PUT /customers/{id}`).
- 1c. Exclusão (`DELETE /customers/{id}`).

**Fluxo de exceção**
- E1. Dados inválidos → `400 Bad Request`.
- E2. Cliente não encontrado → `404 Not Found`.
- E3. E-mail/CPF duplicado → `409 Conflict` (violação de unicidade).

---

### UC03 — Gerenciar Produtos

**Ator:** Administrador

**Fluxo principal**
1. Administrador envia os dados do produto (`POST /products`).
2. O sistema valida e persiste com `active = true`.
3. O sistema retorna `201 Created`.

**Fluxo alternativo**
- 1a. Atualização (`PUT /products/{id}`).
- 1b. Ativação (`PATCH /products/{id}/activate`).
- 1c. Desativação (`PATCH /products/{id}/deactivate`).

**Fluxo de exceção**
- E1. Dados inválidos → `400 Bad Request`.
- E2. Produto não encontrado → `404 Not Found`.

---

### UC04 — Criar Pedido

**Ator:** Administrador

**Fluxo principal**
1. Administrador envia `customerId` e a lista de itens (`productId`, `quantity`).
2. O sistema valida a requisição.
3. O sistema verifica se o cliente existe.
4. O sistema cria o pedido com status `PENDING_PAYMENT`.
5. Para cada item, o sistema verifica o produto, rejeita inativos, copia o preço e calcula o subtotal.
6. O sistema calcula o total e persiste o agregado em uma única transação.
7. O sistema retorna `201 Created`.

**Fluxo alternativo**
- 5a. Itens repetidos são tratados conforme a entrada.

**Fluxo de exceção**
- E1. Cliente inexistente → `404`.
- E2. Produto inexistente → `404`.
- E3. Produto inativo → `400`.
- E4. Nenhum item → `400`.
- E5. Qualquer item inválido → transação revertida, nenhum dado persistido.

---

### UC05 — Cancelar Pedido

**Ator:** Administrador

**Fluxo principal**
1. Administrador solicita `PATCH /orders/{id}/cancel`.
2. O sistema verifica se o pedido existe.
3. O sistema alteria o status para `CANCELED`.
4. O sistema retorna `200 OK`.

**Fluxo de exceção**
- E1. Pedido não encontrado → `404`.
- E2. Pedido já cancelado → `409 Conflict`.

---

### UC06 — Criar Pagamento

**Ator:** Administrador

**Fluxo principal**
1. Administrador envia `orderId` (`POST /payments`).
2. O sistema verifica se o pedido existe.
3. O sistema verifica se já existe pagamento `APPROVED` ou `PENDING` para o pedido.
4. O sistema cria o pagamento com `amount = order.totalAmount`, `method = PIX`, `status = PENDING`.
5. O sistema retorna `201 Created`.

**Fluxo de exceção**
- E1. Pedido não encontrado → `404`.
- E2. Pagamento já aprovado → `409`.
- E3. Pagamento pendente já existe → `409`.

---

### UC07 — Processar Pagamento

**Ator:** Administrador / Sistema de Pagamento

**Fluxo principal**
1. É enviado `PATCH /payments/{id}/processPayment` com `result = APPROVED | REJECTED`.
2. O sistema verifica se o pagamento existe.
3. O sistema verifica se o status é `PENDING`.
4. O sistema aplica o resultado e registra `processedAt`.
5. O sistema retorna `200 OK`.

**Fluxo de exceção**
- E1. Pagamento não encontrado → `404`.
- E2. Pagamento já processado → `409 Conflict`.

---

## 4. Rastreabilidade

| Caso de Uso | Endpoints |
|---|---|
| UC01 | `POST /auth/login` |
| UC02 | `GET/POST/PUT/DELETE /customers...` |
| UC03 | `GET/POST/PUT/PATCH /products...` |
| UC04 | `POST /orders` |
| UC05 | `PATCH /orders/{id}/cancel` |
| UC06 | `POST /payments` |
| UC07 | `PATCH /payments/{id}/processPayment` |
