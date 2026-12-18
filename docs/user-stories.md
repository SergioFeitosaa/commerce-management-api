# User Stories — Commerce Management API

> Padrão canônico: **Como** [ator], **quero** [ação] **para que** [valor de negócio].
> Critérios de aceite em **BDD/Gherkin**: Dado / Quando / Então.

---

## Épico: Autenticação

### US01 — Login com JWT

**Como** administrador, **quero** autenticar com e-mail e senha **para que** eu receba um token JWT e possa acessar os endpoints protegidos.

**Critérios de aceite**

```gherkin
Funcionalidade: Autenticação de usuário
  Cenário: Login bem-sucedido
    Dado que existe um usuário com e-mail "sergio@email.com" e senha hashed
    Quando eu envio um POST /auth/login com as credenciais válidas
    Então a API responde 200 OK
    E o corpo contém um token JWT válido

  Cenário: Senha inválida
    Dado que existe um usuário com e-mail "sergio@email.com"
    Quando eu envio um POST /auth/login com senha incorreta
    Então a API responde erro de autenticação

  Cenário: Dados ausentes
    Quando eu envio um POST /auth/login sem e-mail ou senha
    Então a API responde 400 Bad Request
```

---

## Épico: Clientes

### US02 — Cadastrar cliente

**Como** administrador, **quero** cadastrar um cliente **para que** ele possa realizar pedidos.

```gherkin
Funcionalidade: Cadastro de cliente
  Cenário: Cliente válido
    Dado um payload com nome, e-mail, CPF e telefone válidos
    Quando eu envio POST /customers
    Então a API responde 201 Created com o id gerado

  Cenário: CPF com formato inválido
    Dado um payload com CPF "123"
    Quando eu envio POST /customers
    Então a API responde 400 Bad Request
    E a mensagem indica que o CPF deve conter 11 dígitos
```

### US03 — Listar clientes paginados

**Como** administrador, **quero** listar clientes com paginação **para que** eu possa navegar por grandes volumes.

```gherkin
Cenário: Paginação padrão
  Quando eu envio GET /customers
  Então a API responde 200 OK
  E o conteúdo tem no máximo 10 clientes
  E a ordenação padrão é por id crescente
```

### US04 — Buscar, atualizar e excluir cliente

**Como** administrador, **quero** consultar, atualizar e excluir clientes **para que** eu mantenha o cadastro correto.

```gherkin
Cenário: Busca por ID inexistente
  Quando eu envio GET /customers/999
  Então a API responde 404 Not Found

Cenário: Atualização bem-sucedida
  Dado um cliente com id 1
  Quando eu envio PUT /customers/1 com dados válidos
  Então a API responde 200 OK com os dados atualizados
```

---

## Épico: Produtos

### US05 — Cadastrar produto

**Como** administrador, **quero** cadastrar produtos **para que** eles possam ser vendidos.

```gherkin
Cenário: Produto válido
  Dado um payload com nome e preço positivos
  Quando eu envio POST /products
  Então a API responde 201 Created
  E o produto nasce com active = true
```

### US06 — Ativar e desativar produto

**Como** administrador, **quero** ativar/desativar produtos **para que** eu controle a disponibilidade sem perder o histórico.

```gherkin
Cenário: Desativar produto
  Dado um produto ativo com id 1
  Quando eu envio PATCH /products/1/deactivate
  Então a API responde 200 OK com active = false
  E o produto continua existindo no banco

Cenário: Produto inativo não pode ser vendido
  Dado um produto inativo com id 1
  Quando eu tento criar um pedido com esse produto
  Então a API responde 400 Bad Request
```

---

## Épico: Pedidos

### US07 — Criar pedido com cálculo no backend

**Como** cliente, **quero** criar um pedido informando produtos e quantidades **para que** o sistema calcule o total corretamente.

```gherkin
Funcionalidade: Criação de pedido
  Cenário: Pedido válido
    Dado um cliente ativo com id 1
    E um produto ativo com id 1 e preço 149.90
    Quando eu envio POST /orders com 2 unidades do produto 1
    Então a API responde 201 Created
    E o status é PENDING_PAYMENT
    E o unitPrice é 149.90
    E o subtotal é 299.80
    E o totalAmount é 299.80

  Cenário: Preço histórico preservado
    Dado um pedido criado com unitPrice 149.90
    Quando o preço do produto muda para 199.90
    E eu busco o pedido por id
    Então o unitPrice continua 149.90

  Cenário: Cliente inexistente
    Quando eu envio POST /orders com customerId 999
    Então a API responde 404 Not Found
    E nenhum pedido é persistido

  Cenário: Item inválido reverte tudo
    Dado um pedido com um item válido e um item de produto inexistente
    Quando eu envio POST /orders
    Então a API responde 404
    E nenhum pedido ou item é persistido
```

### US08 — Cancelar pedido

**Como** administrador, **quero** cancelar um pedido **para que** ele não siga para pagamento, mantendo o histórico.

```gherkin
Cenário: Cancelamento bem-sucedido
  Dado um pedido com status PENDING_PAYMENT
  Quando eu envio PATCH /orders/1/cancel
  Então a API responde 200 OK com status CANCELED

Cenário: Cancelamento duplicado
  Dado um pedido já cancelado
  Quando eu envio PATCH /orders/1/cancel
  Então a API responde 409 Conflict
```

---

## Épico: Pagamentos

### US09 — Criar pagamento

**Como** administrador, **quero** criar uma tentativa de pagamento para um pedido **para que** o pedido possa ser pago.

```gherkin
Cenário: Pagamento criado
  Dado um pedido existente com totalAmount 349.70
  Quando eu envio POST /payments com orderId
  Então a API responde 201 Created
  E amount = 349.70
  E status = PENDING

Cenário: Pedido já pago
  Dado um pedido com pagamento APPROVED
  Quando eu envio POST /payments para o mesmo pedido
  Então a API responde 409 Conflict

Cenário: Pagamento pendente duplicado
  Dado um pedido com pagamento PENDING
  Quando eu envio POST /payments para o mesmo pedido
  Então a API responde 409 Conflict
```

### US10 — Processar pagamento

**Como** operador, **quero** processar um pagamento pendente **para que** o pedido mude de status de pagamento.

```gherkin
Cenário: Aprovar pagamento
  Dado um pagamento com status PENDING
  Quando eu envio PATCH /payments/1/processPayment com result = APPROVED
  Então a API responde 200 OK
  E o status é APPROVED
  E processedAt é preenchido

Cenário: Rejeitar pagamento
  Dado um pagamento com status PENDING
  Quando eu envio result = REJECTED
  Então o status é REJECTED

Cenário: Pagamento já processado
  Dado um pagamento com status APPROVED
  Quando eu tento processar novamente
  Então a API responde 409 Conflict
```

---

## Épico: Qualidade & Entrega

### US11 — Suíte de testes automatizados

**Como** desenvolvedor, **quero** testes unitários e de integração **para que** eu possa refatorar com segurança.

```gherkin
Cenário: Testes rodam na CI
  Quando um push é feito na branch
  Então o pipeline executa os testes
  E o build falha se algum teste quebrar
```

### US12 — Ambiente reproduzível

**Como** desenvolvedor, **quero** rodar o projeto com um comando **para que** qualquer pessoa consiga avaliar o projeto.

```gherkin
Cenário: Subir ambiente
  Quando eu executo docker compose up
  Então a API sobe junto com o PostgreSQL
  E o Swagger fica acessível
```

### US13 — Recomendação de produtos com IA (RAG)

**Como** cliente, **quero** pedir recomendações em linguagem natural **para que** eu descubra produtos relevantes.

```gherkin
Cenário: Recomendação por similaridade
  Dado um catálogo com embeddings gerados
  Quando eu envio uma pergunta "presente para quem joga"
  Então a API retorna produtos ordenados por relevância
```
