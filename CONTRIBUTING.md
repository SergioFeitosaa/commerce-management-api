# Contributing

Thank you for your interest in contributing to **Commerce Management API**.

This is a portfolio project, but it follows the same discipline expected in a professional repository: small branches, atomic commits, code review through pull requests and up-to-date documentation.

---

## Getting started

1. Fork and clone the repository.
2. Create a feature branch from `main`.
3. Set up your environment (Java 21, Maven, PostgreSQL). See the [README](./README.md).
4. Make your changes.
5. Open a pull request against `main`.

---

## Branching model

The project uses a pragmatic **GitHub Flow**:

| Branch | Purpose |
|---|---|
| `main` | Stable, production-ready. Never commit directly. |
| `feature/<issue>-<name>` | One branch per feature or fix. |
| `hotfix/<name>` | Urgent production fixes. |

```bash
git checkout -b feature/issue-07-order-cancel main
```

---

## Commit convention

We use **Conventional Commits**:

| Prefix | Use for |
|---|---|
| `feat:` | New functionality |
| `fix:` | Bug fixes |
| `docs:` | Documentation only |
| `test:` | Tests |
| `refactor:` | Code restructuring without behavior change |
| `chore:` | Build, dependencies, tooling |
| `ci:` | CI/CD configuration |
| `perf:` | Performance improvements |

Example:

```bash
git commit -m "feat(orders): add order cancellation"
```

Reference the issue in the pull request (`Closes #5`).

---

## Definition of done

- [ ] Code compiles and tests pass (`./mvnw test`).
- [ ] Business rules are covered by tests.
- [ ] `docs/` is updated if behavior changes.
- [ ] No credentials or secrets in the repository.
- [ ] Commit history is atomic and descriptive.

---

## Code review

Every change goes through a pull request. Reviewers check:

1. Correctness of the business rule.
2. Transactional and consistency boundaries.
3. API contract (DTOs, validation, error responses).
4. Documentation and test coverage.

---

## Code of conduct

Be respectful and constructive. This is a learning project; questions are welcome.
