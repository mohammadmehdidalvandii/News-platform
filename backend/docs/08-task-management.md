# 08 - Backend Development Tasks

## 1. Document Purpose

This document defines the complete backend development roadmap for the News-platform project.

Backend development is divided into multiple phases. Each phase contains independent sections, and each section contains specific implementation and verification tasks.

The roadmap defines the required development order, implementation scope, dependencies, and completion criteria.

This document is the primary source of truth for tracking planned and active backend development tasks.

All development activities must follow the approved roadmap unless an authorized change is made.

---

## 2. Development Structure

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

### 2.1 Development Order

1. Development must follow the defined phase order.
2. Required sections within a phase must be completed and verified before moving to dependent sections.
3. Sections may be executed in parallel only when their dependencies explicitly allow it.
4. A phase must not be marked as completed until all its required sections and completion criteria are satisfied.
5. Future phases must not be implemented prematurely unless an approved dependency or roadmap change requires it.

### 2.2 Roadmap Flexibility

This roadmap represents the initial approved development plan.

It may be updated as the project evolves.

However:

- New phases or sections must be approved before being added.
- Existing phases must not be silently removed or reordered.
- Scope changes must be reviewed before implementation.
- Completed work must remain preserved in `09-completed-tasks.md`.
- Significant architectural changes must also be recorded in `10-execution-history.md`.

The roadmap must remain consistent with the project overview, business logic, architecture, technology stack, database design, API design, and security documentation.

---

## 3. Task Completion and Tracking Rules

The following rules are mandatory:

1. Read this document before starting development.
2. Read all relevant technical documentation before implementing a task.
3. Follow the approved phase and section order.
4. Do not skip required tasks.
5. Complete and verify all required tasks within a section before marking that section as completed.
6. Mark a task as `[x]` only after its implementation and required verification are successful.
7. After completing each section, record it separately in `09-completed-tasks.md`.
8. After completing all sections of a phase, record the completed phase in `09-completed-tasks.md`.
9. Every completed record must include a description of the work performed.
10. Include relevant files, tests, and verification results in completion records.
11. Every record in `09-completed-tasks.md` must have the status `Completed`.
12. Never record incomplete, partially implemented, or unverified work as completed.
13. Keep this document focused on planned and active work.
14. Keep detailed completion history in `09-completed-tasks.md`.
15. Keep significant technical decisions in `10-execution-history.md`.
16. Update this document when an approved change modifies the development roadmap.
17. Report blockers, failed tests, and unresolved requirements accurately.

### 3.1 Section Completion

A section can be completed only when:

- All required tasks are completed.
- All relevant acceptance criteria are satisfied.
- Required tests have passed.
- Relevant technical documentation has been updated.
- No unresolved blocker prevents the section from functioning correctly.

### 3.2 Phase Completion

A phase can be completed only when:

- All required sections are completed.
- All phase completion criteria are satisfied.
- Required verification has been performed.
- Relevant documentation is synchronized with the implementation.
- No unresolved blocker prevents phase completion.

### 3.3 Incomplete Work

If a task is partially implemented or verification fails:

- Keep its checkbox unchecked.
- Do not record it as completed.
- Describe the remaining work or failure.
- Report the issue before proceeding to dependent tasks.

---

# 4. Phase 0 - Project Inspection and Environment Setup

## Objective

Inspect the existing backend project, verify the development environment, review approved technologies, and prepare the project for implementation.

No major business functionality should be implemented during this phase.

### Section 0.1 - Existing Project Inspection

- [ ] Inspect the complete backend directory structure.
- [ ] Review existing source files and project configuration.
- [ ] Inspect `package.json` and existing dependencies.
- [ ] Inspect the existing TypeScript configuration.
- [ ] Inspect the existing Express configuration, if available.
- [ ] Inspect existing Prisma configuration and database schema, if available.
- [ ] Inspect existing Docker and environment configuration.
- [ ] Inspect existing ESLint and Prettier configurations.
- [ ] Identify existing reusable components and utilities.
- [ ] Identify missing, duplicated, or unnecessary files and dependencies.
- [ ] Compare the existing project structure with `02-system-architecture.md`.

### Section 0.2 - Technology and Dependency Verification

- [ ] Verify the installed Node.js version.
- [ ] Verify the installed npm version.
- [ ] Compare installed technologies with `03-technology-stack.md`.
- [ ] Verify installed dependency versions.
- [ ] Check compatibility between Node.js, TypeScript, Express, Prisma, and PostgreSQL.
- [ ] Check the latest stable versions of approved technologies.
- [ ] Identify missing approved dependencies.
- [ ] Identify incompatible or unnecessary dependencies.
- [ ] Obtain approval before introducing unapproved dependencies.
- [ ] Install missing approved dependencies using compatible stable versions.
- [ ] Update outdated dependencies only after reviewing compatibility and breaking changes.
- [ ] Verify `package.json` and the lockfile consistency.

### Section 0.3 - Environment and Project Preparation

- [ ] Prepare the backend directory structure according to `02-system-architecture.md`.
- [ ] Prepare the application entry points.
- [ ] Prepare the configuration directory.
- [ ] Prepare the environment variable template.
- [ ] Prepare the global error-handling foundation.
- [ ] Prepare the project quality and formatting configuration.
- [ ] Remove unnecessary starter files and unused dependencies when safe.
- [ ] Verify that the project starts successfully.
- [ ] Verify that TypeScript compilation works.
- [ ] Verify that the production build completes successfully.

### Phase 0 Completion Criteria

- Existing backend project structure has been inspected.
- Approved technologies and dependencies have been verified.
- Required dependencies have been installed.
- Project configuration is consistent with the approved stack.
- Required environment templates are prepared.
- The backend development environment is ready.
- Development startup and production build work successfully.

---

# 5. Phase 1 - Core Backend Foundation

## Objective

Implement the fundamental backend infrastructure required by all application modules.

This phase establishes the application foundation, configuration management, database connectivity, common middleware, error handling, and basic API infrastructure.

Business-specific features must not be implemented prematurely.

### Section 1.1 - Application Bootstrap

- [ ] Implement the main Express application configuration.
- [ ] Implement the backend server entry point.
- [ ] Configure application startup and shutdown.
- [ ] Configure the approved API base path `/api/v1`.
- [ ] Configure JSON request parsing.
- [ ] Configure required HTTP request parsing and middleware.
- [ ] Separate application configuration from server startup.
- [ ] Implement a basic health-check endpoint.
- [ ] Verify application startup and shutdown behavior.

### Section 1.2 - Environment Configuration

- [ ] Implement centralized environment variable management.
- [ ] Define required environment variables.
- [ ] Implement environment variable validation.
- [ ] Separate development and production configuration.
- [ ] Configure database connection variables.
- [ ] Configure authentication-related environment variables.
- [ ] Configure external integration placeholders.
- [ ] Ensure sensitive values are not hardcoded.
- [ ] Update `.env.example`.
- [ ] Verify application behavior when required environment variables are missing.

### Section 1.3 - Database Connectivity Foundation

- [ ] Configure Prisma according to the approved technology stack.
- [ ] Configure the PostgreSQL database connection.
- [ ] Implement a reusable database client.
- [ ] Configure database connection lifecycle management.
- [ ] Implement appropriate database connection error handling.
- [ ] Verify successful database connectivity.
- [ ] Verify graceful handling of database connection failures.

### Section 1.4 - Shared Backend Infrastructure

- [ ] Implement the shared error-handling foundation.
- [ ] Implement the standard application error structure.
- [ ] Implement the centralized Express error handler.
- [ ] Implement not-found handling.
- [ ] Implement request identification.
- [ ] Configure approved logging infrastructure.
- [ ] Implement common response utilities where appropriate.
- [ ] Implement shared middleware organization.
- [ ] Avoid placing business-specific logic inside shared infrastructure.

### Section 1.5 - API Foundation

- [ ] Implement the API versioning structure.
- [ ] Implement the standardized success response structure.
- [ ] Implement the standardized error response structure.
- [ ] Configure initial request validation infrastructure using Zod.
- [ ] Configure CORS according to the approved security requirements.
- [ ] Configure Helmet.
- [ ] Prepare the API routing structure.
- [ ] Implement the initial health-check API documentation.
- [ ] Verify standardized success and error responses.

### Section 1.6 - Docker Development Foundation

- [ ] Prepare the backend Dockerfile.
- [ ] Verify the backend Docker build.
- [ ] Configure the backend service for the root Docker Compose environment.
- [ ] Verify backend environment variable injection.
- [ ] Verify backend connectivity to the PostgreSQL service through Docker networking.
- [ ] Verify persistent database storage configuration.
- [ ] Document the required backend startup procedure.

### Phase 1 Completion Criteria

- Express application starts successfully.
- Environment configuration is centralized and validated.
- Prisma connects successfully to PostgreSQL.
- Shared error handling and logging are operational.
- API versioning and standard response structures are implemented.
- Required security middleware is configured.
- Backend Docker image builds successfully.
- Backend and PostgreSQL communicate successfully in the development environment.

---

# 6. Phase 2 - Database Implementation

## Objective

Implement the approved relational database design using PostgreSQL and Prisma.

All database models, relationships, constraints, indexes, and initial records must follow `04-database-design.md`.

This phase establishes the persistent data foundation required by subsequent application features.

### Section 2.1 - Database Schema Implementation

- [ ] Review all database entities defined in `04-database-design.md`.
- [ ] Implement the User model.
- [ ] Implement authentication and session-related models.
- [ ] Implement refresh token and token verification models.
- [ ] Implement roles and permissions models.
- [ ] Implement subscription plan models.
- [ ] Implement subscription entitlement models.
- [ ] Implement user subscription models.
- [ ] Implement order models.
- [ ] Implement payment models.
- [ ] Implement news source and article models.
- [ ] Implement news category and tag models.
- [ ] Implement AI processing models.
- [ ] Implement newsletter models.
- [ ] Implement newsletter delivery models.
- [ ] Implement Telegram integration models.
- [ ] Implement audit and administrative history models.
- [ ] Review model naming and field consistency.

### Section 2.2 - Database Relationships and Constraints

- [ ] Implement required foreign-key relationships.
- [ ] Implement one-to-many relationships.
- [ ] Implement many-to-many relationships.
- [ ] Implement appropriate junction tables.
- [ ] Implement required unique constraints.
- [ ] Implement appropriate nullable and optional fields.
- [ ] Implement referential integrity rules.
- [ ] Define appropriate deletion and update behavior.
- [ ] Verify subscription and payment relationships.
- [ ] Verify role and permission relationships.
- [ ] Verify news category and tag relationships.
- [ ] Verify newsletter and Telegram delivery relationships.

### Section 2.3 - Indexing and Data Integrity

- [ ] Review frequently queried database fields.
- [ ] Implement required database indexes.
- [ ] Implement unique indexes where necessary.
- [ ] Verify indexing strategy against expected query patterns.
- [ ] Review timestamp and date field definitions.
- [ ] Review monetary and currency field definitions.
- [ ] Review JSONB usage where applicable.
- [ ] Verify database constraints against business requirements.

### Section 2.4 - Migration Management

- [ ] Create the initial Prisma migration.
- [ ] Verify migration execution against a clean database.
- [ ] Verify migration consistency.
- [ ] Confirm generated Prisma Client is up to date.
- [ ] Verify migration behavior in the development environment.
- [ ] Document the database migration workflow.

### Section 2.5 - Initial Database Seeding

- [ ] Implement initial database seed infrastructure.
- [ ] Seed the approved subscription plans.
- [ ] Seed the initial FREE plan configuration.
- [ ] Seed approved default roles.
- [ ] Seed approved permissions.
- [ ] Seed required role-permission relationships.
- [ ] Ensure seed operations are safe to execute repeatedly where applicable.
- [ ] Verify seeded records and relationships.

### Phase 2 Completion Criteria

- All approved database models are implemented.
- Required relationships and constraints are established.
- Required indexes are implemented.
- Initial migrations execute successfully.
- Prisma Client is generated correctly.
- Initial database seeds are available.
- Database relationships and referential integrity are verified.
- The implemented schema matches the approved database design.

---

# 7. Phase 3 - Authentication and Access Control

## Objective

Implement user identity management, authentication, session management, role-based authorization, and permission enforcement.

Authentication and authorization must follow the security requirements in `06-security-rules.md`.

Roles and permissions must remain independent of subscription entitlements.

### Section 3.1 - User Registration

- [ ] Implement user registration API.
- [ ] Validate registration input.
- [ ] Implement email uniqueness validation.
- [ ] Implement secure password hashing using Argon2id.
- [ ] Create the user account.
- [ ] Assign the default USER role.
- [ ] Create a permanent FREE subscription.
- [ ] Ensure user, role, and subscription creation are atomic.
- [ ] Prevent public registration from assigning administrative roles.
- [ ] Test successful and unsuccessful registration scenarios.

### Section 3.2 - Authentication

- [ ] Implement login API.
- [ ] Verify user credentials securely.
- [ ] Implement short-lived JWT access token generation.
- [ ] Implement access token verification.
- [ ] Implement logout API.
- [ ] Handle invalid credentials consistently.
- [ ] Handle disabled or suspended accounts.
- [ ] Test authentication success and failure scenarios.

### Section 3.3 - Refresh Token and Session Management

- [ ] Implement secure opaque refresh token generation.
- [ ] Store refresh token hashes in the database.
- [ ] Implement refresh token validation.
- [ ] Implement refresh token rotation.
- [ ] Implement refresh token reuse detection.
- [ ] Implement session revocation.
- [ ] Implement logout and session invalidation.
- [ ] Implement appropriate token expiration handling.
- [ ] Verify concurrent refresh behavior.
- [ ] Test refresh token security scenarios.

### Section 3.4 - Email Verification and Password Recovery

- [ ] Implement email verification token generation.
- [ ] Implement email verification flow.
- [ ] Implement email verification token expiration.
- [ ] Implement password reset request API.
- [ ] Implement secure password reset token generation.
- [ ] Implement password reset verification.
- [ ] Implement password reset execution.
- [ ] Invalidate relevant sessions after password reset according to security policy.
- [ ] Protect verification and recovery endpoints with appropriate rate limits.
- [ ] Test expiration, invalid token, and reuse scenarios.

### Section 3.5 - User Management

- [ ] Implement user profile retrieval.
- [ ] Implement user profile update.
- [ ] Implement account status management.
- [ ] Implement administrative user retrieval.
- [ ] Implement user listing and pagination.
- [ ] Implement approved account management operations.
- [ ] Prevent unauthorized modification of protected account fields.
- [ ] Verify user ownership and administrative access rules.

### Section 3.6 - Role and Permission Management

- [ ] Implement role retrieval.
- [ ] Implement permission retrieval.
- [ ] Implement user-role assignment.
- [ ] Implement role-permission assignment.
- [ ] Implement permission evaluation.
- [ ] Implement centralized authorization middleware.
- [ ] Protect administrative endpoints.
- [ ] Implement approved administrative role provisioning.
- [ ] Ensure public registration cannot grant administrative privileges.
- [ ] Verify Admin and Super Admin permission boundaries.
- [ ] Test unauthorized access scenarios.

### Section 3.7 - Administrative Access Foundation

- [ ] Implement administrative account provisioning through a secure mechanism.
- [ ] Ensure administrative accounts receive their required permanent FREE subscription.
- [ ] Ensure administrative privileges are granted through RBAC.
- [ ] Implement Super Admin protection rules.
- [ ] Implement audit logging for important administrative operations.
- [ ] Verify that subscription plans do not determine administrative permissions.

### Phase 3 Completion Criteria

- User registration and login work correctly.
- Passwords are securely hashed.
- Access and refresh token workflows are operational.
- Session rotation and revocation work correctly.
- Email verification and password recovery are implemented.
- User management APIs are functional.
- RBAC and permission enforcement are operational.
- Administrative endpoints are properly protected.
- User registration cannot grant administrative privileges.
- Security-related authentication tests pass.

---

# 8. Phase 4 - Subscription and Payment Management

## Objective

Implement subscription plan management, subscription lifecycle handling, entitlement evaluation, order management, and the initial payment infrastructure.

Subscription access must remain separate from RBAC permissions.

Real payment gateway integration remains outside the implementation scope until a provider is explicitly approved.

### Section 4.1 - Subscription Plan Management

- [ ] Implement subscription plan retrieval.
- [ ] Implement subscription plan management APIs where required.
- [ ] Support the approved FREE and NORMAL plan definitions.
- [ ] Prepare the data model for future PREMIUM expansion.
- [ ] Implement plan activation and deactivation rules.
- [ ] Ensure plan configuration is not hardcoded throughout the application.
- [ ] Keep undefined plan features configurable or unimplemented.
- [ ] Verify plan retrieval and management permissions.

### Section 4.2 - Subscription Entitlements

- [ ] Implement centralized entitlement evaluation.
- [ ] Retrieve applicable plan entitlements.
- [ ] Evaluate subscription status and validity.
- [ ] Evaluate subscription start and expiration dates.
- [ ] Support permanent FREE subscriptions.
- [ ] Ensure Admin and Super Admin retain their independent RBAC permissions.
- [ ] Keep entitlement checks separate from role and permission checks.
- [ ] Avoid inventing undefined NORMAL plan limitations.
- [ ] Verify entitlement evaluation for different account and subscription states.

### Section 4.3 - User Subscription Management

- [ ] Implement user subscription retrieval.
- [ ] Implement subscription history retrieval.
- [ ] Implement subscription activation through approved workflows.
- [ ] Implement subscription expiration handling.
- [ ] Implement cancellation handling according to approved business rules.
- [ ] Implement subscription status transitions.
- [ ] Prevent unauthorized subscription modification.
- [ ] Preserve historical subscription records.
- [ ] Verify permanent FREE subscription behavior.
- [ ] Verify that failed payments never activate subscriptions.

### Section 4.4 - Order Management

- [ ] Implement order creation.
- [ ] Implement order number generation.
- [ ] Implement order retrieval.
- [ ] Implement order history retrieval.
- [ ] Implement order status management.
- [ ] Store the required plan and price snapshot.
- [ ] Validate order ownership.
- [ ] Implement order expiration handling where required.
- [ ] Verify order consistency with subscription plans.

### Section 4.5 - Payment Infrastructure

- [ ] Implement the payment record creation flow.
- [ ] Implement payment attempt tracking.
- [ ] Implement payment status management.
- [ ] Implement payment-to-order relationships.
- [ ] Implement idempotency protection.
- [ ] Implement server-side payment verification boundaries.
- [ ] Prevent duplicate subscription activation.
- [ ] Preserve payment history.
- [ ] Implement secure handling of payment-related data.
- [ ] Test successful, failed, repeated, and invalid payment scenarios.

### Section 4.6 - Subscription Activation Workflow

- [ ] Implement the approved successful-payment verification workflow.
- [ ] Ensure payment verification occurs on the backend.
- [ ] Implement safe subscription activation.
- [ ] Ensure one paid order cannot create multiple subscriptions.
- [ ] Handle repeated payment notifications safely.
- [ ] Handle failed payment attempts without activating subscriptions.
- [ ] Verify consistency between order, payment, and subscription states.

### Phase 4 Completion Criteria

- FREE and NORMAL plan structures are available.
- Subscription entitlements are evaluated centrally.
- User subscriptions and history are managed correctly.
- Orders can be created and retrieved.
- Payment records and attempts are tracked.
- Idempotency prevents duplicate payment processing effects.
- Failed payments cannot activate subscriptions.
- Successful verified payments can activate subscriptions safely.
- Real payment gateway integration remains unimplemented until approved.
- Subscription and payment tests pass.

---

# 9. Phase 5 - News Management

## Objective

Implement the core news management functionality.

This phase establishes news source management, article collection and storage, categorization, tagging, duplicate prevention, and news APIs.

The news module must provide a reliable data foundation for AI processing and content distribution.

### Section 5.1 - News Source Management

- [ ] Implement news source creation where approved.
- [ ] Implement news source retrieval.
- [ ] Implement news source update.
- [ ] Implement news source status management.
- [ ] Implement source listing and filtering.
- [ ] Store source metadata.
- [ ] Validate source configuration.
- [ ] Implement required administrative permissions.
- [ ] Verify source management operations.

### Section 5.2 - News Collection Infrastructure

- [ ] Review approved news collection requirements.
- [ ] Define the technical boundaries for external news-source integrations.
- [ ] Implement the approved news ingestion interfaces.
- [ ] Implement external source communication where defined.
- [ ] Validate collected article data.
- [ ] Normalize collected article information.
- [ ] Handle invalid or incomplete source responses.
- [ ] Handle external request failures and timeouts.
- [ ] Prevent invalid data from entering the main news database.
- [ ] Test the news ingestion workflow.

### Section 5.3 - Article Management

- [ ] Implement article creation and persistence.
- [ ] Implement article retrieval.
- [ ] Implement article update.
- [ ] Implement article status management.
- [ ] Implement article listing and pagination.
- [ ] Implement filtering and sorting.
- [ ] Implement article detail retrieval.
- [ ] Validate article fields.
- [ ] Implement source-to-article relationships.
- [ ] Verify article data integrity.

### Section 5.4 - Duplicate News Prevention

- [ ] Define the approved article deduplication strategy.
- [ ] Implement duplicate detection using approved article identifiers and source URLs.
- [ ] Evaluate additional content-based matching where required.
- [ ] Prevent repeated ingestion from creating duplicate records.
- [ ] Handle concurrent ingestion safely.
- [ ] Test duplicate detection scenarios.

### Section 5.5 - Categories and Tags

- [ ] Implement news category management.
- [ ] Implement category retrieval.
- [ ] Implement category assignment to articles.
- [ ] Implement news tag management.
- [ ] Implement tag retrieval.
- [ ] Implement tag assignment to articles.
- [ ] Implement filtering by category and tag.
- [ ] Verify many-to-many relationships.
- [ ] Test category and tag operations.

### Section 5.6 - News Administration and Publication

- [ ] Implement administrative news listing.
- [ ] Implement news status transitions.
- [ ] Implement approved publication operations.
- [ ] Implement article visibility rules.
- [ ] Implement appropriate administrative permissions.
- [ ] Preserve article history where required.
- [ ] Verify public and administrative access boundaries.

### Section 5.7 - News API Documentation

- [ ] Document all implemented news endpoints.
- [ ] Document authentication requirements.
- [ ] Document required permissions.
- [ ] Document request and response structures.
- [ ] Document validation errors.
- [ ] Document pagination and filtering parameters.
- [ ] Update `api-integration-guide.md`.
- [ ] Verify documentation against actual API behavior.

### Phase 5 Completion Criteria

- News sources can be managed.
- Approved news collection interfaces are operational.
- Articles can be stored, retrieved, updated, and managed.
- Duplicate article prevention works.
- Categories and tags work correctly.
- News publication and visibility rules are enforced.
- Required administrative permissions are applied.
- News APIs are documented accurately.
- News-related tests pass.

---

# 10. Phase 6 - AI Processing

## Objective

Implement shared AI-powered news processing.

Each article must be processed according to the approved processing workflow.

AI processing must remain independent of individual users and their subscription plans.

The same article processing result must be reusable across the platform.

### Section 6.1 - AI Integration Foundation

- [ ] Review approved AI provider requirements.
- [ ] Define the integration boundaries.
- [ ] Implement the AI provider integration interface.
- [ ] Configure secure provider credentials.
- [ ] Implement AI request handling.
- [ ] Implement provider timeout handling.
- [ ] Implement provider error handling.
- [ ] Validate AI provider responses.
- [ ] Keep provider-specific logic isolated.
- [ ] Test AI integration behavior.

### Section 6.2 - Shared Processing Workflow

- [ ] Implement the shared article-processing workflow.
- [ ] Ensure processing is associated with the article.
- [ ] Implement processing record creation.
- [ ] Implement processing status management.
- [ ] Prevent unnecessary duplicate processing.
- [ ] Handle repeated processing requests safely.
- [ ] Implement processing result persistence.
- [ ] Ensure results are reusable across users.
- [ ] Verify that subscription plans do not cause duplicate AI processing.

### Section 6.3 - AI Content Processing

- [ ] Implement article summarization.
- [ ] Implement structured content extraction.
- [ ] Implement AI-assisted categorization where approved.
- [ ] Implement AI-assisted tagging where approved.
- [ ] Implement required language handling.
- [ ] Validate generated output.
- [ ] Handle incomplete or malformed AI responses.
- [ ] Store approved processing results.
- [ ] Test output quality and structural validity.

### Section 6.4 - Processing Lifecycle and Failure Handling

- [ ] Implement processing status transitions.
- [ ] Implement failed-processing tracking.
- [ ] Implement retry handling according to approved rules.
- [ ] Prevent repeated failures from creating duplicate records.
- [ ] Preserve processing history where required.
- [ ] Handle provider rate limits.
- [ ] Handle provider availability failures.
- [ ] Verify recovery from failed processing attempts.

### Section 6.5 - AI Processing API and Administration

- [ ] Implement required AI processing APIs.
- [ ] Implement administrative processing controls.
- [ ] Implement processing result retrieval.
- [ ] Implement processing history retrieval where required.
- [ ] Apply appropriate permissions.
- [ ] Document all implemented endpoints.
- [ ] Update `api-integration-guide.md`.
- [ ] Test authorization and API behavior.

### Phase 6 Completion Criteria

- AI provider integration works securely.
- Articles can be processed through the shared workflow.
- Processing results are stored and reusable.
- Duplicate processing is prevented according to approved rules.
- AI outputs are validated before persistence.
- Processing failures are tracked and handled.
- Required administrative operations are protected.
- AI processing APIs are documented.
- AI processing tests pass.

---

# 11. Phase 7 - Newsletter, Telegram and Automation

## Objective

Implement content distribution and external automation integrations.

This phase connects processed news with newsletter delivery, Telegram distribution, and n8n automation workflows.

Newsletter distribution must follow the approved all-user distribution policy and must not be restricted by subscription plan.

### Section 7.1 - Newsletter Management

- [ ] Implement newsletter creation.
- [ ] Implement newsletter retrieval.
- [ ] Implement newsletter update.
- [ ] Implement newsletter status management.
- [ ] Implement newsletter-to-article relationships.
- [ ] Implement newsletter content preparation.
- [ ] Implement newsletter scheduling fields and behavior where approved.
- [ ] Implement newsletter history retrieval.
- [ ] Verify newsletter data integrity.

### Section 7.2 - Newsletter Recipient Management

- [ ] Implement recipient eligibility evaluation.
- [ ] Apply the approved all-user distribution policy.
- [ ] Respect email verification and contact validity requirements.
- [ ] Implement unsubscribe and subscription preference handling according to approved business rules.
- [ ] Avoid subscription-plan-based newsletter restrictions.
- [ ] Prevent duplicate recipient records for the same delivery.
- [ ] Verify recipient selection behavior.

### Section 7.3 - Newsletter Delivery

- [ ] Review and approve the email delivery provider before integration.
- [ ] Implement the approved email integration.
- [ ] Implement newsletter delivery preparation.
- [ ] Implement delivery execution.
- [ ] Track successful deliveries.
- [ ] Track failed deliveries.
- [ ] Implement safe retry behavior where approved.
- [ ] Prevent duplicate delivery where possible.
- [ ] Implement delivery history retrieval.
- [ ] Test successful and failed delivery scenarios.

### Section 7.4 - Telegram Bot Integration

- [ ] Review Telegram Bot API integration requirements.
- [ ] Configure secure bot credentials.
- [ ] Implement Telegram integration interfaces.
- [ ] Implement bot webhook handling.
- [ ] Verify incoming webhook requests.
- [ ] Implement Telegram connection management.
- [ ] Implement chat subscription management.
- [ ] Implement Telegram message delivery.
- [ ] Track Telegram delivery status.
- [ ] Handle Telegram API errors and rate limits.
- [ ] Test Telegram integration behavior.

### Section 7.5 - Telegram News Distribution

- [ ] Implement the approved news distribution workflow.
- [ ] Retrieve eligible news content.
- [ ] Prepare Telegram-compatible message content.
- [ ] Implement message formatting.
- [ ] Implement delivery execution.
- [ ] Prevent duplicate delivery where applicable.
- [ ] Track delivery history.
- [ ] Verify user and chat subscription boundaries.

### Section 7.6 - n8n Integration

- [ ] Review the approved automation workflow requirements.
- [ ] Define backend-to-n8n communication boundaries.
- [ ] Implement authenticated webhook endpoints where required.
- [ ] Validate incoming webhook payloads.
- [ ] Implement approved automation triggers.
- [ ] Handle repeated webhook requests safely.
- [ ] Handle automation failures.
- [ ] Protect sensitive workflow information.
- [ ] Document integration requirements.
- [ ] Test backend and n8n communication.

### Section 7.7 - Distribution and Automation Documentation

- [ ] Document newsletter endpoints.
- [ ] Document Telegram-related endpoints.
- [ ] Document automation webhook contracts.
- [ ] Document authentication and verification requirements.
- [ ] Document delivery status behavior.
- [ ] Update `api-integration-guide.md`.
- [ ] Verify documentation against actual implementations.

### Phase 7 Completion Criteria

- Newsletter content can be managed.
- Recipient selection follows the approved distribution policy.
- Newsletter distribution is not restricted by subscription plan.
- Email delivery integration works with the approved provider.
- Delivery history and failures are tracked.
- Telegram integration works securely.
- Telegram news distribution is operational.
- n8n communication is authenticated and validated.
- Required distribution and automation APIs are documented.
- Integration tests pass.

---

# 12. Phase 8 - Testing, Security and Production Readiness

## Objective

Perform final verification of the backend application and prepare it for production deployment.

This phase validates the integration of all previously implemented modules, reviews security boundaries, verifies critical business workflows, and prepares production configuration.

This phase must not be used to hide incomplete functionality from earlier phases.

### Section 8.1 - Full Application Integration Testing

- [ ] Verify application startup and shutdown.
- [ ] Verify database connectivity.
- [ ] Verify all implemented modules work together.
- [ ] Test user registration and authentication workflows.
- [ ] Test session and refresh token workflows.
- [ ] Test role and permission enforcement.
- [ ] Test subscription entitlement evaluation.
- [ ] Test order and payment workflows.
- [ ] Test news ingestion and management.
- [ ] Test AI processing workflows.
- [ ] Test newsletter delivery workflows.
- [ ] Test Telegram distribution workflows.
- [ ] Test n8n integration workflows.
- [ ] Verify error handling across module boundaries.

### Section 8.2 - Security Verification

- [ ] Review authentication implementation.
- [ ] Review password hashing and password recovery.
- [ ] Review access token validation.
- [ ] Review refresh token rotation and revocation.
- [ ] Review RBAC enforcement.
- [ ] Review subscription entitlement enforcement.
- [ ] Verify administrative endpoint protection.
- [ ] Verify request validation.
- [ ] Verify SQL injection protection through safe database access.
- [ ] Review CORS configuration.
- [ ] Review CSRF protection where applicable.
- [ ] Review rate limiting.
- [ ] Review webhook authentication.
- [ ] Verify secrets are not exposed.
- [ ] Review sensitive logging behavior.
- [ ] Resolve identified security issues before production approval.

### Section 8.3 - Database and Data Integrity Verification

- [ ] Verify all database relationships.
- [ ] Verify unique constraints.
- [ ] Verify foreign-key behavior.
- [ ] Verify migration execution.
- [ ] Verify transaction behavior for critical operations.
- [ ] Verify duplicate payment protection.
- [ ] Verify duplicate article prevention.
- [ ] Verify shared AI processing consistency.
- [ ] Review important query performance.
- [ ] Verify backup and recovery procedures according to the approved operational plan.

### Section 8.4 - Performance and Reliability Review

- [ ] Review database query efficiency.
- [ ] Identify unnecessary database queries.
- [ ] Review API response performance.
- [ ] Review external integration timeout behavior.
- [ ] Review error recovery behavior.
- [ ] Verify application behavior under expected request loads.
- [ ] Identify major performance bottlenecks.
- [ ] Document known limitations.
- [ ] Propose improvements when necessary.

Redis, BullMQ, or additional infrastructure must not be introduced merely as part of this review. Any such change requires architectural approval.

### Section 8.5 - Production Configuration

- [ ] Review production environment variables.
- [ ] Verify production secrets management.
- [ ] Review production database configuration.
- [ ] Verify Docker production image behavior.
- [ ] Review application startup configuration.
- [ ] Review logging configuration.
- [ ] Verify health-check behavior.
- [ ] Review HTTPS and reverse proxy requirements.
- [ ] Review Nginx integration requirements.
- [ ] Verify that development-only configuration is not enabled in production.
- [ ] Document the backend deployment procedure.

### Section 8.6 - Final Documentation Review

- [ ] Review all backend documentation files.
- [ ] Verify architecture documentation against the implementation.
- [ ] Verify database documentation against the Prisma schema.
- [ ] Verify API documentation against implemented endpoints.
- [ ] Verify security documentation against implemented controls.
- [ ] Review `api-integration-guide.md`.
- [ ] Verify environment variable documentation.
- [ ] Review startup and deployment instructions.
- [ ] Record unresolved technical limitations.
- [ ] Record significant final technical decisions in `10-execution-history.md`.

### Section 8.7 - Final Acceptance Verification

- [ ] Verify all required phases have been completed.
- [ ] Verify all required sections have been recorded in `09-completed-tasks.md`.
- [ ] Verify all phase completion criteria.
- [ ] Verify required tests and quality checks.
- [ ] Verify critical security requirements.
- [ ] Verify documentation consistency.
- [ ] Prepare the final backend completion report.
- [ ] Obtain final approval before declaring production readiness.

### Phase 8 Completion Criteria

- All required backend modules have been integrated and verified.
- Critical business workflows work correctly.
- Required security controls are implemented and verified.
- Database integrity is verified.
- Required tests pass.
- Production configuration is prepared.
- Deployment documentation is available.
- API integration documentation is accurate.
- Known limitations are documented.
- All previous phase completion records are preserved.
- Final backend acceptance requirements are satisfied.

---

# 13. Future Development and Roadmap Extensions

The current roadmap defines the initial backend development scope.

The following areas may be added in future approved roadmap updates.

### 13.1 Premium Subscription Features

- Premium plan definition.
- Premium-specific entitlements.
- Premium access restrictions.
- Premium billing and lifecycle rules.
- Premium-specific business functionality.

No Premium functionality should be implemented until its business requirements are defined and approved.

### 13.2 Advanced Payment Infrastructure

- Real payment gateway integration.
- Payment provider selection.
- Payment callback verification.
- Refund workflows.
- Subscription renewal.
- Upgrade and downgrade workflows.
- Additional payment methods.

These features require approved business and technical requirements.

### 13.3 Advanced Background Processing

- Redis integration.
- BullMQ integration.
- Distributed job processing.
- Scheduled processing infrastructure.
- Advanced retry and dead-letter handling.

These capabilities are future extensions and are not mandatory for the initial implementation.

### 13.4 Advanced Platform Capabilities

- Advanced analytics.
- Advanced administrative reporting.
- Additional news sources.
- Multi-language AI processing improvements.
- Advanced monitoring.
- Distributed architecture when justified.
- Additional delivery channels.

Each future capability must be evaluated and added through an approved roadmap update.

---

# 14. Roadmap Change Management

The roadmap may change when new business or technical requirements are approved.

The following rules apply:

1. Claude Code must not independently add or remove major development phases.
2. Claude Code must not reorder approved phases without authorization.
3. Proposed changes must include a clear explanation.
4. Proposed changes must identify affected sections and dependencies.
5. Proposed changes must identify technical and business impacts.
6. Approval must be obtained before modifying the official roadmap.
7. Approved changes must be reflected in this document.
8. Existing completed-task records must remain unchanged.
9. Significant architectural decisions must be recorded in `10-execution-history.md`.
10. The roadmap must remain consistent with the approved project documentation.

---

# 15. Development Progress and Completion Records

The development roadmap and completion history must remain synchronized.

### 15.1 Active Development

`08-task-management.md` must contain:

- Planned phases.
- Planned sections.
- Individual tasks.
- Current checkbox status.
- Phase and section completion criteria.

### 15.2 Completed Development

`09-completed-tasks.md` must contain:

- Completed sections.
- Completed phases.
- Description of completed work.
- Important files created or modified.
- Verification and test results.
- Completion status.

### 15.3 Technical Decisions

`10-execution-history.md` must contain significant technical decisions, architectural changes, and their justifications.

These documents must never be treated as interchangeable.

---

# 16. Final Development Rules

1. Follow the approved development roadmap.
2. Complete and verify sections before marking them as completed.
3. Complete and verify all required sections before completing a phase.
4. Keep task checkboxes synchronized with actual implementation status.
5. Record every completed section in `09-completed-tasks.md`.
6. Record each completed phase in `09-completed-tasks.md`.
7. Preserve all existing completion history.
8. Update relevant technical documentation.
9. Record significant technical decisions in `10-execution-history.md`.
10. Obtain approval before making significant roadmap or scope changes.
11. Never claim completion without successful verification.
12. Report incomplete work and blockers transparently.

**Final Rule:**

This roadmap is the official development plan for the News-platform backend.

Claude Code is responsible for implementing the approved tasks, verifying their results, maintaining the development documentation, and keeping the roadmap synchronized with the actual state of the application.

No phase, section, or task may be marked as completed unless its defined requirements and verification criteria have been satisfied.