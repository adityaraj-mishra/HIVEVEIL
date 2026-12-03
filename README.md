# HIVEVEIL

### Identity. Access. Authority.

HIVEVEIL is an Enterprise Identity Governance and Administration (IGA) platform designed to simplify and centralize identity lifecycle management, access governance, approval workflows, and access auditing.

## Project Vision

Build a secure, modular, and extensible Identity Governance platform that provides centralized visibility and control over user identities and their application access.

## Core Modules

1. Identity Management
2. Application Catalogue
3. Access Request Management
4. Approval Engine
5. Provisioning Engine
6. Audit and Monitoring

## Technology Stack

| Layer | Technology |
|---|---|
| Backend | Java 27, Spring Boot 4.2 |
| Frontend | React, TypeScript, Bootstrap 5 |
| Database | PostgreSQL |
| ORM | Spring Data JPA, Hibernate |
| Migration | Flyway |
| Authentication | Keycloak, OAuth2, OIDC |
| Security | Spring Security, JWT |
| Caching | Redis |
| Containerization | Docker |
| Testing | JUnit, Mockito, Testcontainers |
| CI/CD | GitHub Actions |

## Architecture

HIVEVEIL initially follows a Modular Monolith architecture, with clearly separated business modules and responsibilities.

The architecture will prioritize maintainability, security, testability, and simplicity.

## Development Status

**Current Stage:** Project Foundation

The initial development phase focuses on establishing the backend, frontend, database, and development infrastructure.

## Project Structure

```text
HIVEVEIL/
├── backend/
├── frontend/
├── infrastructure/
├── documentation/
├── scripts/
├── .gitignore
└── README.md
```

## Development Philosophy

- Security by design.
- Clean architecture and SOLID principles.
- Modular and maintainable code.
- Automated testing.
- Documented architectural decisions.
- Practical implementation over unnecessary complexity.

## License

License to be determined.