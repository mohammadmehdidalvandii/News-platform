# 07 - Backend Development Rules

## 1. Document Purpose

This document defines the mandatory development standards, coding practices, implementation rules, and workflow requirements for the News-platform backend.

All backend development must follow the rules defined in this document.

These rules are designed to ensure:

- Consistent code quality.
- Maintainable and scalable architecture.
- Secure implementation.
- Clear separation of responsibilities.
- Reliable database and API development.
- Consistent testing and verification.
- Accurate development progress tracking.
- Synchronized technical documentation.

Claude Code must follow these rules throughout the entire development lifecycle.

---

## 2. General Development Principles

The following principles are mandatory:

1. Follow the approved project architecture and business requirements.
2. Prefer simple, maintainable, and readable implementations.
3. Avoid unnecessary abstractions and overengineering.
4. Follow Separation of Concerns.
5. Keep business logic independent of HTTP-specific implementation details.
6. Avoid unnecessary dependencies between modules.
7. Avoid duplicated business logic.
8. Implement features according to their defined responsibilities.
9. Do not introduce unapproved technologies or dependencies.
10. Do not implement functionality outside the approved development scope without authorization.
11. Never make assumptions about undefined business rules.
12. Keep the implementation consistent with the project documentation.
13. Prioritize correctness, security, and maintainability over implementation speed.

---

## 3. TypeScript Development Standards

All backend application code must follow strict TypeScript standards.

Mandatory rules:

1. Enable and maintain strict TypeScript configuration.
2. Avoid using `any` unless technically unavoidable and explicitly justified.
3. Prefer explicit and meaningful types.
4. Use type inference when it improves readability without reducing clarity.
5. Avoid unnecessary type assertions.
6. Use proper type narrowing and validation.
7. Define reusable types and interfaces where appropriate.
8. Avoid duplicating type definitions across modules.
9. Keep application types separate from database-generated types when necessary.
10. Handle nullable and optional values explicitly.
11. Avoid unsafe type conversions.
12. Ensure TypeScript compilation succeeds before completing a task.

---

## 4. Project Architecture Rules

The backend must follow the approved Modular Monolith architecture.

Mandatory rules:

1. Organize application functionality around independent feature modules.
2. Follow the approved Feature-Based and Layered Architecture.
3. Keep module responsibilities clearly defined.
4. Avoid circular dependencies between modules.
5. Avoid direct access to another module's internal implementation.
6. Communicate between modules through clearly defined interfaces or service boundaries.
7. Keep shared utilities independent of business-specific functionality.
8. Do not place business logic inside application entry points.
9. Keep configuration separate from application business logic.
10. Do not introduce microservices without explicit architectural approval.

The recommended architecture is a development guideline. Claude Code may adjust internal implementation details when a technically justified improvement is necessary, provided that the approved architectural principles and module boundaries remain intact.

Any significant architectural deviation must be documented and justified.

---

## 5. Application Layer Responsibilities

The application must maintain clear separation between its layers.

### 5.1 Routes

Routes are responsible for:

- Defining API endpoints.
- Connecting endpoints to the appropriate controllers.
- Applying required middleware.
- Defining route-level authentication and authorization requirements.

Routes must not contain business logic.

### 5.2 Controllers

Controllers are responsible for:

- Receiving HTTP requests.
- Extracting validated request data.
- Calling the appropriate application services.
- Returning standardized HTTP responses.
- Passing errors to the centralized error-handling mechanism.

Controllers must not contain database queries or complex business logic.

### 5.3 Services

Services are responsible for:

- Implementing business rules.
- Coordinating application operations.
- Managing business workflows.
- Calling repositories or other module services.
- Enforcing business-level constraints.

Business logic must primarily reside in the service layer.

### 5.4 Repositories and Data Access

Repositories or equivalent data-access components are responsible for:

- Database operations.
- Prisma queries.
- Data retrieval and persistence.
- Encapsulating complex database access patterns.

A repository is not mandatory for every simple database operation. Avoid introducing unnecessary abstractions.

### 5.5 Middlewares

Middlewares are responsible for cross-cutting HTTP concerns, including:

- Authentication.
- Authorization.
- Request validation integration.
- Rate limiting.
- Request identification.
- Other approved request-processing responsibilities.

Middleware must not become a replacement for business services.

---

## 6. Modular Development Rules

Each feature module must maintain a clearly defined responsibility.

Mandatory rules:

1. Keep module-specific business logic inside its corresponding feature.
2. Avoid placing feature-specific code inside shared directories.
3. Keep shared components generic and reusable.
4. Avoid importing internal implementation details from other modules.
5. Define clear boundaries for cross-module communication.
6. Prevent circular dependencies.
7. Avoid duplicating functionality between modules.
8. Do not create unnecessary modules for trivial functionality.
9. Keep integrations separate from business feature implementations.

The distinction between business features and technical integrations must remain clear.

For example:

- `features/telegram` handles Telegram-related business logic.
- `integrations/telegram` handles communication with the Telegram Bot API.

---

## 7. Naming Conventions

All code must follow consistent naming conventions.

General rules:

- Use descriptive and meaningful names.
- Avoid unclear abbreviations.
- Use consistent naming across modules.
- Follow the established project conventions.

Recommended conventions:

| Element | Convention |
|---|---|
| Variables | camelCase |
| Functions | camelCase |
| Classes | PascalCase |
| Interfaces and Types | PascalCase |
| Constants | UPPER_SNAKE_CASE when appropriate |
| Files | Follow the established module convention |
| Database models | Follow Prisma naming conventions |
| API endpoints | kebab-case |

Names must clearly describe their responsibilities.

Avoid generic names such as `data`, `item`, or `handler` when a more meaningful name is available.

---

## 8. Code Reusability and Abstraction

Code reuse must improve maintainability without introducing unnecessary complexity.

Mandatory rules:

1. Reuse existing utilities and shared components when appropriate.
2. Avoid duplicating established business logic.
3. Extract reusable functionality when there is a clear benefit.
4. Avoid creating abstractions for hypothetical future requirements.
5. Do not introduce unnecessary base classes or generic frameworks.
6. Keep abstractions focused on actual responsibilities.
7. Prefer composition over unnecessary inheritance.
8. Avoid tightly coupling unrelated modules.

Do not sacrifice code readability merely to reduce the number of lines.

---

## 9. Error Handling Rules

The backend must use a centralized and consistent error-handling strategy.

Mandatory rules:

1. Use a consistent application error structure.
2. Separate business errors from unexpected system errors.
3. Use appropriate HTTP status codes.
4. Never expose internal stack traces in production responses.
5. Never expose passwords, tokens, secrets, or sensitive database information.
6. Handle asynchronous errors correctly.
7. Pass unhandled errors to the centralized error handler.
8. Log unexpected errors with sufficient diagnostic information.
9. Keep error messages clear and appropriate for API consumers.
10. Avoid silently ignoring errors.

Errors must follow the response contract defined in `05-api-design.md`.

---

## 10. Input Validation Rules

All external input must be validated before being used by application logic.

Mandatory rules:

1. Use Zod for request validation.
2. Validate request bodies, query parameters, and route parameters.
3. Reject invalid input with appropriate validation errors.
4. Do not trust client-provided values.
5. Validate data types, formats, lengths, and allowed values.
6. Validate uploaded or externally supplied data according to its requirements.
7. Avoid duplicating validation logic unnecessarily.
8. Keep request validation consistent with API contracts.

Validation must happen before business operations are executed.

---

## 11. Database Development Rules

All database development must follow `04-database-design.md`.

Mandatory rules:

1. Use Prisma as the approved ORM.
2. Use PostgreSQL as the primary relational database.
3. Follow the approved database models and relationships.
4. Maintain foreign-key relationships and referential integrity.
5. Define appropriate unique constraints and indexes.
6. Avoid unnecessary database queries.
7. Prevent N+1 query problems where applicable.
8. Use transactions for operations that must succeed or fail together.
9. Handle concurrent operations safely.
10. Avoid destructive database changes without explicit review.
11. Never modify production data directly during development.
12. Use Prisma migrations for schema changes.
13. Never edit an already-applied migration to change its historical behavior.
14. Keep database seeds consistent with the approved application requirements.
15. Do not bypass database constraints through application-level assumptions.

### 11.1 Important Business Data Rules

The following rules must always be respected:

- Every registered user must receive the default USER role and a permanent FREE subscription.
- Administrative roles must remain independent of subscription plans.
- Admin and Super Admin accounts must also have permanent FREE subscriptions.
- Subscription entitlements must remain separate from RBAC permissions.
- AI processing results must follow the shared-processing model.
- Newsletter distribution must not be restricted by subscription plan.
- Payment success must be verified on the server.
- Failed payments must never activate subscriptions.
- Payment processing must be idempotent.
- Historical subscription, order, and payment records must be preserved.

Never change these rules without updating the relevant business and database documentation and obtaining approval.

---

## 12. API Development Standards

All API development must follow `05-api-design.md`.

Mandatory rules:

1. Follow REST API conventions.
2. Use the approved `/api/v1` prefix.
3. Use consistent endpoint naming.
4. Use appropriate HTTP methods and status codes.
5. Follow the standardized success and error response structures.
6. Validate all incoming requests.
7. Apply authentication and authorization where required.
8. Implement pagination, filtering, and sorting consistently.
9. Avoid exposing internal database structures directly.
10. Do not trust client-provided authorization or subscription information.
11. Keep controllers focused on HTTP responsibilities.
12. Keep business logic inside services.

### 12.1 API Integration Documentation

The `api-integration-guide.md` file is the primary integration reference for frontend developers.

Whenever an endpoint is created, modified, or removed, Claude Code must update the corresponding documentation.

Each endpoint entry must include, where applicable:

- HTTP method.
- Endpoint URL.
- Purpose and description.
- Authentication requirements.
- Required roles and permissions.
- Subscription entitlement requirements, if applicable.
- Path parameters.
- Query parameters.
- Request body.
- Successful response structure.
- Possible error responses.
- HTTP status codes.
- Validation rules.
- Important integration notes.

The documentation must accurately reflect the implemented API behavior.

Do not document an endpoint as available before its implementation and verification are complete.

---

## 13. Authentication and Authorization Rules

Authentication and authorization must follow `06-security-rules.md`.

Mandatory rules:

1. Use the approved authentication architecture.
2. Hash passwords using Argon2id.
3. Use short-lived JWT access tokens.
4. Use secure opaque refresh tokens.
5. Store refresh token hashes rather than raw refresh tokens.
6. Implement refresh token rotation and revocation.
7. Validate user account status during protected operations.
8. Enforce role-based permissions on the backend.
9. Keep roles and permissions separate from subscription entitlements.
10. Never rely on frontend authorization checks as the security boundary.
11. Protect administrative endpoints with the appropriate permissions.
12. Never grant administrative roles through public registration.

Every protected operation must enforce its required authorization rules on the server.

---

## 14. Subscription and Entitlement Rules

Subscription logic must follow `01-business-logic.md`, `02-system-architecture.md`, and `04-database-design.md`.

Mandatory rules:

1. Keep subscription plans separate from roles and permissions.
2. Keep subscription status separate from user account status.
3. Evaluate subscription entitlements on the backend.
4. Do not hardcode plan-specific permissions throughout the application.
5. Use a centralized and consistent entitlement evaluation mechanism.
6. Preserve subscription history.
7. Respect subscription start and expiration dates.
8. Never activate a paid subscription without verified payment success.
9. Do not assume that the NORMAL plan automatically removes all FREE restrictions.
10. Do not implement undefined PREMIUM functionality.
11. Do not invent subscription limits or pricing rules.

Any undefined subscription behavior must remain unimplemented until its business requirements are approved.

---

## 15. External Integration Rules

External integrations must follow clear security and responsibility boundaries.

Mandatory rules:

1. Keep external API communication inside the appropriate integration components.
2. Never expose provider credentials to frontend clients.
3. Store secrets in environment variables or approved secret-management systems.
4. Validate external responses before using them.
5. Handle network failures and provider errors appropriately.
6. Use timeouts for external requests.
7. Avoid exposing provider-specific errors directly to API consumers.
8. Keep integration logic independent from unrelated business modules.
9. Document important external service dependencies.
10. Avoid unnecessary coupling to a specific external provider.

### 15.1 Telegram Integration

- Keep Telegram business logic inside the Telegram feature module.
- Keep Bot API communication inside the Telegram integration layer.
- Verify incoming webhook requests.
- Protect bot tokens and credentials.
- Handle Telegram delivery failures appropriately.

### 15.2 n8n Integration

- Treat n8n as an external automation system.
- Secure communication between the backend and n8n.
- Authenticate incoming automation webhooks.
- Validate incoming webhook payloads.
- Do not expose internal administrative operations through unauthenticated webhooks.

### 15.3 AI Integration

- Keep AI provider communication inside the AI integration layer.
- Protect API keys.
- Validate provider responses.
- Handle timeouts, failures, and invalid outputs.
- Keep AI provider-specific implementation separate from shared business processing logic.

---

## 16. Background Processing Rules

Phase 1 must not introduce Redis or BullMQ.

Mandatory rules:

1. Do not install or configure Redis or BullMQ without explicit approval.
2. Do not assume that background processing requires a message broker.
3. Keep processing logic independent from its execution mechanism.
4. Avoid blocking HTTP requests with unnecessarily long-running operations.
5. Handle failures and retries according to the approved processing requirements.
6. Ensure that repeated execution does not create duplicate business results.
7. Preserve idempotency where required.
8. Keep future migration to a dedicated job-processing system possible.

Any future introduction of Redis, BullMQ, or another job-processing technology requires architectural review.

---

## 17. Logging and Monitoring Rules

The backend must provide useful operational visibility without exposing sensitive information.

Mandatory rules:

1. Use a consistent logging strategy.
2. Record important application errors.
3. Include request identifiers where appropriate.
4. Record important administrative operations.
5. Log relevant external integration failures.
6. Avoid logging passwords, access tokens, refresh tokens, API keys, and other secrets.
7. Avoid unnecessarily logging sensitive personal information.
8. Use appropriate log levels.
9. Keep production logging suitable for operational troubleshooting.
10. Separate operational logs from business audit records.

---

## 18. Testing Standards

Every implementation must be verified through appropriate testing.

### 18.1 Unit Testing

Unit tests should cover:

- Business logic.
- Service behavior.
- Validation rules.
- Permission evaluation.
- Subscription entitlement evaluation.
- Error handling.
- Important utility functions.

### 18.2 Integration Testing

Integration tests should cover:

- Database interactions.
- Module interactions.
- Authentication flows.
- Authorization enforcement.
- Subscription workflows.
- Payment-related operations.
- External integration boundaries where practical.

### 18.3 API Testing

API tests should verify:

- Successful requests.
- Invalid requests.
- Authentication failures.
- Authorization failures.
- Expected HTTP status codes.
- Response structures.
- Business rule enforcement.

### 18.4 Testing Rules

1. Write tests for important business behavior.
2. Test critical security boundaries.
3. Test failure scenarios, not only successful scenarios.
4. Do not remove or weaken existing tests merely to make the test suite pass.
5. Fix implementation problems rather than hiding failures.
6. Run relevant tests after modifying existing functionality.
7. Run the required quality checks before marking work as completed.
8. Report tests that could not be executed.

A task must not be considered fully verified when its required tests have not been executed successfully.

---

## 19. Code Quality and Formatting

Maintain consistent code quality throughout the project.

Mandatory rules:

1. Follow the approved ESLint configuration.
2. Follow the approved Prettier configuration.
3. Keep code formatting consistent.
4. Remove unused imports and variables.
5. Avoid unnecessary code duplication.
6. Avoid dead code.
7. Avoid unnecessary comments that simply repeat the code.
8. Write meaningful comments for complex or non-obvious behavior.
9. Keep functions focused and reasonably sized.
10. Ensure the project builds successfully.
11. Resolve relevant lint and TypeScript errors before completing a task.

Do not modify project-wide quality configurations without a valid technical reason and appropriate review.

---

## 20. Dependency Management Rules

All dependencies must be introduced carefully.

Mandatory rules:

1. Prefer already approved dependencies.
2. Do not install unnecessary packages.
3. Do not introduce an unapproved dependency without obtaining approval.
4. Verify package compatibility before installation.
5. Prefer stable and maintained releases.
6. Review security advisories when appropriate.
7. Avoid installing multiple libraries for the same responsibility.
8. Keep `package.json` and the lockfile consistent.
9. Review breaking changes before upgrading dependencies.
10. Document important dependency changes when they affect architecture or development decisions.

Do not replace an approved technology without explicit architectural approval.

---

## 21. Environment and Configuration Rules

The application must maintain a clear separation between configuration and source code.

Mandatory rules:

1. Use environment variables for environment-specific configuration.
2. Maintain an accurate `.env.example` file.
3. Never commit actual secrets.
4. Validate required environment variables during application startup.
5. Avoid hardcoding database credentials, API keys, or tokens.
6. Separate development and production configuration.
7. Use secure production defaults.
8. Keep configuration centralized and consistent.

---

## 22. Git and Commit Standards

Git changes must remain understandable and traceable.

Mandatory rules:

1. Follow the existing repository Git workflow.
2. Use meaningful commit messages.
3. Keep commits focused on related changes.
4. Avoid committing generated files unless explicitly required.
5. Never commit secrets or local environment files.
6. Do not overwrite unrelated user changes.
7. Review the working tree before modifying or committing files.
8. Do not create commits unless requested or authorized by the active task instructions.
9. Keep implementation changes consistent with their corresponding task.

---

## 23. Documentation Maintenance Rules

Documentation is part of the implementation, not an optional final activity.

Claude Code must maintain consistency between implementation and documentation.

### 23.1 General Documentation Rules

1. Read relevant documentation before starting a task.
2. Update documentation when implementation changes its behavior.
3. Do not leave outdated technical instructions.
4. Keep examples consistent with actual implementation.
5. Document important architectural deviations.
6. Do not document unimplemented functionality as available.
7. Avoid duplicating the same detailed information across multiple documents.

### 23.2 Document Responsibilities

| Document | Responsibility |
|---|---|
| `CLAUDE.md` | Main instructions and context-loading order |
| `00-project-overview.md` | Project purpose and backend scope |
| `01-business-logic.md` | Business rules and workflows |
| `02-system-architecture.md` | Architecture and module boundaries |
| `03-technology-stack.md` | Approved technologies and dependencies |
| `04-database-design.md` | Database models and relationships |
| `05-api-design.md` | API conventions and contracts |
| `06-security-rules.md` | Security requirements |
| `07-development-rules.md` | Development and implementation standards |
| `08-task-management.md` | Development roadmap and current task status |
| `09-completed-tasks.md` | Permanent record of completed work |
| `10-execution-history.md` | Technical decisions and execution history |
| `api-integration-guide.md` | Frontend API integration reference |

---

## 24. Task Management and Development Workflow

This section defines the mandatory development workflow.

Claude Code must follow the task structure and tracking requirements defined in `08-task-management.md` and `09-completed-tasks.md`.

These documents are the official sources of truth for development progress.

### 24.1 Task Hierarchy

The development roadmap follows this hierarchy:

- **Phase:** A major stage of backend development.
- **Section:** A specific area of implementation within a phase.
- **Task:** An individual implementation, configuration, or verification activity.

Structure:

```text
Phase
 └── Section
      └── Task
```

Development must follow the approved phase and section order.

Sections may run in parallel only when their dependencies explicitly allow it.

### 24.2 Task Management Rules

The following rules are mandatory:

1. Read `08-task-management.md` before starting development.
2. Identify the current phase, section, and task.
3. Read all relevant project documentation before implementation.
4. Follow the approved roadmap and task order.
5. Do not skip required tasks or sections.
6. Do not start dependent tasks before their prerequisites are completed.
7. Keep the task checklist accurate throughout development.
8. Do not mark a task as completed merely because code has been written.
9. Verify implementation against its acceptance criteria.
10. Run the required tests and quality checks.
11. Mark tasks as completed only after successful verification.
12. Keep incomplete or blocked tasks unchecked.
13. Record completed sections in `09-completed-tasks.md`.
14. Record completed phases only after all their required sections are completed.
15. Update the roadmap when an approved change modifies the development plan.
16. Never silently remove or change approved tasks.
17. Report blockers and unresolved issues clearly.

### 24.3 Section Completion Workflow

A section can be marked as completed only after all its required tasks have been implemented and verified.

The mandatory workflow is:

1. Review all tasks inside the section.
2. Implement the required functionality.
3. Verify that implementation satisfies the acceptance criteria.
4. Run relevant unit, integration, or API tests.
5. Run applicable lint and TypeScript checks.
6. Verify that the project builds successfully when applicable.
7. Review security and architectural requirements relevant to the section.
8. Update related technical documentation.
9. Mark all successfully completed tasks as `[x]` in `08-task-management.md`.
10. Add a separate completion record to `09-completed-tasks.md`.
11. Report the section completion and verification results.

Do not mark a section as completed if any required task remains incomplete or unverified.

### 24.4 Phase Completion Workflow

A phase can be recorded as completed only after all its required sections have been completed and verified.

Before completing a phase:

1. Verify the completion status of every section.
2. Review all phase completion criteria.
3. Confirm that required tests and quality checks have passed.
4. Confirm that related documentation is updated.
5. Check for unresolved blockers.
6. Record the completed phase in `09-completed-tasks.md`.
7. Provide a Phase Completion Report.

A phase must not be marked as completed when required functionality, verification, or documentation remains unfinished.

### 24.5 Incomplete and Blocked Work

If a task cannot be completed:

- Keep its checkbox unchecked.
- Do not create a Completed record for it.
- Explain what remains unfinished.
- Record the blocker or failure in the appropriate task documentation.
- Report any required decision or dependency.

If implementation is partially complete, the task must remain incomplete.

If tests fail, the task must remain incomplete until the failure is resolved or the task is formally redefined and approved.

### 24.6 Approved Roadmap Changes

The roadmap must not be modified arbitrarily.

If implementation reveals a necessary change:

1. Explain why the change is required.
2. Describe its technical or business impact.
3. Identify affected phases, sections, and tasks.
4. Obtain approval before changing the approved roadmap.
5. Update `08-task-management.md` after approval.
6. Preserve completed-task history.
7. Record significant architectural or technical decisions in `10-execution-history.md`.

### 24.7 Phase and Section Completion Reports

After completing each section, Claude Code must provide a concise report containing:

- Completed section.
- Summary of implemented work.
- Important files created or modified.
- Tests and verification performed.
- Test results.
- Documentation updated.
- Remaining issues, if any.

After completing a phase, Claude Code must provide a Phase Completion Report containing:

- Phase name and objective.
- Completed sections.
- Summary of major implementation work.
- Important files created or modified.
- Tests and verification results.
- Documentation updates.
- Remaining limitations or known issues.
- Confirmation that all phase completion criteria have been satisfied.

Never claim that a phase is complete if its required criteria have not been met.

---

## 25. Completed Tasks Documentation Rules

`09-completed-tasks.md` is the permanent historical record of completed development work.

### 25.1 Mandatory Rules

1. Record only fully completed and verified sections.
2. Record each completed section separately.
3. Record a phase only after all its required sections are completed.
4. Include a clear description of the work performed.
5. Include relevant implementation and verification details.
6. Every recorded entry must have the status `Completed`.
7. Never record incomplete, partially implemented, or unverified work as completed.
8. Never delete existing completed-task records.
9. Never overwrite or clear historical entries.
10. Append new records to the end of the document.
11. Preserve the established entry structure.
12. Do not use this document as a replacement for the active development roadmap.

### 25.2 Required Section Record Information

Each completed section record must contain:

- Phase name.
- Section name.
- Description of completed work.
- Important files created or modified, when relevant.
- Verification and test results.
- Documentation updates, when relevant.
- Status: `Completed`.

### 25.3 Historical Record Integrity

Existing completed records must remain unchanged.

If an existing record is discovered to contain an error, do not silently rewrite its history. Record the correction transparently through an approved amendment or a new explanatory entry.

---

## 26. Execution History Rules

`10-execution-history.md` maintains the history of significant technical decisions and implementation changes.

Use this document for:

- Architectural decisions.
- Important technology decisions.
- Approved deviations from the architecture.
- Database design changes.
- Security-related decisions.
- Significant integration decisions.
- Important technical trade-offs.
- Reasons for choosing or rejecting technical approaches.

Do not use it as a duplicate of `09-completed-tasks.md`.

Completed-task records describe **what was completed**.

Execution-history records explain **what technical decisions were made and why**.

---

## 27. Claude Code Development Workflow

Claude Code must follow this workflow for every development task.

### Step 1 - Context Review

- Read `CLAUDE.md`.
- Read the relevant project documentation.
- Read `08-task-management.md`.
- Identify the current phase, section, and task.

### Step 2 - Existing Implementation Inspection

- Inspect the relevant source files.
- Understand existing module responsibilities.
- Review related implementations and dependencies.
- Identify possible architectural or compatibility issues.

### Step 3 - Implementation Planning

- Understand the task requirements.
- Identify affected modules and layers.
- Identify database or API changes.
- Define the verification approach.
- Identify unresolved requirements before implementation.

### Step 4 - Implementation

- Follow the approved architecture.
- Follow TypeScript and coding standards.
- Respect business rules and security requirements.
- Avoid unnecessary dependencies and abstractions.

### Step 5 - Verification

- Run relevant tests.
- Run lint checks.
- Run TypeScript checks.
- Verify database migrations when applicable.
- Verify API behavior when applicable.
- Review the final changes.

### Step 6 - Documentation Updates

- Update affected technical documentation.
- Update `api-integration-guide.md` when API contracts change.
- Update `08-task-management.md` according to actual progress.
- Record completed sections in `09-completed-tasks.md`.
- Record significant technical decisions in `10-execution-history.md`.

### Step 7 - Final Report

Provide a clear report describing:

- What was implemented.
- Which files were affected.
- Which tests were executed.
- Whether verification passed.
- Which documentation files were updated.
- Whether the task, section, or phase can be marked as completed.
- Any remaining issues or blockers.

---

## 28. Prohibited Development Practices

The following practices are strictly prohibited:

1. Implementing features without reviewing relevant project documentation.
2. Changing approved business rules without authorization.
3. Introducing unapproved technologies or dependencies.
4. Bypassing authentication or authorization requirements.
5. Trusting frontend-provided permissions or subscription information.
6. Storing secrets in source code.
7. Ignoring database relationships and constraints.
8. Marking unverified tasks as completed.
9. Recording incomplete work in the completed-task history.
10. Deleting or rewriting historical completed-task records.
11. Silently changing the approved development roadmap.
12. Implementing undefined PREMIUM functionality.
13. Introducing Redis or BullMQ into Phase 1 without approval.
14. Documenting API behavior that does not match the implementation.
15. Hiding failed tests or unresolved implementation problems.
16. Claiming successful verification without executing the relevant checks.

---

## 29. Final Development Requirements

Every backend implementation must satisfy the following requirements:

- Follow the approved project architecture.
- Respect business logic and database constraints.
- Maintain TypeScript code quality.
- Follow API and security standards.
- Use appropriate validation and error handling.
- Include relevant tests and verification.
- Maintain accurate technical documentation.
- Keep task tracking synchronized with actual progress.
- Preserve the integrity of completed-task history.
- Report implementation results transparently.

**Final Rule:**

Claude Code is responsible not only for implementing backend functionality but also for verifying the implementation, maintaining project documentation, and accurately tracking development progress.

No task, section, or phase may be marked as completed without satisfying its defined acceptance criteria and required verification.