# Architecture

This repository is a reusable foundation with three local boundaries:

- `frontend/`: standalone Angular application with Angular Material and routing.
- `backend/`: Spring Boot application exposing HTTP APIs and owning database migrations.
- `compose.yaml`: local PostgreSQL dependency for development and integration checks.

Dependency direction is one-way at runtime:

- Browser clients load the Angular application.
- Angular may call versioned backend APIs when a feature requires it.
- Spring MVC exposes backend HTTP endpoints under `/api/v1`.
- Spring Data JPA talks to PostgreSQL.
- Flyway owns schema changes before JPA validates mappings.

The foundation currently has no business domain. The backend exposes only
`GET /api/v1/health`, and the baseline Flyway migration creates no business
tables.
