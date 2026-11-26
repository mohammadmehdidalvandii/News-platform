# 02 — System Architecture

## 1. Architecture Overview

The backend will follow a **Modular Monolith architecture** with Feature-Based organization and layered application design.

The system will run as a single backend application while maintaining clear boundaries between business modules.

This architecture is selected to provide:

- Clear separation of business responsibilities.
- Maintainable and testable code.
- Independent development of functional modules.
- Controlled communication between modules.
- Future scalability without introducing unnecessary distributed-system complexity.

The architecture must support current product requirements while allowing future capabilities to be introduced without major structural changes.

## 2. Architectural Principles

The backend architecture must follow these principles:

### 2.1 Modular Monolith

- Keep the backend as one deployable application.
- Organize business capabilities into independent modules.
- Avoid unnecessary microservice separation.
- Maintain clear boundaries between modules.

### 2.2 Feature-Based Organization

- Organize the application around business features.
- Keep each feature's responsibilities within its module.
- Avoid mixing unrelated business logic.

### 2.3 Separation of Concerns

Separate responsibilities such as:

- Business logic.
- HTTP request handling.
- Data access.
- External service communication.
- Authentication and authorization.
- Background processing.

### 2.4 Scalability

The architecture must allow new features, subscription plans, permissions, integrations, and processing workflows to be added without redesigning the entire system.

### 2.5 Security by Design

Security must be considered at every architectural level, especially in user management, authentication, authorization, API access, and administrative operations.

## 3. Application Organization

The application must be organized around independent business modules.

Each module should have clearly defined responsibilities and communicate with other modules through controlled interfaces.

The final source-code directory structure and internal module organization must be designed by Claude Code based on these architectural principles.

The architecture documentation defines responsibilities and boundaries, not an inflexible source-code structure.

## 4. Application Layers

The application should follow a layered design.

### 4.1 Presentation Layer

Responsible for handling incoming HTTP requests and outgoing HTTP responses.

Responsibilities:

- Routing.
- Controllers.
- Request validation.
- Middleware integration.
- Response formatting.

### 4.2 Business Logic Layer

Responsible for implementing business rules and application workflows.

Responsibilities:

- Business operations.
- Application services.
- Permission-related business rules.
- Subscription-related business rules.
- Coordination between modules.

### 4.3 Data Access Layer

Responsible for communication with the database.

Responsibilities:

- Database queries.
- Data persistence.
- Repository operations where appropriate.
- Transaction management.

### 4.4 Infrastructure Layer

Responsible for technical integrations and infrastructure-related operations.

Responsibilities:

- External APIs.
- AI providers.
- Telegram API.
- n8n integration.
- Background processing infrastructure.
- Logging and monitoring integrations.

## 5. Core Backend Modules

The backend should support the following primary modules.

| Module | Responsibility |
|---|---|
| Auth | Authentication and session management |
| Users | User accounts and profiles |
| Access Control | Roles and permissions |
| Subscriptions | Subscription plans and user subscriptions |
| News | News collection and management |
| AI Processing | AI-based news processing |
| Newsletters | Newsletter management and distribution |
| Telegram | Telegram bot business operations |
| Admin | Administrative operations |

The final module boundaries and any additional supporting modules must be determined during implementation.

## 6. Identity & Access Management

The backend must implement a centralized and extensible Identity and Access Management (IAM) design.

The system must distinguish between four separate concepts:

1. User Identity.
2. Authentication.
3. Authorization.
4. Subscription Entitlements.

These concepts must not be combined into a single user-role or subscription field.

### 6.1 User Identity

Represents the identity and account of a person using the platform.

The system must support:

- User registration.
- User profile management.
- Account status management.
- Account activation and deactivation.
- Account suspension.
- Password management.
- Account recovery.

### 6.2 Authentication

Authentication determines whether a user is who they claim to be.

The architecture must support:

- Secure registration and login.
- Secure password storage.
- Access token management.
- Refresh token management.
- Logout and session invalidation.
- Email verification.
- Password recovery.
- Future two-factor authentication support.

The exact authentication strategy and token implementation must be selected during technical implementation and documented separately.

### 6.3 Authorization

Authorization determines whether an authenticated user can perform a specific operation.

The system must use a Role-Based Access Control (RBAC) model combined with explicit permissions.

Roles group permissions, while permissions represent individual actions.

Example permissions:

- `users.read`
- `users.create`
- `users.update`
- `users.delete`
- `news.read`
- `news.create`
- `news.update`
- `news.delete`
- `subscriptions.read`
- `subscriptions.manage`
- `admin.access`

Permission names are illustrative and may be refined during implementation.

### 6.4 Role Management

The architecture must support multiple roles.

Potential roles include:

| Role | Responsibility |
|---|---|
| User | Standard platform user |
| Admin | General platform administration |
| Super Admin | Full administrative authority |
| Content Manager | News and content management |
| Support | User support operations |

These are initial role concepts, not a finalized permission matrix.

The system must support assigning multiple permissions to roles and assigning roles to users where required.

Administrative roles must remain independent of subscription plans.

## 7. Subscription & Entitlements Architecture

Subscription management must remain independent of authentication and role management.

A user's subscription determines access to subscription-based product features, not administrative privileges.

### 7.1 Subscription Plans

The platform initially defines three plans:

| Plan | Description |
|---|---|
| Free | Free plan with defined limitations |
| Normal | Paid monthly plan intended to support infrastructure costs |
| Premium | Future premium plan; its features are not currently defined |

The architecture must allow new plans and plan configurations to be introduced without redesigning the authorization system.

### 7.2 Subscription Management

The system should support:

- Assigning subscriptions to users.
- Subscription activation and expiration.
- Subscription status tracking.
- Subscription renewal.
- Subscription cancellation.
- Subscription history.
- Future payment integration.

### 7.3 Entitlements

Entitlements represent the features, capabilities, and limits associated with a subscription plan.

Examples include:

- Access to specific platform features.
- News access limitations.
- Usage quotas.
- Feature availability.
- Processing or consumption limits.

The entitlement system must be configurable and must not rely on hardcoded plan-name checks throughout the application.

### 7.4 Plan and Permission Separation

The following rules are mandatory:

- A subscription plan must never automatically grant administrative permissions.
- Administrative roles must not depend on subscription status.
- Subscription entitlements must be evaluated independently from role permissions.
- A user may have a standard role and any supported subscription plan.
- The system must support future changes to plan features without redesigning RBAC.

The exact differences between Free and Normal limitations have not yet been finalized and must remain configurable until the business rules are defined.

Premium-specific features are outside the initial implementation scope.

## 8. Access Evaluation

The backend must evaluate access based on the user's authentication state, account status, roles, permissions, and subscription entitlements.

The general access evaluation process is:

1. Verify the user's authentication.
2. Check whether the account is active and permitted to access the system.
3. Identify the user's roles.
4. Verify the required permission for the requested operation.
5. Evaluate subscription entitlements when the operation requires a subscription-based feature.
6. Allow or reject the operation.

Not every operation requires a subscription check. Administrative operations must be controlled by permissions rather than subscription plans.

All access checks must be performed on the backend. Frontend visibility or client-side restrictions must never be treated as security enforcement.

## 9. Database Architecture

PostgreSQL will serve as the primary relational database.

Prisma will be used as the ORM.

The database design must support the following conceptual entities:

### 9.1 Identity and Access

- Users.
- Roles.
- Permissions.
- User Roles.
- Role Permissions.
- Sessions or Refresh Tokens, depending on the selected authentication strategy.

### 9.2 Subscription Management

- Subscription Plans.
- User Subscriptions.
- Subscription Entitlements.
- Subscription History.

### 9.3 Business Data

- News.
- News Sources.
- AI Processing Records.
- Newsletters.
- Newsletter Distribution Records.
- Telegram-related records where required.

These are conceptual entities, not a finalized database schema.

Claude Code must design the actual models, relationships, constraints, indexes, and migrations in accordance with the database requirements.

## 10. Inter-Module Communication

Modules must communicate through controlled application-level interfaces.

Rules:

- Avoid direct access to another module's internal implementation.
- Keep business rules within their owning modules.
- Avoid circular dependencies.
- Use explicit interfaces or application services for cross-module operations.
- Keep database transactions consistent when operations involve multiple modules.

For example, the News module must not directly implement subscription permission rules. It should use the appropriate access-control or entitlement mechanism.

## 11. External Service Integration

External services must be integrated through isolated infrastructure components.

Initial integrations include:

### 11.1 AI Providers

Responsible for AI-powered news processing, summarization, classification, and other approved AI operations.

### 11.2 Telegram Bot API

Responsible for communication with Telegram.

### 11.3 n8n

Responsible for external automation workflows and orchestration.

External integrations must not be tightly coupled to core business logic.

## 12. Background Processing

The architecture must support asynchronous operations for tasks that should not block normal API requests.

Potential background tasks include:

- News collection.
- News processing.
- AI summarization.
- Duplicate detection.
- Newsletter preparation and distribution.
- Telegram notifications.
- Scheduled maintenance tasks.

Background processing must support failure handling, retries where appropriate, and execution-status tracking.

The final job-processing technology and implementation details will be determined during technical implementation.

## 13. API and Security Architecture

All backend API endpoints must follow centralized security rules.

Requirements:

- Authentication must be applied to protected endpoints.
- Authorization must be evaluated on the backend.
- Permissions must be checked for administrative and restricted operations.
- Subscription entitlements must be checked for plan-dependent features.
- Request validation must be enforced.
- Sensitive operations must be logged appropriately.
- Rate limiting must be considered for authentication and public endpoints.
- Secrets and credentials must never be hardcoded.
- Access-denied responses must follow the API error contract.

Public endpoints must be explicitly identified rather than assumed to be accessible.

## 14. Scalability & Future Considerations

The architecture must remain extensible for future requirements.

Potential future capabilities include:

- Additional subscription plans.
- Configurable feature entitlements.
- Advanced role and permission management.
- Two-factor authentication.
- Social authentication providers.
- Advanced administrative dashboards and operations.
- Payment gateway integration.
- Audit logging.
- More AI providers.
- Additional news sources.
- More background processing workers.
- Independent service extraction if future scale justifies it.

These capabilities must not be implemented merely because they are mentioned here. They represent architectural considerations for future development.

## 15. Recommended Backend Directory Structure

The following directory structure is a recommended starting point for organizing the backend application.

It reflects the modular monolith, feature-based organization, and separation of concerns described in this document.

```text
backend/
│
├── Docs/
│   ├── CLAUDE.md
│   ├── 00-project-overview.md
│   ├── 01-business-logic.md
│   ├── 02-system-architecture.md
│   ├── 03-technology-stack.md
│   ├── 04-database-design.md
│   ├── 05-api-design.md
│   ├── 06-security-rules.md
│   ├── 07-development-rules.md
│   ├── 08-task-management.md
│   ├── 09-completed-tasks.md
│   ├── 10-execution-history.md
│   └── api-integration-guide.md
│
├── src/
│   │
│   ├── features/
│   │   ├── auth/
│   │   ├── users/
│   │   ├── access-control/
│   │   ├── subscriptions/
│   │   ├── news/
│   │   ├── ai-processing/
│   │   ├── newsletters/
│   │   ├── telegram/
│   │   └── admin/
│   │
│   ├── shared/
│   │   ├── middlewares/
│   │   ├── errors/
│   │   ├── utils/
│   │   ├── constants/
│   │   └── types/
│   │
│   ├── integrations/
│   │   ├── ai/
│   │   ├── telegram/
│   │   ├── n8n/
│   │   └── news-sources/
│   │
│   ├── config/
│   ├── app.ts
│   └── server.ts
│
├── prisma/
│   ├── schema.prisma
│   └── migrations/
│
├── tests/
│
├── Dockerfile
├── package.json
├── tsconfig.json
├── .env.example
├── .gitignore
└── README.md
```

### 15.1 Directory Responsibilities

| Directory | Responsibility |
|---|---|
| `src/features/` | Contains business modules and their application logic |
| `src/features/auth/` | Registration, login, token handling, and session management |
| `src/features/users/` | User accounts and profile management |
| `src/features/access-control/` | Role management, permissions, and authorization rules |
| `src/features/subscriptions/` | Subscription plans, user subscriptions, and entitlements |
| `src/features/news/` | News management and business operations |
| `src/features/ai-processing/` | AI processing workflows |
| `src/features/newsletters/` | Newsletter management and distribution |
| `src/features/telegram/` | Telegram-related business operations |
| `src/features/admin/` | Administrative application operations |
| `src/shared/` | Reusable application-level utilities and shared components |
| `src/integrations/` | Technical communication with external services |
| `src/config/` | Application and infrastructure configuration |
| `prisma/` | Database schema and migration files |
| `tests/` | Automated tests |

### 15.2 Important Module Boundaries

The following module boundaries must be preserved:

- `auth` is responsible for authentication, not general permission management.
- `users` is responsible for user accounts and profiles.
- `access-control` is responsible for roles, permissions, and authorization.
- `subscriptions` is responsible for subscription plans, subscription lifecycle, and entitlements.
- `admin` coordinates administrative use cases but must not bypass access-control rules.
- `features/telegram` handles Telegram-related business operations.
- `integrations/telegram` handles technical communication with the Telegram Bot API.

### 15.3 Directory Structure Guidelines

This directory structure is a recommended reference, not a mandatory implementation constraint.

Claude Code must:

1. Review the complete project documentation before creating the source-code structure.
2. Evaluate whether the proposed organization fits the actual implementation requirements.
3. Preserve the architectural boundaries and responsibilities defined in this document.
4. Introduce additional directories or modules only when technically justified.
5. Avoid unnecessary abstraction and excessive folder nesting.
6. Document significant structural changes and explain their technical reasons.

The final directory structure must remain consistent with the approved architecture.

### 15.4 Repository-Level Infrastructure

The root repository is responsible for coordinating the main application components.

The root-level Docker Compose configuration should be managed outside the backend directory when it coordinates multiple services such as:

- Backend.
- Frontend.
- PostgreSQL.
- Other shared infrastructure services.

The backend retains its own Dockerfile and service-specific configuration.

## 16. Architecture Constraints

The following constraints must be respected:

1. The initial backend must remain a Modular Monolith.
2. Business modules must have clear responsibilities.
3. Authentication, authorization, and subscription management must remain separate concerns.
4. Roles and permissions must not be derived from subscription plans.
5. Subscription features must be managed through an extensible entitlement model.
6. All security-sensitive authorization decisions must be enforced by the backend.
7. Modules must not bypass the defined business and access-control rules.
8. Database design must support future expansion.
9. External integrations must remain isolated from core business logic.
10. The final implementation must follow the approved project documentation.

## 17. Implementation Responsibility

Claude Code is responsible for:

- Translating these architectural principles into the final source-code structure.
- Defining module boundaries and internal components.
- Designing database models and relationships.
- Selecting implementation details consistent with the approved technology stack.
- Implementing authentication and authorization.
- Implementing subscription and entitlement evaluation.
- Writing tests for business rules and access-control scenarios.
- Updating related documentation when architectural decisions change.

Any significant architectural change must be documented in `10-execution-history.md`.

Unspecified business rules must not be invented during implementation. Claude Code must identify them and request clarification when they affect implementation decisions.
