# Roadmap — Commerce Management API

> Evolução incremental do projeto. Status: ✅ Concluído · 🚧 Em andamento · ⏳ Planejado

---

## Visão de produto

Transformar a API em um **backend de commerce completo e reproduzível**, com testes, infraestrutura e um diferencial em **IA aplicada (RAG)**.

---

## Fases

### Fase 1 — Customer API Foundation ✅

- [x] Setup do projeto (Spring Boot 3, Java 21, Maven)
- [x] Conexão com PostgreSQL
- [x] Entidade e repositório de Customer
- [x] Service e Controller de Customer
- [x] CRUD completo
- [x] DTO pattern
- [x] Validação com Bean Validation
- [x] Tratamento centralizado de exceções
- [x] Paginação e ordenação
- [x] Documentação OpenAPI/Swagger

### Fase 2 — Product Module ✅

- [x] Modelagem do produto
- [x] Persistência e migrações
- [x] DTOs de produto
- [x] CRUD de produto
- [x] Ativação e desativação
- [x] Documentação Swagger

### Fase 3 — Order Module ✅

- [x] Modelagem de `Order` e `OrderItem`
- [x] Relacionamentos JPA e aggregate
- [x] Migrações do módulo
- [x] Criação transacional de pedido
- [x] Preservação de preço histórico
- [x] Cálculo de subtotal e total no backend
- [x] Listagem, busca e cancelamento
- [x] Documentação Swagger

### Fase 4 — Payment Module ✅

- [x] Modelagem de `Payment`
- [x] Máquina de estados do pagamento
- [x] Criação de pagamento vinculado ao pedido
- [x] Processamento (aprovar/rejeitar)
- [x] Regras de conflito
- [x] Documentação Swagger

### Fase 5 — Security 🚧

- [x] Entidade `User` + `UserDetails`
- [x] Login com JWT
- [x] BCrypt
- [ ] Integrar filtro JWT à cadeia de segurança
- [ ] Proteger endpoints por role
- [ ] Segredos via variável de ambiente
- [ ] Testes de autenticação

### Fase 6 — Qualidade ⏳

- [ ] Testes unitários de `OrderService`, `PaymentService`, `ProductService`
- [ ] Testes de controller (`@WebMvcTest`)
- [ ] Testes de integração com Testcontainers
- [ ] Cobertura com JaCoCo (meta ≥ 70%)

### Fase 7 — Infraestrutura ⏳

- [ ] Dockerfile
- [ ] `docker-compose.yml` (app + PostgreSQL)
- [ ] GitHub Actions (build + testes)
- [ ] Actuator + `/actuator/health`
- [ ] Perfis de ambiente (`application-dev`, `application-prod`)

### Fase 8 — Profundidade de Domínio ⏳

- [ ] Fechar lifecycle do pedido (`PAID` após pagamento aprovado)
- [ ] Controle de estoque (baixa/estorno)
- [ ] `@Version` (optimistic locking)
- [ ] Múltiplos métodos de pagamento (PIX, cartão, boleto)
- [ ] Simulação de gateway externo

### Fase 9 — IA / RAG ⏳

- [ ] Definir provedor de embeddings (OpenAI ou local)
- [ ] `pgvector` no PostgreSQL
- [ ] Entidade `product_embedding`
- [ ] Geração e sync de embeddings
- [ ] Endpoint de recomendação por linguagem natural
- [ ] Avaliação de relevância (recall/precision)

---

## Milestones & Versões

| Versão | Marco | Entrega |
|---|---|---|
| `v0.1.0` | M1–M4 | CRUD + pedidos + pagamentos + documentação |
| `v0.2.0` | M5 | Segurança consolidada + testes |
| `v0.3.0` | M6 | CI/CD + Docker + Actuator |
| `v0.4.0` | M7 | Estoque + concorrência + múltiplos pagamentos |
| `v1.0.0` | M8 | IA/RAG de recomendação |

---

## Princípios de evolução

1. **Uma feature por branch**, com PR e revisão.
2. **Docs sincronizados** no mesmo PR do código.
3. **Testes antes de refatorar** regras críticas.
4. **Sem segredos no repositório**.
5. **Commits atômicos** com Conventional Commits.
