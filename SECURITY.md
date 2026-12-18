# Security Policy

## Supported Versions

| Version | Supported |
|---|---|
| 0.1.x | Development |
| 1.x | Planned |

This is a portfolio project under active development. Security fixes are applied directly to `main`.

---

## Reporting a Vulnerability

Please **do not** open a public issue for security reports.

Instead, report privately:

- Open a **security advisory** on GitHub, or
- Contact the maintainer: [sergio.feitosa2@gmail.com](mailto:sergio.feitosa2@gmail.com)

Include: a description, steps to reproduce, affected version and potential impact.

---

## Security Practices in This Repository

| Practice | Status |
|---|---|
| Passwords hashed with BCrypt | Done |
| JWT for authentication | In progress |
| Secrets via environment variables | Planned |
| No credentials in version control | Enforced (see `.gitignore`) |
| Parameterized queries via Spring Data JPA | Done |
| Input validation (Bean Validation) | Done |
| Centralized error handling (no stack traces leaked) | Done |

---

## Rules for Contributors

1. Never commit credentials, tokens or private keys.
2. Use a local profile (`.env` / `application-local.yml`) excluded from Git.
3. Keep dependencies updated (`./mvnw versions:display-dependency-updates`).
4. Validate all external input at the API boundary.

---

## Scope

The following are **out of scope** for this project: real payment processing, production cloud deployment, and multi-tenant isolation.
