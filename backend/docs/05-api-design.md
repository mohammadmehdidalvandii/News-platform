# 05 - API Design

## 1. API Overview

This document defines the API design standards and communication contracts for the News-platform Backend.

The API is the primary communication interface between the Backend and external consumers, including:

- Frontend application
- Telegram integration
- n8n automation workflows
- Other authorized external services

The Backend must expose a consistent, secure, maintainable, and predictable API.

### 1.1 API Goals

The API must follow these principles:

- RESTful API design.
- Consistent URL naming conventions.
- Standardized HTTP methods and status codes.
- Consistent request and response structures.
- Centralized error handling.
- Server-side authentication and authorization.
- Input validation for all relevant requests.
- Safe pagination, filtering, and sorting.
- API versioning.
- Clear documentation for Frontend integration.
- Compatibility and maintainability.

### 1.2 API Scope

This document defines API design standards and endpoint groups.

It does not define every final endpoint, request field, or business operation.

Detailed endpoint contracts must be documented as implementation progresses in:

`api-integration-guide.md`

---

## 2. API Architecture

### 2.1 API Style

The Backend must use RESTful API principles.

The API must use standard HTTP methods and resource-oriented URLs.

Examples:

- `GET /api/v1/news`
- `GET /api/v1/news/:id`
- `POST /api/v1/auth/login`
- `POST /api/v1/auth/register`
- `GET /api/v1/users/me`
- `GET /api/v1/subscriptions/me`

### 2.2 API Versioning

All public API endpoints must use URL-based versioning.

Initial API version:

`/api/v1`

Example:

`GET /api/v1/news`

Future API versions may use:

`/api/v2`

Versioning must allow future API changes without unnecessarily breaking existing Frontend integrations.

The initial implementation must use version 1 only.

### 2.3 API Layer Responsibilities

API implementation must follow the project's layered architecture.

The following responsibilities must remain separated:

**Routes**
- Define endpoint paths.
- Connect HTTP methods to their controllers.
- Apply relevant middleware.

**Controllers**
- Handle HTTP requests and responses.
- Extract validated request data.
- Call the appropriate service.
- Return standardized responses.
- Avoid implementing business logic.

**Services**
- Implement business logic.
- Coordinate operations between modules.
- Enforce relevant business rules.
- Coordinate database operations through the appropriate data-access layer.

**Repositories / Data Access**
- Handle database queries and persistence.
- Keep database access concerns separate from HTTP concerns.

**Middlewares**
- Handle cross-cutting HTTP concerns.
- Examples include authentication, authorization, validation, and rate limiting.

Implementation details must remain consistent with `02-system-architecture.md`.

---

## 3. URL & Naming Conventions

### 3.1 URL Naming

All API paths must follow these conventions:

- Use lowercase letters.
- Use plural nouns for collection resources where appropriate.
- Use hyphens for multi-word resource names when necessary.
- Avoid unnecessary verbs in resource URLs.
- Use resource identifiers for individual resources.
- Keep URLs predictable and consistent.

Examples:

Good:

- `/api/v1/news`
- `/api/v1/users`
- `/api/v1/newsletters`
- `/api/v1/access-control/roles`

Avoid:

- `/api/v1/getNews`
- `/api/v1/createUser`
- `/api/v1/delete-news-item`

### 3.2 Resource Operations

Use HTTP methods to describe the operation.

| Method | Purpose |
|---|---|
| GET | Retrieve resources |
| POST | Create resources or execute non-idempotent operations |
| PUT | Replace a resource |
| PATCH | Partially update a resource |
| DELETE | Delete or remove a resource |

The actual operation must respect the resource's business rules.

### 3.3 Resource Identifiers

Resource identifiers must be consistent across the API.

The identifier format must follow the database design and implementation decisions.

Do not expose internal database implementation details unnecessarily.

---

## 4. HTTP Methods & Status Codes

The API must use HTTP status codes according to their intended meanings.

### 4.1 Success Status Codes

| Status Code | Meaning | Typical Usage |
|---|---|---|
| 200 OK | Request successful | Successful retrieval or update |
| 201 Created | Resource created | Registration or resource creation |
| 202 Accepted | Request accepted | Operations processed asynchronously |
| 204 No Content | Successful request without response body | Successful deletion or logout when appropriate |

### 4.2 Client Error Status Codes

| Status Code | Meaning | Typical Usage |
|---|---|---|
| 400 Bad Request | Invalid request | Malformed request or invalid parameters |
| 401 Unauthorized | Authentication required or invalid | Missing or invalid authentication |
| 403 Forbidden | Access denied | Insufficient permissions or access rights |
| 404 Not Found | Resource not found | Requested resource does not exist |
| 409 Conflict | Resource conflict | Duplicate or conflicting operation |
| 422 Unprocessable Entity | Validation or business rule failure | Valid request structure but invalid data or business state |
| 429 Too Many Requests | Rate limit exceeded | Too many requests |

### 4.3 Server Error Status Codes

| Status Code | Meaning | Typical Usage |
|---|---|---|
| 500 Internal Server Error | Unexpected server error | Unhandled application error |
| 502 Bad Gateway | Invalid upstream response | External service integration failure when applicable |
| 503 Service Unavailable | Service temporarily unavailable | Maintenance or temporary service unavailability |
| 504 Gateway Timeout | Upstream request timeout | External service timeout when applicable |

### 4.4 Status Code Rules

- Status codes must reflect the actual request outcome.
- Do not return `200 OK` for failed operations.
- Do not expose internal exceptions or stack traces to API consumers.
- Authentication failures must use appropriate authentication status codes.
- Authorization failures must use `403 Forbidden` when the user is authenticated but lacks access.
- Use a consistent status-code policy across modules.

---

## 5. Request Structure

### 5.1 General Rules

Every API request must follow a predictable structure.

Depending on the endpoint, requests may contain:

- Path parameters
- Query parameters
- Request headers
- Request body

### 5.2 Path Parameters

Path parameters must identify specific resources.

Example:

`GET /api/v1/news/:id`

The identifier must be validated before being used.

### 5.3 Query Parameters

Query parameters must be used for:

- Pagination
- Filtering
- Sorting
- Searching
- Resource selection where appropriate

Example:

`GET /api/v1/news?page=1&limit=20`

Query parameters must be validated and restricted to supported values.

### 5.4 Request Body

Requests that create or modify resources must use JSON where appropriate.

Example:

`Content-Type: application/json`

Request bodies must:

- Follow the endpoint's defined schema.
- Reject invalid data.
- Avoid accepting unexpected or unsupported fields where appropriate.
- Never be trusted without server-side validation.

### 5.5 Input Validation

Zod must be used as the primary request validation library.

Validation must cover relevant:

- Request bodies
- Query parameters
- Path parameters
- Headers when required

Validation rules must be defined close to the relevant feature or endpoint.

The Backend must not rely on Frontend validation as a security or data-integrity mechanism.

Validation failures must return the standardized API error structure.

---

## 6. Response Structure

All API responses must follow a consistent structure.

The exact response fields may vary depending on the operation, but the overall contract must remain predictable.

### 6.1 Successful Response

Successful responses containing data must use the following structure:

```json
{
  "success": true,
  "message": "Request completed successfully.",
  "data": {}
}
```

Field definitions:

| Field | Description |
|---|---|
| success | Indicates whether the operation succeeded |
| message | Human-readable response message |
| data | Returned resource or result |

The `data` field must contain the resource or result relevant to the endpoint.

### 6.2 Collection Response

Collection endpoints must return an array inside `data`.

Example:

```json
{
  "success": true,
  "message": "News retrieved successfully.",
  "data": [],
  "meta": {
    "pagination": {
      "page": 1,
      "limit": 20,
      "totalItems": 100,
      "totalPages": 5,
      "hasNextPage": true,
      "hasPreviousPage": false
    }
  }
}
```

### 6.3 Response Metadata

The `meta` field may contain additional information required by the endpoint.

For paginated collection endpoints, it must include pagination metadata.

Do not return unnecessary metadata.

### 6.4 Empty Responses

For endpoints returning `204 No Content`, no response body should be returned.

For other successful operations that do not return a resource, use the standard success structure when appropriate.

### 6.5 Response Consistency

- Use consistent field naming.
- Use predictable data types.
- Avoid exposing sensitive database fields.
- Do not return password hashes, token hashes, secrets, or internal security information.
- Keep response structures consistent across modules.

---

## 7. Error Handling

All API errors must follow a centralized and standardized response structure.

### 7.1 Standard Error Response

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "The provided data is invalid.",
    "details": []
  },
  "requestId": "request-id"
}
```

### 7.2 Error Fields

| Field | Description |
|---|---|
| success | Always false for failed requests |
| error.code | Stable machine-readable error identifier |
| error.message | Human-readable error message |
| error.details | Optional additional error information |
| requestId | Identifier used to trace the request |

### 7.3 Error Code Rules

Error codes must be:

- Consistent.
- Machine-readable.
- Independent of HTTP status code.
- Documented for Frontend consumption.
- Stable unless a deliberate contract change is required.

Examples:

- `VALIDATION_ERROR`
- `AUTHENTICATION_REQUIRED`
- `INVALID_CREDENTIALS`
- `ACCOUNT_DISABLED`
- `PERMISSION_DENIED`
- `RESOURCE_NOT_FOUND`
- `RESOURCE_CONFLICT`
- `SUBSCRIPTION_REQUIRED`
- `RATE_LIMIT_EXCEEDED`
- `INTERNAL_SERVER_ERROR`

These are initial examples, not an exhaustive or immutable list.

### 7.4 Validation Error Details

When validation fails, `error.details` should provide useful field-level information.

Example:

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "The provided data is invalid.",
    "details": [
      {
        "field": "email",
        "message": "Invalid email address."
      }
    ]
  },
  "requestId": "request-id"
}
```

Do not expose sensitive values submitted by the user in validation error messages.

### 7.5 Centralized Error Handling

The Backend must use centralized error-handling middleware.

Responsibilities include:

- Catching application errors.
- Mapping errors to appropriate HTTP status codes.
- Returning standardized error responses.
- Logging unexpected errors.
- Attaching request identifiers.
- Preventing internal error details from reaching clients.

Detailed security-related error handling rules are defined in `06-security-rules.md`.

---

## 8. Authentication API

Authentication endpoints are responsible for user identity verification and session-related operations.

The initial authentication API must support the following operations:

| Operation | Purpose |
|---|---|
| Register | Create a new user account |
| Login | Authenticate a user |
| Logout | End the relevant session |
| Refresh Token | Renew authentication credentials |
| Email Verification | Verify a user's email address |
| Password Reset Request | Start the password reset process |
| Password Reset Confirmation | Complete the password reset process |

### 8.1 Initial Endpoint Examples

The following paths represent the initial endpoint design:

- `POST /api/v1/auth/register`
- `POST /api/v1/auth/login`
- `POST /api/v1/auth/logout`
- `POST /api/v1/auth/refresh`
- `POST /api/v1/auth/verify-email`
- `POST /api/v1/auth/forgot-password`
- `POST /api/v1/auth/reset-password`

Final request and response contracts must be documented in `api-integration-guide.md` during implementation.

### 8.2 Registration Rules

Registration must:

- Validate all required input.
- Prevent duplicate accounts according to the defined identity rules.
- Create the user account.
- Assign the default `USER` role.
- Create a permanent Free subscription.
- Perform the required database operations atomically.

The user must not receive administrative permissions through public registration.

### 8.3 Authentication Responsibilities

Authentication endpoints must follow the authentication architecture defined in:

- `02-system-architecture.md`
- `03-technology-stack.md`
- `04-database-design.md`
- `06-security-rules.md`

Token transport, refresh-token rotation, cookie configuration, session lifecycle, CSRF protection, and related security details must be defined in `06-security-rules.md`.

This document does not independently redefine those security mechanisms.

---

## 9. Authorization & Access Control

Authentication and authorization must remain separate concerns.

A successfully authenticated user is not automatically authorized to access every resource.

### 9.1 Server-Side Authorization

All access-control decisions must be enforced by the Backend.

The Frontend may hide or disable unavailable features for user experience purposes, but it must never be treated as the source of authorization decisions.

### 9.2 Access Evaluation

When an endpoint requires authorization, the Backend must evaluate the relevant conditions:

1. Authentication status.
2. Account status.
3. Assigned roles.
4. Required permissions.
5. Subscription entitlements when applicable.

Not every endpoint requires every check.

The required checks depend on the endpoint's business rules.

### 9.3 Role-Based Access Control

The system uses RBAC with permissions.

Initial role concepts include:

- USER
- ADMIN
- SUPER_ADMIN
- CONTENT_MANAGER
- SUPPORT

The final role-permission matrix must be defined and maintained separately.

### 9.4 Subscription-Based Access

Subscription entitlements must be evaluated independently from administrative permissions.

Important rules:

- All users have a permanent Free subscription.
- Admin and Super Admin accounts also have permanent Free subscriptions.
- Administrative access is granted through RBAC, not through subscription plans.
- Normal and Premium subscription access must follow their configured entitlements.
- Premium functionality is outside the initial implementation scope unless explicitly approved.

The exact differences between Free and Normal are not yet finalized.

The Backend must not assume that Normal automatically removes every Free limitation.

### 9.5 Authorization Errors

Use appropriate standardized errors:

- `401 Unauthorized` for missing or invalid authentication.
- `403 Forbidden` for insufficient permissions or denied access.
- `403 Forbidden` or an explicitly documented business-rule response for unavailable subscription entitlements.

The final error contract must remain consistent across endpoints.

---

## 10. Pagination, Filtering & Sorting

Collection endpoints must support consistent data retrieval patterns.

### 10.1 Pagination

Offset-based pagination is the initial standard unless a specific feature requires another approach.

Recommended query parameters:

- `page`
- `limit`

Example:

`GET /api/v1/news?page=1&limit=20`

Rules:

- `page` must be a positive integer.
- `limit` must be a positive integer.
- A configurable maximum page size must be enforced.
- Invalid pagination values must be rejected or handled according to a consistent documented policy.
- Pagination metadata must be included in collection responses.

The exact maximum page size is an implementation configuration decision.

### 10.2 Filtering

Endpoints may expose filters relevant to their resources.

Examples:

- News category
- News source
- Publication date
- Processing status
- Subscription status

Only explicitly supported filters may be accepted.

The Backend must validate filter names and values.

### 10.3 Sorting

Endpoints may support sorting where appropriate.

Example:

`GET /api/v1/news?sortBy=publishedAt&order=desc`

Rules:

- Sorting fields must use an explicit allowlist.
- Sorting direction must be restricted to supported values.
- Arbitrary database fields must never be accepted as sorting instructions.

### 10.4 Searching

Search parameters must be validated.

The Backend must:

- Apply reasonable length limits.
- Avoid unsafe database query construction.
- Restrict search to supported fields.
- Apply appropriate query limits.

### 10.5 Performance Considerations

Pagination, filtering, and sorting must be implemented with database performance in mind.

Relevant database indexes should be defined in accordance with `04-database-design.md`.

More advanced pagination strategies may be introduced later if required.

---

## 11. API Endpoint Groups

The API must be organized into logical resource groups.

The following groups define the expected API scope.

They do not represent a final list of all endpoints.

### 11.1 Authentication

Base path:

`/api/v1/auth`

Responsibilities:

- Registration
- Login
- Logout
- Token refresh
- Email verification
- Password reset

### 11.2 Users

Base path:

`/api/v1/users`

Responsibilities:

- User profile retrieval.
- Current user information.
- Profile updates.
- Account-related operations.
- User management where authorized.

Example:

`GET /api/v1/users/me`

### 11.3 Access Control

Base path:

`/api/v1/access-control`

Responsibilities:

- Role management.
- Permission management.
- Role-permission assignments.
- User-role assignments.
- Access-control administration.

All administrative operations must require appropriate permissions.

### 11.4 Subscriptions

Base path:

`/api/v1/subscriptions`

Responsibilities:

- Current subscription retrieval.
- Subscription history.
- Subscription status.
- Plan information.
- Entitlement information where appropriate.

Example:

`GET /api/v1/subscriptions/me`

### 11.5 Orders

Base path:

`/api/v1/orders`

Responsibilities:

- Order creation.
- Order retrieval.
- Order history.
- Order status.

Order operations must follow the business rules defined in `01-business-logic.md` and the database model in `04-database-design.md`.

### 11.6 Payments

Base path:

`/api/v1/payments`

Responsibilities:

- Payment initiation where supported.
- Payment status retrieval.
- Payment confirmation and verification.
- Payment history where appropriate.

Payment gateway selection and the final payment workflow are not yet defined.

No specific payment provider or provider-specific endpoint structure must be assumed.

Payment confirmation must be handled securely on the server.

Operations that may be retried must implement appropriate idempotency protections.

A failed payment must never activate a paid subscription.

### 11.7 News

Base path:

`/api/v1/news`

Responsibilities:

- News listing.
- News details.
- News filtering and searching.
- News category and tag information.
- Publication-related operations where authorized.

Public and administrative operations must have clearly defined access rules.

### 11.8 AI Processing

Base path:

`/api/v1/ai-processing`

Responsibilities:

- AI processing status retrieval.
- Processing result retrieval.
- Authorized processing management.
- Administrative processing operations where required.

The shared processing model must be preserved.

The same news item must not be unnecessarily processed separately for each user.

### 11.9 Newsletters

Base path:

`/api/v1/newsletters`

Responsibilities:

- Newsletter retrieval.
- Newsletter details.
- Newsletter subscription preferences where supported.
- Administrative newsletter management.
- Newsletter delivery management.

The initial product policy is to distribute general newsletters to all eligible users, independently of their subscription plan.

Unsubscribe behavior and detailed delivery preferences remain subject to the business rules and future decisions.

### 11.10 Telegram

Base path:

`/api/v1/telegram`

Responsibilities:

- Telegram account or chat connection management.
- Telegram subscription management.
- Telegram delivery-related operations.
- Administrative Telegram management where authorized.

Telegram integration must remain separate from the internal news-processing business logic.

### 11.11 Admin

Base path:

`/api/v1/admin`

Responsibilities:

- Administrative dashboards and summaries.
- User administration.
- News administration.
- Subscription administration.
- Order and payment administration.
- Newsletter administration.
- System management operations where approved.

Every administrative endpoint must enforce the required server-side permissions.

The Admin API must not bypass the central authorization system.

---

## 12. Rate Limiting

The Backend must apply rate limiting to protect the API against abuse, excessive requests, and automated attacks.

### 12.1 Sensitive Endpoints

Stricter rate limits must apply to sensitive operations, including:

- Login
- Registration
- Password reset requests
- Password reset confirmation
- Email verification
- Token refresh

### 12.2 Public Endpoints

Public endpoints may also require rate limits, especially endpoints that expose expensive database queries or external integrations.

### 12.3 Rate Limit Configuration

Rate limits must be configurable.

Exact thresholds, time windows, and policies must be defined during implementation and security review.

Do not hardcode arbitrary limits throughout the application.

### 12.4 Rate Limit Response

When a request exceeds the configured limit, the API must return:

- HTTP `429 Too Many Requests`
- Error code `RATE_LIMIT_EXCEEDED`
- A standardized error response

Where appropriate, include retry-related response headers.

Rate limiting must follow the security requirements in `06-security-rules.md`.

Redis is not required for the initial implementation.

The initial rate-limiting implementation must use a solution compatible with the Phase 1 infrastructure. If distributed deployment later requires shared rate-limit storage, the architecture may be extended.

---

## 13. API Documentation & Integration

The Backend must maintain a separate API integration guide for Frontend and other API consumers.

File:

`api-integration-guide.md`

### 13.1 Documentation Requirements

Every implemented endpoint must be documented.

The guide must include:

- Endpoint name and purpose.
- HTTP method.
- Full API path.
- Authentication requirement.
- Required roles or permissions.
- Subscription entitlement requirements when applicable.
- Path parameters.
- Query parameters.
- Request headers.
- Request body.
- Successful response structure.
- Possible error codes.
- HTTP status codes.
- Practical request and response examples.

### 13.2 Documentation Synchronization

The API integration guide must be updated whenever:

- A new endpoint is introduced.
- An endpoint is modified.
- Request or response structures change.
- Authentication requirements change.
- Permissions change.
- Error behavior changes.
- An endpoint is deprecated or removed.

The implementation and documentation must remain synchronized.

Undocumented API changes must not be considered complete.

### 13.3 API Documentation Format

For the initial implementation, maintain `api-integration-guide.md` as the primary integration reference.

Generating an OpenAPI YAML specification is not required in Phase 1.

It may be considered in the future if the project requires automated API documentation or client generation.

---

## 14. API Development Rules

All Backend API development must follow these rules.

### 14.1 Consistency

- Follow RESTful conventions.
- Use `/api/v1` for all initial API endpoints.
- Use consistent naming conventions.
- Use standardized success and error responses.
- Use appropriate HTTP status codes.

### 14.2 Validation

- Validate all relevant incoming request data.
- Use Zod as the primary validation library.
- Never trust Frontend validation.
- Reject unsupported or invalid input.
- Keep validation rules maintainable and close to their relevant features.

### 14.3 Security

- Enforce authentication and authorization on the Backend.
- Never rely on Frontend permissions.
- Do not expose sensitive internal data.
- Protect sensitive endpoints with appropriate rate limits.
- Apply the security requirements defined in `06-security-rules.md`.

### 14.4 Business Logic

- Keep business logic out of controllers.
- Place business operations in the appropriate service layer.
- Reuse existing business rules rather than duplicating them.
- Preserve module boundaries.
- Avoid unnecessary coupling between features.

### 14.5 Database Operations

- Use the approved ORM and database architecture.
- Validate resource ownership and access before performing protected operations.
- Use database transactions when multiple related operations must succeed or fail together.
- Apply idempotency to operations that must safely support retries, especially payment-related operations.
- Follow the integrity rules defined in `04-database-design.md`.

### 14.6 API Testing

API endpoints must have appropriate tests.

Testing should cover:

- Successful requests.
- Invalid input.
- Authentication failures.
- Authorization failures.
- Missing resources.
- Business-rule violations.
- Database-related failures.
- Relevant rate-limit behavior.
- Idempotency for operations that require it.

### 14.7 Documentation

- Every implemented endpoint must be documented.
- Documentation must reflect the actual implementation.
- Update `api-integration-guide.md` as part of the endpoint implementation task.
- Do not mark an API task as complete while its required integration documentation is outdated.

---

## 15. Implementation Scope & Constraints

### 15.1 Phase 1 Requirements

The initial API implementation must establish:

- RESTful API architecture.
- `/api/v1` versioning.
- Standard request validation with Zod.
- Standard success and error response structures.
- Centralized error handling.
- Authentication and authorization integration.
- Initial endpoint groups.
- Pagination, filtering, and sorting standards.
- Appropriate rate limiting.
- API integration documentation.
- API testing standards.

### 15.2 Future Considerations

The architecture should remain extensible for:

- Additional API versions.
- Advanced search capabilities.
- Cursor-based pagination where required.
- More external integrations.
- Advanced subscription and entitlement operations.
- Payment gateway integration.
- OpenAPI documentation.
- Additional administrative functionality.

These future considerations must not introduce unnecessary complexity into Phase 1.

### 15.3 Implementation Responsibility

Claude Code is responsible for implementing the API according to this document and the other Backend Context Files.

During implementation, Claude Code must:

1. Review the relevant business rules and architecture.
2. Review the database design before implementing data-dependent endpoints.
3. Implement endpoints within the established feature architecture.
4. Apply authentication, authorization, and validation requirements.
5. Add appropriate tests.
6. Update `api-integration-guide.md`.
7. Report completed endpoints and any unresolved technical decisions.

Claude Code may recommend technical improvements when necessary, but must not silently change established product or architecture decisions.

Any change affecting business behavior, API contracts, security, or database design must be documented and reviewed.

---

## 16. Decisions & Items Requiring Future Definition

The following items are intentionally not finalized:

| Item | Current Status |
|---|---|
| API style | REST |
| Initial API version | `/api/v1` |
| Request validation | Zod |
| Success response structure | Defined |
| Error response structure | Defined |
| API documentation | `api-integration-guide.md` |
| OpenAPI specification | Not required in Phase 1 |
| Pagination strategy | Offset-based initially |
| Maximum pagination limit | Implementation configuration |
| Rate-limit thresholds | To be defined |
| Final role-permission matrix | To be defined |
| Exact Free and Normal access differences | To be defined |
| Premium API functionality | Future scope |
| Payment gateway | To be defined |
| Final payment workflow | To be defined |
| Newsletter unsubscribe behavior | To be defined |
| Advanced search strategy | Future consideration |

These decisions must be revisited only when the relevant implementation or product requirements are ready.

---

**Document Status:** Initial API Design Specification

**Related Documents:**
- `00-project-overview.md`
- `01-business-logic.md`
- `02-system-architecture.md`
- `03-technology-stack.md`
- `04-database-design.md`
- `06-security-rules.md`
- `api-integration-guide.md`