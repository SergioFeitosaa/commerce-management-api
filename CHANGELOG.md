# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [Unreleased]

### Added
- Portuguese README (`README.pt-BR.md`) with language selector.
- Engineering documentation under `docs/` (charter, requirements, use cases, user stories, architecture, roadmap).
- `CHANGELOG.md`, `CONTRIBUTING.md` and `SECURITY.md`.

---

## [0.1.0] - 2026-07

### Added
- Customer management (CRUD, paginated list, search by email).
- Product management (CRUD, activate/deactivate).
- Order module: transactional creation, historical unit price, backend-owned totals, cancellation.
- Payment module: payment attempts and approve/reject processing.
- PostgreSQL with Flyway migrations (`V1` to `V6`).
- OpenAPI / Swagger UI documentation.
- JWT login endpoint with BCrypt password encoding.
- Unit tests for `CustomerService` (JUnit 5 + Mockito).

---

## Notes

- Versions are created at stable milestones (SemVer: `vMAJOR.MINOR.PATCH`).
- Each milestone is merged into `main` through a pull request.
