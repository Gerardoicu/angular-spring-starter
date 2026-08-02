# Repository Agent Rules

1. Keep this repository a reusable Angular, Spring, and PostgreSQL foundation.
2. Preserve `.git/` and never commit or push unless the user explicitly asks.
3. Do not modify or delete `.idea/`; keep it ignored from the root.
4. Keep all repository artifacts in English.
5. Keep root hygiene files authoritative for editor, git, and environment rules.
6. Do not add nested `.git` directories, nested `AGENTS.md` files, or AI-tool configuration.
7. Do not add root convenience scripts unless the repository direction changes.
8. Keep the frontend in `frontend/`, the backend in `backend/`, and local PostgreSQL in root `compose.yaml`.
9. Do not containerize the frontend or backend.

## Task Lifecycle

10. A GitHub Issue defines requirements and scope. It does not authorize implementation.
11. Pasting, assigning, referencing, or asking to implement an Issue does not approve a gated implementation plan.
12. Roadmap text and prior conversation do not approve a plan.
13. Generic messages such as "continue", "proceed", "implement it", or "start the ticket" do not approve gated changes.
14. Small, explicit, non-gated fixes may be implemented directly when the user asks for implementation.
15. Do not expand gated planning into speculative architecture or unrelated research.

## Mandatory Preflight

16. Before any file write, dependency installation, schema command, or implementation action, identify whether the task triggers an approval gate.
17. Approval gates include authentication or authorization.
18. Approval gates include database schema or migration changes.
19. Approval gates include public API additions or breaking changes.
20. Approval gates include production dependency additions or replacements.
21. Approval gates include cross-module abstractions.
22. Approval gates include destructive or irreversible actions.
23. Approval gates include material scope beyond the ticket.
24. If any gate is triggered, the first turn must be plan-only.
25. Plan-only means no file changes, installations, migrations, staging, commits, or implementation commands.

## Required Plan

26. The plan must identify the ticket.
27. The plan must identify triggered gates.
28. The plan must identify proposed files.
29. The plan must identify dependencies.
30. The plan must identify API changes.
31. The plan must identify schema changes.
32. The plan must identify security decisions.
33. The plan must identify tests.
34. The plan must identify exclusions.
35. The plan must identify material risks.
36. Stop after presenting the plan.

## Explicit Approval

37. The only implementation approval for a gated ticket is a user message matching `APPROVE PLAN: <TICKET-ID>`.
38. Approval applies only to the latest plan for that exact ticket.
39. An Issue, assignment, branch, previous implementation request, or successful test is not approval.
40. If the approved plan changes materially during implementation, stop and present the plan delta.
41. A material plan delta requires a user message matching `APPROVE PLAN UPDATE: <TICKET-ID>`.
42. Final reports for gated implementation must state which approval phrase authorized the work.
43. If no valid approval exists for a gated change, the final verdict must be `NOT AUTHORIZED TO IMPLEMENT`.

## Branch Protection

44. Planning may occur on `main` because it is read-only.
45. Before implementation, `main` must be clean and synchronized.
46. Approved ticket implementation must occur on a dedicated English task branch.
47. Never implement a ticket directly on `main`.
48. If `main` is dirty before a new ticket, stop instead of stashing, resetting, or moving unrelated work automatically.

## Project Initialization Gate

- While template placeholder identity remains, business feature implementation is blocked.
- The first product task must be `PROJECT-001: Initialize product identity`, created through the initialization Issue form.
- The first turn is plan-only, and implementation requires exactly `APPROVE PLAN: PROJECT-001`.
- Initialization occurs on `initialization/001-product-identity`.
- Permitted initialization changes are product identity, Java, Maven, and Angular identifiers, local database identifiers, directly affected current documentation, and identity-specific rules already present in `AGENTS.md`.
- Initialization must remove the one-time issue form and template-only first-use instructions from the generated product.
- Initialization must not add business modules, entities, tables, roles, dependencies, deployment infrastructure, or speculative architecture.
- Business work starts only after initialization is merged and CI passes.
- Reusable-template maintenance remains allowed when the task explicitly targets the generic foundation rather than a product feature.

## Frontend Rules

49. Use Angular CLI and Angular Core `22.1.x`.
50. Use Angular Material `22.1.0`.
51. Keep the Angular app standalone with routing enabled.
52. Use SCSS for Angular component and global styles.
53. Keep TypeScript strict.
54. Do not use `any`, double assertions, or type-suppression comments as workarounds.
55. Do not add frontend libraries beyond Angular, Angular Material, RxJS, and test/build tooling without an approved gated plan.
56. Keep Angular guards as navigation UX only; backend security remains the authorization boundary.

## Backend Rules

57. Use Java 25 and Spring Boot `4.1.0`.
58. Keep the Maven artifact `backend`, group `com.example`, and base package `com.example.foundation`.
59. Use the Maven Wrapper from `backend/` for Maven commands.
60. Use the JDK exposed through `JAVA_HOME` and `PATH`. Do not search for or hardcode workstation-specific JDK installation paths.
61. Run Maven Wrapper commands from `backend/`, where `pom.xml` is located.
62. Retain `backend/.mvn/wrapper/maven-wrapper.properties`, `backend/mvnw`, and `backend/mvnw.cmd`.
63. Keep backend dependencies limited to approved foundation dependencies.
64. Do not add Actuator, H2, Testcontainers, mapping libraries, code generators, or speculative infrastructure without an approved gated plan.
65. Keep authentication and authorization in the backend security boundary.
66. Use short-lived JWT access tokens for API authentication.
67. Store refresh sessions server-side as revocable hashed token material.
68. Use enums for fixed roles in Java and TypeScript.
69. Do not add business entities outside approved ticket scope.
70. Keep `GET /api/v1/health` public and simple.
71. Do not add a service for health unless it gains business behavior.
72. Keep controller tests as MVC-slice tests when PostgreSQL is not needed.
73. Do not keep generated full-context tests that require a database.

## Database And Local Environment

74. Keep `spring.jpa.hibernate.ddl-auto=validate`.
75. Keep `spring.jpa.open-in-view=false`.
76. Treat Flyway as the only schema-change authority.
77. Put migrations under `backend/src/main/resources/db/migration/`.
78. Use safe local-development defaults for datasource properties.
79. Allow datasource settings to be overridden by environment variables.
80. Keep `.env.example` safe for local development and never store production credentials.
81. Ignore `.env`.
82. Use PostgreSQL service name `db` in Compose.
83. Use the `postgres:18.4-alpine` image unless intentionally upgraded.
84. Mount PostgreSQL storage at `/var/lib/postgresql`.
85. Do not change Compose to a PostgreSQL legacy data subdirectory mount.
86. Expose local PostgreSQL on port `5432`.
87. Keep Compose values environment-overridable.

## Documentation And Completion

88. Keep README commands current for Windows, macOS, and Linux.
89. Keep `ARCHITECTURE.md` limited to current boundaries and dependency direction.
90. Keep issue templates focused on approved requirement fields and the gated-plan notice.
91. Keep pull request notes focused on behavior, verification, risk, and gate compliance.
92. Remove unused code and dependencies when a slice is removed.
93. Validate with the documented checks before declaring implementation complete.
94. Keep CI cloud-provider-neutral, least-privilege, pinned to full action SHAs, and validation-only until deployment is approved.
95. Represent controlled sets with enums, prefer framework typed values, and use focused owner-local constants for required string or numeric technical values; never use raw controlled values in comparisons, authorization rules, configuration logic, cryptographic configuration, or protocol handling, while allowing one-off prose, intentional invalid test inputs, and independent external-contract expectations to stay inline. Do not add generic `Constants`, `SecurityConstants`, `Utils`, `Common`, or `Helpers` classes.
