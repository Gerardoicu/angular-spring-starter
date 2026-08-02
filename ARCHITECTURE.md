# Architecture

This repository is a reusable foundation with three local boundaries:

- `frontend/`: standalone Angular application with Angular Material, routing, and typed authentication infrastructure.
- `backend/`: Spring Boot application exposing HTTP APIs, enforcing authentication and roles, and owning database migrations.
- `compose.yaml`: local PostgreSQL dependency for development and integration checks.

Dependency direction is one-way at runtime:

- Browser clients load the Angular application.
- Angular calls versioned backend APIs through relative `/api/v1` URLs. Local development uses the Angular proxy; production is same-origin.
- Spring MVC exposes backend HTTP endpoints under `/api/v1`.
- Spring Security validates short-lived JWT access tokens and enforces backend authorization.
- Spring Data JPA talks to PostgreSQL.
- Flyway owns schema changes before JPA validates mappings.
- Refresh-token families and single-use refresh sessions are stored server-side as hashes so they can be rotated, revoked, expired, and invalidated by logout.

The frontend keeps access tokens in memory only. Refresh tokens are HttpOnly
cookies, and CSRF protection is required for cookie-backed authentication POSTs.
Angular guards are navigation UX only; backend security remains the
authorization boundary.

The foundation currently has no business domain. The backend exposes public
health, authentication endpoints, current-user identity, and an admin check for
authorization verification.
