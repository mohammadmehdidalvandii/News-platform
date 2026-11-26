# 03 — Technology Stack

## 1. Technology Overview

This document defines the approved technology stack for the News Platform Backend.

Its purpose is to establish a consistent technical foundation and prevent unnecessary technology changes, dependency additions, or incompatible package versions during development.

The backend technology stack is based on:

- Node.js
- TypeScript
- Express.js
- PostgreSQL
- Prisma ORM
- Docker

All technologies must be selected according to project requirements, compatibility, maintainability, security, and long-term support.

Claude Code must follow this document when configuring the project and installing dependencies.

## 2. Runtime & Programming Language

### 2.1 Node.js

**Technology:** Node.js

**Target Version:** 26.x LTS

Purpose:

- Run the backend application.
- Handle HTTP requests.
- Execute asynchronous operations.
- Communicate with databases and external services.
- Run background application tasks.

Requirements:

- Use an official Node.js LTS release.
- Avoid experimental or non-LTS runtime versions.
- Keep local development and production runtime versions compatible.
- Define the Node.js version in the project configuration.
- Use a consistent runtime version in Docker.

### 2.2 TypeScript

**Technology:** TypeScript

**Target Version:** 6.0.x

Purpose:

- Provide static type checking.
- Improve code maintainability.
- Reduce runtime errors.
- Support structured application development.
- Improve IDE support and developer experience.

Requirements:

- Use TypeScript throughout the backend source code.
- Enable strict type checking.
- Avoid unnecessary use of `any`.
- Define shared types where appropriate.
- Keep type definitions consistent across modules.

JavaScript should only be used where technically required by external tooling or configuration.

## 3. Backend Framework

### 3.1 Express.js

**Technology:** Express.js

**Target Version:** 5.3.x

Purpose:

- Handle HTTP requests and responses.
- Define API routes.
- Integrate middleware.
- Handle request validation.
- Manage centralized error handling.
- Connect HTTP endpoints to application services.

Requirements:

- Use Express 5.
- Keep route handlers focused on HTTP responsibilities.
- Keep business logic outside controllers.
- Implement centralized error handling.
- Apply authentication and authorization middleware where required.
- Avoid placing database queries directly inside route handlers.

The application must follow the modular architecture defined in `02-system-architecture.md`.

## 4. Database

### 4.1 PostgreSQL

**Technology:** PostgreSQL

**Target Version:** 18.x

Purpose:

- Store user accounts.
- Store roles and permissions.
- Store subscription information.
- Store news articles and sources.
- Store AI processing records.
- Store newsletter information.
- Store other persistent business data.

Requirements:

- Use PostgreSQL as the primary relational database.
- Use database constraints to protect data integrity.
- Define appropriate indexes.
- Use transactions for operations that require atomicity.
- Design relationships according to business requirements.
- Use database migrations to manage schema changes.
- Avoid unnecessary database complexity.

PostgreSQL must run independently from the backend application.

## 5. ORM & Database Access

### 5.1 Prisma ORM

**Technology:** Prisma ORM

**Target Version:** 7.x stable release

Purpose:

- Define database models.
- Generate type-safe database queries.
- Manage database access.
- Handle schema migrations.
- Maintain relationships between entities.

Requirements:

- Use Prisma ORM 7.
- Do not install Prisma release candidates or experimental versions.
- Keep Prisma packages compatible with each other.
- Use migrations for database schema changes.
- Avoid raw SQL unless it provides a justified technical benefit.
- Keep database access responsibilities separate from business logic.
- Avoid exposing Prisma-specific implementation details outside appropriate application boundaries.

Claude Code must follow the official Prisma 7 setup and configuration requirements.

## 6. Authentication & Security

The backend must implement a secure authentication and authorization system.

Authentication, authorization, and subscription entitlements must remain separate concerns.

### 6.1 Approved Authentication Libraries

The following libraries are approved for the initial authentication implementation:

| Library | Responsibility |
|---|---|
| `jsonwebtoken` | JWT creation and verification |
| `argon2` | Secure password hashing using Argon2id |
| `cookie-parser` | Cookie parsing when cookie-based token transport is implemented |
| `express-rate-limit` | Rate limiting for authentication endpoints |
| `helmet` | HTTP security headers |

These libraries are approved for the initial implementation.

### 6.2 JWT Authentication

**Library:** `jsonwebtoken`

Purpose:

- Generate access tokens.
- Verify access tokens.
- Validate token expiration.
- Identify authenticated users.

Requirements:

- Use JWT for access token management.
- Keep access token expiration relatively short.
- Use secure signing secrets.
- Validate token signatures and expiration.
- Never expose signing secrets.
- Do not place sensitive personal information in token payloads.
- Do not treat JWT authentication as a replacement for authorization.

### 6.3 Password Hashing

**Library:** `argon2`

**Algorithm:** Argon2id

Purpose:

- Hash user passwords.
- Verify submitted passwords during authentication.

Requirements:

- Never store plain-text passwords.
- Use Argon2id.
- Use secure hashing parameters.
- Keep hashing configuration centralized.
- Never implement custom password-hashing algorithms.

### 6.4 Refresh Token Management

Refresh token management must be implemented separately from access token verification.

Requirements:

- Support access token renewal.
- Support refresh token rotation.
- Support refresh token revocation.
- Track token or session expiration.
- Store refresh token records or securely managed token hashes in PostgreSQL.
- Never store plain-text refresh tokens in the database.
- Support logout and session invalidation.

Refresh token lifecycle management must be implemented inside the Auth module.

### 6.5 Cookie Handling

**Library:** `cookie-parser`

This library may be used when cookie-based token transport is implemented.

Cookie security requirements:

- Use `HttpOnly` where appropriate.
- Use `Secure` in production.
- Configure `SameSite` according to the application's authentication and deployment requirements.
- Apply appropriate CSRF protection when cookie-based authentication requires it.
- Never expose sensitive authentication cookies to client-side JavaScript.

The exact cookie and token transport strategy must be documented in `06-security-rules.md`.

### 6.6 Rate Limiting

**Library:** `express-rate-limit`

Purpose:

- Protect authentication endpoints.
- Reduce brute-force login attempts.
- Limit abusive API requests.

Requirements:

- Apply rate limiting to login and registration endpoints where appropriate.
- Configure stricter limits for sensitive authentication operations.
- Return consistent rate-limit error responses.
- Keep rate-limit configuration centralized.

### 6.7 Security Headers

**Library:** `helmet`

Purpose:

- Configure HTTP security headers.
- Reduce common browser-based security risks.
- Establish secure default HTTP response policies.

Requirements:

- Configure Helmet in the Express application.
- Review its configuration according to deployment requirements.
- Avoid weakening security policies without justification.

### 6.8 Authentication Scope

The initial authentication implementation must support:

- User registration.
- User login.
- User logout.
- Access token verification.
- Refresh token rotation.
- Session invalidation.
- Password hashing.
- Password recovery.
- Email verification.

Two-factor authentication and social authentication are future capabilities.

**Passport.js is not included in Phase 1.**

It may be reconsidered if future authentication requirements justify additional authentication strategies.

## 7. Authorization & Access Control

Authorization must be implemented independently from authentication.

The system must support Role-Based Access Control (RBAC) with explicit permissions.

Responsibilities include:

- Role management.
- Permission management.
- Assigning roles to users.
- Assigning permissions to roles.
- Checking permissions before protected operations.
- Enforcing administrative access restrictions.

The authorization system must support roles such as:

- User.
- Admin.
- Super Admin.
- Content Manager.
- Support.

These roles are initial concepts and their exact permission assignments must be defined separately.

The system must also support subscription-based entitlements independently from RBAC.

A subscription plan must never automatically grant administrative permissions.

## 8. Data Validation

### 8.1 Zod

**Technology:** Zod

**Status:** Approved for initial implementation.

Purpose:

- Validate incoming API requests.
- Validate request parameters.
- Validate query parameters.
- Validate environment configuration.
- Provide reusable validation schemas.

Requirements:

- Validate external input before processing.
- Do not rely exclusively on TypeScript types for runtime validation.
- Keep validation rules close to the relevant feature.
- Return consistent validation errors.
- Avoid duplicating validation logic unnecessarily.

## 9. API Development

The backend must expose RESTful HTTP APIs.

Requirements:

- Use consistent API naming conventions.
- Use appropriate HTTP methods.
- Return consistent response structures.
- Use appropriate HTTP status codes.
- Validate incoming requests.
- Apply authentication and authorization where required.
- Implement pagination for collection endpoints when necessary.
- Keep API behavior documented.

The project will use:

`backend/Docs/api-integration-guide.md`

This document is the primary API integration reference for the frontend.

Every new endpoint and every relevant endpoint change must be reflected in the API integration guide.

A separate OpenAPI specification is not required for the initial development phase.

## 10. Background Processing

The backend must support asynchronous application operations.

Potential operations include:

- News collection.
- News processing.
- AI summarization.
- Duplicate detection.
- Newsletter preparation.
- Newsletter distribution.
- Telegram notifications.

### 10.1 Phase 1 Strategy

The initial implementation must avoid unnecessary queue infrastructure.

Requirements:

- Do not introduce Redis in Phase 1.
- Do not introduce BullMQ in Phase 1.
- Use simple and appropriate asynchronous processing mechanisms.
- Keep long-running operations separate from normal HTTP request handling.
- Implement basic execution-status tracking where required.
- Handle failures and retries where appropriate.

### 10.2 Future Scalability

Redis and BullMQ may be introduced in future phases when the system requires:

- Distributed background jobs.
- Higher processing throughput.
- Multiple workers.
- Advanced job scheduling.
- Reliable queue-based execution.

Their future introduction must not require rewriting the core business logic.

## 11. External Service Integrations

The backend must support communication with external services.

### 11.1 AI Providers

Purpose:

- News summarization.
- News classification.
- Content analysis.
- Other approved AI processing operations.

Requirements:

- Keep AI provider communication isolated.
- Avoid coupling business logic to a single AI provider.
- Keep API credentials in environment variables.
- Handle external API failures.
- Support future provider changes.

The exact AI provider and SDK selection must be defined when implementing the AI integration.

### 11.2 Telegram Bot API

Purpose:

- Send news notifications.
- Publish approved content.
- Support Telegram bot operations.

Requirements:

- Keep Telegram API communication isolated.
- Store bot credentials securely.
- Handle Telegram API errors.
- Avoid coupling core news logic directly to Telegram-specific implementation.

The Telegram SDK or HTTP client must be selected during implementation.

### 11.3 n8n

Purpose:

- External workflow automation.
- Scheduled workflow execution.
- Automation orchestration.
- Communication with approved backend endpoints.

Requirements:

- Use controlled API or webhook communication.
- Authenticate protected integration endpoints.
- Validate incoming webhook data.
- Avoid exposing internal backend operations unnecessarily.

## 12. Testing

Automated testing must be part of backend development.

Recommended testing categories:

- Unit Tests.
- Integration Tests.
- API Tests.
- Authentication Tests.
- Authorization Tests.
- Subscription Entitlement Tests.

A testing framework must be selected based on compatibility with the approved Node.js and TypeScript versions.

Tests must cover important business rules, security-sensitive operations, and module boundaries.

Claude Code must not install multiple overlapping testing frameworks without a clear technical reason.

## 13. Code Quality & Formatting

The backend must maintain consistent code quality.

Recommended tools:

| Tool | Purpose |
|---|---|
| ESLint | Code linting |
| Prettier | Code formatting |
| TypeScript Compiler | Static type checking |

Requirements:

- Use consistent formatting rules.
- Enable strict TypeScript checks.
- Avoid unused variables and unnecessary code.
- Keep naming conventions consistent.
- Run linting and type checking before considering tasks complete.
- Configure scripts for repeatable quality checks.

## 14. Containerization & Deployment

### 14.1 Docker

**Technology:** Docker

Purpose:

- Containerize the backend application.
- Provide consistent development and production environments.
- Simplify deployment.
- Isolate application dependencies.

Requirements:

- The backend must have its own Dockerfile.
- Use an appropriate production image.
- Avoid including unnecessary development dependencies in the production image.
- Keep secrets outside Docker images.
- Use environment variables for configuration.
- Ensure the container can start and stop safely.

### 14.2 Docker Compose

Docker Compose will be managed at the root repository level because it coordinates multiple project services.

The root Compose configuration may include:

- Backend.
- Frontend.
- PostgreSQL.
- Future shared infrastructure services.

The backend must not independently introduce a conflicting Compose configuration for the entire repository.

## 15. Environment Configuration

Application configuration must be managed through environment variables.

Requirements:

- Use `.env` for local development.
- Provide `.env.example` with required variable names.
- Never commit real secrets.
- Validate required environment variables during application startup.
- Separate development, testing, and production configurations.
- Keep configuration access centralized.

Sensitive values include:

- Database credentials.
- JWT signing secrets.
- Refresh token secrets, if applicable.
- AI provider API keys.
- Telegram bot tokens.
- External service credentials.

## 16. Logging & Monitoring

The backend must support structured and useful application logging.

Recommended logging technology:

**Pino**

Purpose:

- Record application events.
- Record errors.
- Track important operations.
- Support debugging.
- Improve production observability.

Requirements:

- Use structured logging.
- Avoid logging passwords, tokens, or sensitive personal information.
- Record relevant authentication and administrative security events.
- Keep error information useful without exposing internal details to API consumers.
- Separate development and production logging behavior where appropriate.

Advanced monitoring infrastructure is not required in Phase 1.

## 17. Dependency Management

Dependency management must remain controlled and predictable.

Requirements:

- Use npm as the initial package manager.
- Maintain `package-lock.json`.
- Install only required dependencies.
- Avoid duplicate libraries with overlapping responsibilities.
- Avoid unnecessary packages.
- Prefer stable releases.
- Do not install beta, alpha, experimental, or release-candidate packages without explicit approval.
- Keep dependencies compatible with the approved Node.js runtime.
- Review dependency security advisories.
- Document significant dependency changes.

Claude Code must not independently replace approved core technologies.

If an additional dependency is required, Claude Code must explain:

1. Why the dependency is needed.
2. What problem it solves.
3. Whether an existing dependency can solve the same problem.
4. Whether it introduces additional infrastructure or operational complexity.

Dependencies that materially change the approved technology stack require approval before installation.

## 18. Phase 1 Technology Scope

The following table defines the initial technology scope.

| Technology | Phase 1 | Future |
|---|---|---|
| Node.js | Required | Continue |
| TypeScript | Required | Continue |
| Express.js | Required | Continue |
| PostgreSQL | Required | Continue |
| Prisma ORM | Required | Continue |
| Docker | Required | Continue |
| Docker Compose | Required at repository level | Continue |
| jsonwebtoken | Approved | Continue |
| argon2 | Approved | Continue |
| cookie-parser | Conditional | Continue |
| express-rate-limit | Approved | Continue |
| Helmet | Approved | Continue |
| Zod | Approved | Continue |
| ESLint | Required | Continue |
| Prettier | Required | Continue |
| Pino | Recommended | Continue |
| Redis | Not included | Optional |
| BullMQ | Not included | Optional |
| Passport.js | Not included | Reconsider if needed |
| Advanced Monitoring | Not included | Optional |
| Payment Gateway | Not included | Future |
| Advanced Queue Infrastructure | Not included | Future |
| Two-Factor Authentication | Not included | Future |
| Social Authentication | Not included | Future |

Recommended and conditional dependencies must be evaluated for actual implementation needs before installation.

## 19. Version & Compatibility Policy

The following target versions define the initial technical baseline:

| Technology | Target Version |
|---|---|
| Node.js | 26.x LTS |
| TypeScript | 6.0.x |
| Express.js | 5.3.x |
| PostgreSQL | 18.x |
| Prisma ORM | 7.x stable |

Requirements:

- Use stable and supported releases.
- Do not automatically upgrade major versions.
- Keep compatible package versions.
- Record exact installed package versions in `package.json` and `package-lock.json`.
- Verify compatibility before installing dependencies.
- Apply security and patch updates when appropriate.
- Document significant version upgrades.

The target versions are the approved baseline. Claude Code must verify the latest compatible patch release before installation.

If a target version becomes unsupported or incompatible, Claude Code must explain the issue and request approval before changing the approved baseline.

## 20. Implementation Responsibilities

Claude Code is responsible for:

- Setting up the approved runtime and development environment.
- Installing approved dependencies.
- Configuring TypeScript.
- Configuring Express.
- Connecting PostgreSQL through Prisma.
- Configuring Docker.
- Setting up environment validation.
- Implementing the approved authentication libraries.
- Implementing refresh token lifecycle management.
- Implementing role and permission enforcement.
- Configuring testing and code-quality tools.
- Verifying package compatibility.
- Maintaining dependency versions.
- Updating this document when approved technology decisions change.

Claude Code must not:

- Introduce Redis or BullMQ in Phase 1.
- Replace the approved database or ORM.
- Install unnecessary infrastructure.
- Introduce major dependencies without justification.
- Use experimental packages without approval.
- Introduce Passport.js in Phase 1.
- Change the approved technology stack without authorization.

All significant technology decisions and approved changes must be recorded in `10-execution-history.md`.