# Repository Agent Rules

1. Keep this repository a reusable Angular, Spring, and PostgreSQL foundation.
2. Preserve `.git/` and never commit or push unless a user explicitly asks.
3. Do not modify or delete `.idea/`; keep it ignored from the root.
4. Keep all repository artifacts in English.
5. Keep root hygiene files authoritative for editor, git, and environment rules.
6. Do not add nested `.git` directories.
7. Do not add nested `AGENTS.md` files.
8. Do not add MCP, connector, or AI-tool configuration to the repository.
9. Do not add root convenience scripts unless the repository direction changes.
10. Keep the frontend in `frontend/`.
11. Keep the backend in `backend/`.
12. Keep local PostgreSQL orchestration in root `compose.yaml`.
13. Do not containerize the frontend.
14. Do not containerize the backend.
15. Use Angular CLI and Angular Core `22.1.x`.
16. Use Angular Material `22.1.0`.
17. Keep the Angular app standalone.
18. Keep Angular routing enabled.
19. Use SCSS for Angular component and global styles.
20. Keep TypeScript strict.
21. Do not use `any` in application code.
22. Do not use double assertions to bypass typing.
23. Do not use type-suppression comments as a workaround.
24. Do not add frontend libraries beyond Angular, Angular Material, RxJS, and test/build tooling.
25. Keep the frontend shell neutral and reusable.
26. Do not add domain-specific content to the frontend foundation.
27. Do not add backend HTTP calls from the Angular shell.
28. Do not add an Angular development proxy.
29. Keep frontend tests focused on foundation behavior.
30. Use Java 25 for the backend.
31. Use Spring Boot `4.1.0`.
32. Keep the Maven artifact `backend`.
33. Keep the Java group `com.example`.
34. Keep the Java base package `com.example.foundation`.
35. Use the Maven Wrapper from `backend/` for Maven commands.
36. Retain `backend/.mvn/wrapper/maven-wrapper.properties`.
37. Retain `backend/mvnw`.
38. Retain `backend/mvnw.cmd`.
39. Keep backend dependencies limited to Spring MVC, Spring Data JPA, Jakarta Validation, Flyway, PostgreSQL, and Spring Boot test support.
40. Do not add Actuator.
41. Do not add H2.
42. Do not add Testcontainers.
43. Do not add mapping libraries.
44. Do not add code generators.
45. Do not add Spring Security.
46. Do not add authentication.
47. Do not add authorization.
48. Do not add users or roles.
49. Do not add business entities to the foundation.
50. Do not add deployment infrastructure.
51. Do not add localization.
52. Do not add observability frameworks.
53. Do not add caching.
54. Do not add queues.
55. Do not add schedulers.
56. Do not add speculative abstractions.
57. Keep `GET /api/v1/health` as a simple controller endpoint.
58. Do not add a service for health unless it gains business behavior.
59. Keep `HealthResponse` typed.
60. Keep controller tests as MVC-slice tests when PostgreSQL is not needed.
61. Do not keep generated full-context tests that require a database.
62. Keep `spring.jpa.hibernate.ddl-auto=validate`.
63. Keep `spring.jpa.open-in-view=false`.
64. Treat Flyway as the only schema-change authority.
65. Put migrations under `backend/src/main/resources/db/migration/`.
66. Keep baseline migrations free of business tables.
67. Use safe local-development defaults for datasource properties.
68. Allow datasource settings to be overridden by environment variables.
69. Keep `.env.example` safe for local development.
70. Never store production credentials.
71. Ignore `.env`.
72. Use PostgreSQL service name `db` in Compose.
73. Use the `postgres:18.4-alpine` image unless intentionally upgraded.
74. Mount PostgreSQL storage at `/var/lib/postgresql`.
75. Do not change Compose to a PostgreSQL legacy data subdirectory mount.
76. Expose local PostgreSQL on port `5432`.
77. Keep Compose values environment-overridable.
78. Keep README commands current for Windows, macOS, and Linux.
79. Document project-template rename steps when foundation identifiers change.
80. Keep `ARCHITECTURE.md` limited to current boundaries and dependency direction.
81. Keep issue templates focused on business rules, acceptance criteria, impact, reproduction, evidence, and regression risk.
82. Keep pull request notes focused on behavior, verification, and risk.
83. Remove unused code and dependencies when a slice is removed.
84. Validate with the documented frontend, backend, and PostgreSQL checks before declaring completion.
