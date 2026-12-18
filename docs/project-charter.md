# Project Charter — Commerce Management API

| | |
|---|---|
| **Project** | Commerce Management API |
| **Version** | v0.1.0 (under development) |
| **Owner / Author** | Sérgio Ricardo Feitosa |
| **Started** | 2026 |
| **Document status** | Approved for development |
| **Last update** | 2026-07 |

---

## 1. Justification & Vision

### 1.1 Context

Commerce backends are among the most common — and most instructive — systems a backend engineer can build. They combine relational modeling, transactional integrity, state machines and business rules that cannot be delegated to the client.

### 1.2 Problem

Most portfolio backends stop at CRUD. They expose entities directly, let the client define prices and totals, and treat orders/payments as plain tables. This produces code that *works* in a demo but collapses under real business constraints.

### 1.3 Vision

Build a backend that behaves like a real commerce core: the server owns monetary calculations, historical consistency and lifecycle transitions. The project should be **honest, testable and evolved in public** — a credible demonstration of backend engineering judgment.

### 1.4 Differentiators

- **Aggregate design** (`Order` → `OrderItem`) with cascade and orphan removal.
- **Historical price preservation** at purchase time.
- **Backend-owned totals** — the client cannot manipulate money.
- **Controlled state machines** for orders and payments.
- **Traceable requirements** linking business rules to code and tests.

---

## 2. SMART Objectives

| # | Objective | Specific | Measurable | Achievable | Relevant | Time-bound |
|---|---|---|---|---|---|---|
| **O1** | Deliver a documented REST commerce backend | 5 modules, OpenAPI docs | 100% endpoints documented | Yes | Portfolio | Current phase |
| **O2** | Enforce business rules in the domain | Validation inside services | 0 rules only in controllers | Yes | Correctness | Current phase |
| **O3** | Guarantee data consistency | Transactional aggregates | 0 partial writes on failure | Yes | Reliability | Current phase |
| **O4** | Build an automated safety net | Unit + integration tests | ≥ 70% line coverage | Yes | Quality | Next phase |
| **O5** | Make the project reproducible | Docker + compose | 1 command to run | Yes | DX / DevOps | Next phase |
| **O6** | Add an applied AI capability | RAG recommendations | Endpoint returns relevant products | Yes | Market differential | Later phase |
| **O7** | Keep documentation synchronized | docs/ updated per phase | 0 outdated claims | Yes | Credibility | Continuous |

---

## 3. Scope

### 3.1 In scope (this iteration)

- Customer management (CRUD + search by email)
- Product management (CRUD + activate/deactivate)
- Order creation, listing, retrieval and cancellation
- Payment attempt creation and processing
- Authentication foundation with JWT
- Database migrations with Flyway
- OpenAPI / Swagger documentation
- Engineering documentation (`docs/`)
- Automated tests, containerization and CI (planned)

### 3.2 Out of scope (explicitly)

- Frontend / mobile client
- Real payment gateways (Stripe, Mercado Pago) — only simulation
- Inventory warehouse management (WMS)
- Multi-tenancy / multi-store
- Shipping and logistics
- Emails / notifications / queue consumers
- Production deployment (cloud hosting)

### 3.3 Assumptions

- Single administrative user model (`users` linked 1:1 to `customer`).
- Payments are simulated; no external PSP integration.
- Currency is BRL (values stored as `NUMERIC(10,2)`).

### 3.4 Constraints

- Java 21 + Spring Boot 3 stack.
- PostgreSQL as the single source of truth.
- No direct client control over monetary values.

---

## 4. Stakeholders & Audience

| Stakeholder | Interest |
|---|---|
| **Author (Sérgio)** | Learning, portfolio, job placement |
| **Recruiters / Tech leads** | Evaluate backend maturity and engineering judgment |
| **Hiring managers** | Verify delivered, working software |
| **Future contributors** | Understand requirements and architecture quickly |
| **The author's future self** | Reconstruct decisions from `docs/` |

---

## 5. Milestones

| Milestone | Deliverable | Version |
|---|---|---|
| M1 | Customer API foundation | v0.1.0 |
| M2 | Product module | v0.1.0 |
| M3 | Order module | v0.1.0 |
| M4 | Payment module | v0.1.0 |
| M5 | Security hardening + tests | v0.2.0 |
| M6 | Infrastructure (Docker, CI) | v0.3.0 |
| M7 | Domain depth (stock, locking) | v0.4.0 |
| M8 | AI / RAG recommendations | v1.0.0 |

---

## 6. Risks & Mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| Scope creep | Delays delivery | Explicit out-of-scope list; phased roadmap |
| Documentation drift | Loss of trust | Update `docs/` in the same PR as code |
| Credentials in repo | Security | Environment variables; `.gitignore` guards |
| Thin test coverage | Fragile refactors | Testcontainers integration suite |
| Over-engineering for a solo project | Burnout | Pragmatic GitHub Flow; MVP per phase |

---

## 7. Success Criteria

1. A stranger can clone and run the project with clear instructions.
2. Every business rule is documented and reflected in code.
3. Monetary values cannot be forged by the client.
4. Tests cover the critical flows (order, payment, cancellation).
5. The README communicates the project in under 30 seconds.
6. The repository is safe to share publicly (no secrets).

---

## 8. Approval

This charter is the reference for scope and priorities. Changes must be recorded here and reflected in the roadmap before implementation.
