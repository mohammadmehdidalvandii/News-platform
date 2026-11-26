# 06 - Security Rules

## 1. Security Overview

This document defines the security policies, implementation requirements, and protection mechanisms for the News-platform Backend.

Security must be considered a core part of the Backend architecture and must be applied consistently across all modules, APIs, database operations, and external integrations.

The Backend is responsible for protecting:

- User accounts and identities.
- Authentication credentials and sessions.
- User data and personal information.
- Roles and permissions.
- Subscription and entitlement information.
- News and AI processing data.
- Administrative operations.
- External service integrations.
- Internal application secrets and infrastructure.

### 1.1 Security Principles

The Backend must follow these security principles:

**Defense in Depth**
- Use multiple independent security mechanisms.
- Do not rely on a single security layer.

**Least Privilege**
- Users and system components must receive only the permissions required for their responsibilities.

**Secure by Default**
- Protected resources must deny access unless explicitly authorized.
- Security-sensitive configurations must use safe defaults.

**Server-Side Enforcement**
- Authentication, authorization, and subscription access decisions must always be enforced by the Backend.

**Data Protection**
- Sensitive information must be protected during storage, transmission, processing, and logging.

**Separation of Responsibilities**
- Authentication, authorization, account management, and subscription entitlements must remain separate concerns.

**Fail Securely**
- Unexpected errors or failed security checks must not grant access.
- Security-related operations must fail safely.

**Auditability**
- Important security and administrative operations must be traceable.

### 1.2 Security Scope

This document applies to:

- Authentication and session management.
- Password security.
- JWT and Refresh Token management.
- Cookie security.
- RBAC and permission enforcement.
- Subscription-based access control.
- API security.
- Input validation.
- Rate limiting.
- CORS and CSRF protection.
- Data protection.
- External integrations.
- Security logging and auditing.
- Environment variables and secrets.
- Security testing.

---

## 2. Authentication

Authentication is responsible for verifying the identity of a user.

The Backend must use the authentication architecture defined in `02-system-architecture.md`.

### 2.1 Authentication Requirements

The authentication system must:

- Support secure user registration.
- Support email and password authentication.
- Verify user credentials securely.
- Issue authentication credentials after successful login.
- Support access-token renewal.
- Support logout and session revocation.
- Support email verification.
- Support password reset.
- Validate authentication credentials on protected endpoints.
- Prevent unauthorized account access.

### 2.2 Authentication Flow

The initial authentication flow must follow this general process:

1. The user submits login credentials.
2. The Backend validates the request.
3. The Backend retrieves the corresponding user account.
4. The submitted password is verified against the stored password hash.
5. The Backend checks the account status.
6. If authentication succeeds, a session is created.
7. An Access Token and Refresh Token are issued.
8. The authentication credentials are delivered using the configured secure transport mechanism.

### 2.3 Account Status Verification

Authentication must consider the user's account status.

The Backend must not issue or accept authentication credentials for accounts that are not permitted to access the system.

Possible account states include:

- Active
- Suspended
- Disabled
- Pending Verification

The final account-status model must remain consistent with `04-database-design.md`.

### 2.4 Authentication and Authorization Separation

Authentication only confirms the user's identity.

It does not automatically grant access to every resource or operation.

Authorization must be evaluated separately according to the user's roles, permissions, account status, and applicable subscription entitlements.

---

## 3. Password Security

Password storage and verification must follow modern password-security practices.

### 3.1 Password Hashing

The Backend must use:

`argon2`

The required password-hashing algorithm is:

`Argon2id`

Passwords must never be stored in plaintext.

### 3.2 Password Storage Rules

- Store only password hashes.
- Never log passwords.
- Never return password hashes through API responses.
- Never include passwords in audit logs.
- Never store passwords in URLs or query parameters.
- Never use reversible encryption as a replacement for password hashing.
- Use appropriate Argon2id parameters.
- Review hashing parameters as security requirements evolve.

### 3.3 Password Verification

During login:

1. Retrieve the stored password hash.
2. Verify the submitted password using Argon2.
3. Continue authentication only when verification succeeds.
4. Return a generic authentication error when credentials are invalid.

The system must avoid exposing whether an account exists through unnecessarily detailed login error messages.

### 3.4 Password Reset

Password reset must use a secure, time-limited, single-use token.

Requirements:

- Generate tokens using a cryptographically secure random generator.
- Store only token hashes in the database.
- Set a configurable expiration time.
- Prevent token reuse.
- Invalidate the token after successful use.
- Avoid revealing account existence through password-reset responses.
- Revoke or invalidate relevant existing sessions after a successful password reset according to the session security policy.

### 3.5 Password Policy

The Backend must enforce a reasonable password policy.

The exact minimum length and additional requirements must be configured and documented during implementation.

Password policy must balance security and usability.

Do not impose unnecessary complexity rules that encourage predictable passwords.

---

## 4. JWT Security

JWT is used for short-lived Access Tokens.

The Backend must use:

`jsonwebtoken`

### 4.1 Access Token Requirements

Access Tokens must:

- Be signed using a secure cryptographic algorithm.
- Have a limited expiration time.
- Be validated on protected requests.
- Include the minimum claims required for authentication.
- Never contain passwords or sensitive personal information.
- Be rejected when expired or invalid.

### 4.2 JWT Claims

The Access Token may contain standard claims such as:

| Claim | Purpose |
|---|---|
| sub | User identifier |
| iss | Token issuer |
| aud | Intended audience |
| iat | Issued-at timestamp |
| exp | Expiration timestamp |
| jti | Unique token identifier when required |

Additional claims must be limited to information genuinely required by the authentication architecture.

Do not place sensitive information inside JWT payloads.

JWT payloads are encoded, not encrypted by default.

### 4.3 JWT Verification

The Backend must verify:

- Token signature.
- Accepted signing algorithm.
- Expiration.
- Issuer when configured.
- Audience when configured.
- Required claims and claim formats.

The verification process must not accept arbitrary algorithms or insecure fallback behavior.

### 4.4 Signing Secret Management

JWT signing secrets or private keys must:

- Be stored in environment-based secret configuration.
- Never be committed to Git.
- Never be exposed to the Frontend.
- Never be written to application logs.
- Be replaceable through a controlled rotation procedure.

### 4.5 Token Expiration

Access Token lifetime must be configurable.

A short-lived Access Token is recommended.

The exact expiration duration must be selected during implementation and security review.

---

## 5. Refresh Token & Session Security

Refresh Tokens are responsible for renewing authentication sessions without requiring the user to repeatedly enter their password.

The initial architecture must use opaque, cryptographically secure random Refresh Tokens rather than requiring JWT Refresh Tokens.

### 5.1 Refresh Token Requirements

Refresh Tokens must:

- Be generated using a cryptographically secure random generator.
- Have sufficient entropy.
- Be stored as hashes in PostgreSQL.
- Never be stored in plaintext in the database.
- Have an expiration policy.
- Support rotation.
- Support revocation.
- Be associated with the relevant user session.

### 5.2 Refresh Token Rotation

Every successful Refresh Token operation must rotate the token.

General flow:

1. The client submits the current Refresh Token.
2. The Backend retrieves and verifies its stored hash.
3. The Backend checks expiration and revocation status.
4. The Backend validates the associated session and account.
5. The old token is invalidated.
6. A new Refresh Token is generated.
7. The new token hash is stored.
8. A new Access Token is issued.

The old token must not remain valid after successful rotation.

### 5.3 Reuse Detection

The system must detect attempts to reuse previously rotated Refresh Tokens.

If token reuse is detected:

- Treat the event as a potential token compromise.
- Revoke the affected token family or session according to the security policy.
- Require the user to authenticate again.
- Record the security event without logging the raw token.

### 5.4 Session Management

The Backend must support:

- Creating sessions.
- Tracking session status.
- Revoking individual sessions.
- Revoking all relevant sessions for a user.
- Handling expired sessions.
- Invalidating sessions after security-sensitive operations.

Session data must follow the database model defined in `04-database-design.md`.

### 5.5 Logout

Logout must invalidate the relevant Refresh Token and session.

If cookie-based authentication is used, the corresponding authentication cookie must also be cleared.

Deleting a client-side token alone is not sufficient to revoke a server-managed Refresh Token.

### 5.6 Session Revocation Events

Sessions may require revocation after:

- Password changes.
- Password reset.
- Account suspension.
- Account disablement.
- Detected Refresh Token reuse.
- Administrative security actions.
- Other security-sensitive events.

The exact revocation scope must be defined by the relevant business and security requirements.

---

## 6. Cookie Security

The initial authentication transport should use secure HTTP cookies for Refresh Tokens.

The final Access Token transport must be consistent with the Frontend architecture and documented API contract.

### 6.1 Cookie Requirements

Authentication cookies must use appropriate security attributes:

**HttpOnly**
- Prevents JavaScript from directly reading the cookie.

**Secure**
- Ensures cookies are transmitted only over HTTPS.

**SameSite**
- Reduces the risk of cross-site request attacks.
- The selected value must be compatible with the deployment and Frontend domain configuration.

### 6.2 Cookie Configuration

Cookie configuration must:

- Use appropriate expiration settings.
- Use the narrowest practical cookie scope.
- Avoid unnecessary domain-wide cookie exposure.
- Use secure production settings.
- Be configured consistently across login, refresh, and logout operations.

### 6.3 Cookie Parser

The Backend may use:

`cookie-parser`

This library is responsible for parsing incoming cookies.

It does not independently provide authentication or cookie security.

### 6.4 Cookie and CSRF Relationship

HttpOnly cookies protect token confidentiality from direct JavaScript access, but they do not independently prevent CSRF.

Cookie-based authentication must therefore be combined with appropriate CSRF protection.

---

## 7. Authorization & RBAC

Authorization determines what an authenticated user is permitted to do.

The system must use Role-Based Access Control with explicit permissions.

### 7.1 Authorization Architecture

The authorization system must remain separate from authentication.

Authentication answers:

"Who is the user?"

Authorization answers:

"What is this user allowed to do?"

### 7.2 Initial Roles

The initial role concepts are:

- USER
- ADMIN
- SUPER_ADMIN
- CONTENT_MANAGER
- SUPPORT

The final role-permission matrix must be defined and maintained separately.

### 7.3 Permission-Based Access

Permissions must represent specific application capabilities.

Examples:

- `users.read`
- `users.update`
- `users.manage`
- `news.read`
- `news.create`
- `news.update`
- `news.delete`
- `news.publish`
- `subscriptions.read`
- `subscriptions.manage`
- `newsletters.manage`
- `telegram.manage`

These are examples. Final permissions must reflect actual product functionality.

### 7.4 Server-Side Enforcement

Every protected operation must verify the relevant permissions on the Backend.

The Frontend must never be trusted to enforce access control.

Hiding a button or page does not prevent unauthorized API access.

### 7.5 Role and Permission Management

Only authorized administrative users may manage roles and permissions.

The system must prevent unauthorized privilege escalation.

A user must not be able to assign themselves administrative roles through public endpoints or ordinary profile updates.

### 7.6 Super Admin Protection

Super Admin operations must receive additional protection.

Requirements:

- Only authorized provisioning procedures may create Super Admin accounts.
- Public registration must never assign this role.
- Super Admin role assignments must be auditable.
- Critical administrative actions must be logged.
- Privilege escalation must require explicit authorization.

The exact Super Admin provisioning procedure must be defined before production deployment.

### 7.7 Account Status Enforcement

Authorization must consider account status.

Suspended or disabled accounts must not gain access merely because they have valid role assignments or previously issued tokens.

---

## 8. Subscription Access Control

Subscription entitlements are independent of roles and permissions.

The Backend must evaluate subscription-based access separately from administrative authorization.

### 8.1 Independent Access Dimensions

The access-control system must distinguish:

**Identity**
- The authenticated user.

**Account Status**
- Whether the account is permitted to operate.

**Roles and Permissions**
- Administrative and operational privileges.

**Subscription Entitlements**
- Access to plan-dependent product capabilities.

### 8.2 Subscription Rules

The following rules must be enforced:

- Every registered user receives a permanent Free subscription.
- Free subscriptions have no expiration date.
- Admin and Super Admin accounts also have permanent Free subscriptions.
- Administrative privileges come from RBAC, not subscription plans.
- Normal and Premium access must be determined by configured entitlements.
- Premium functionality remains outside Phase 1 implementation unless explicitly approved.

### 8.3 Entitlement Evaluation

When an endpoint requires a subscription entitlement, the Backend must:

1. Identify the authenticated user.
2. Retrieve the relevant subscription state.
3. Verify its validity.
4. Identify the applicable plan entitlements.
5. Evaluate whether the requested capability is allowed.
6. Deny access when the required entitlement is unavailable.

### 8.4 No Frontend Trust

The Frontend may use subscription information to display available features.

However, the Backend must independently evaluate entitlements on every protected operation.

### 8.5 Subscription Policy Constraints

The Backend must not assume that:

- Admin users require Premium subscriptions for administrative access.
- Normal automatically removes every Free limitation.
- Premium features are available before their business rules are defined.
- A successful payment request automatically means a valid subscription exists.

Subscription activation must follow verified payment and business rules.

---

## 9. Input Validation & Injection Protection

All untrusted input must be validated before being used by application services or database operations.

### 9.1 Validation Library

The primary validation library is:

`zod`

Validation must cover relevant:

- Request bodies.
- Query parameters.
- Path parameters.
- Headers.
- External integration payloads.

### 9.2 Validation Rules

The Backend must:

- Reject malformed requests.
- Validate expected data types.
- Enforce length restrictions.
- Validate identifier formats.
- Validate supported enum values.
- Restrict unexpected input fields where appropriate.
- Avoid unsafe assumptions about client-provided values.

### 9.3 SQL Injection Protection

The Backend must use Prisma ORM and safe parameterized database operations.

Rules:

- Do not concatenate untrusted input into SQL queries.
- Avoid unsafe raw SQL operations.
- If raw SQL is necessary, use parameterized queries.
- Validate sorting and filtering fields against explicit allowlists.

### 9.4 XSS Protection

The Backend must not assume that incoming text is safe HTML.

Rules:

- Validate and normalize relevant input.
- Avoid unnecessary HTML acceptance.
- Treat external news content as untrusted.
- Do not return executable content as trusted application markup.
- Apply appropriate output encoding in the consuming application.

The Frontend must also apply its own output-rendering protections.

### 9.5 Request Size Limits

The Backend must configure reasonable request body size limits.

Large payloads must not be accepted without a clear business requirement.

Upload-specific security requirements must be defined if file-upload functionality is introduced.

---

## 10. API Security

All API endpoints must follow the security requirements defined in this document and `05-api-design.md`.

### 10.1 Protected Endpoints

Protected endpoints must use the appropriate authentication and authorization middleware.

The required access policy must be explicitly defined for each endpoint.

### 10.2 Public Endpoints

Public endpoints must expose only the information required by their purpose.

Public access does not mean unrestricted access.

Rate limiting, validation, and data exposure controls must still apply.

### 10.3 Resource Ownership

The Backend must verify resource ownership whenever an operation is restricted to a user's own resources.

Examples:

- User profile updates.
- User session management.
- Subscription history.
- Order retrieval.
- Payment history.
- Telegram account connections.

A user must never access another user's private resources by changing a resource identifier.

### 10.4 Sensitive Data Exposure

API responses must never expose:

- Password hashes.
- Refresh Token hashes.
- Password reset tokens.
- Email verification tokens.
- JWT signing secrets.
- Internal environment variables.
- Database credentials.
- Private integration credentials.
- Sensitive internal system information.

### 10.5 HTTP Security Headers

The Backend must use:

`helmet`

Helmet must be configured with appropriate security headers.

Configuration must be reviewed for compatibility with the Frontend, API, and deployment environment.

### 10.6 HTTPS

Production communication must use HTTPS.

Sensitive authentication credentials and private application data must never be transmitted over unencrypted production HTTP connections.

---

## 11. Rate Limiting & Brute Force Protection

The Backend must limit repeated requests to reduce abuse and automated attacks.

### 11.1 Rate Limiting Library

The initial implementation must use:

`express-rate-limit`

Redis is not required for Phase 1.

### 11.2 Sensitive Endpoints

Rate limiting must be applied to:

- Login.
- Registration.
- Password reset requests.
- Password reset confirmation.
- Email verification.
- Token refresh.
- Other sensitive authentication operations.

### 11.3 Public Endpoints

Public endpoints that may be abused or generate expensive operations must also be protected.

### 11.4 Rate Limit Configuration

Rate limits must be configurable.

The following parameters must be configurable rather than scattered as hardcoded values:

- Maximum request count.
- Time window.
- Relevant endpoint groups.
- Response behavior.
- Environment-specific configuration.

Exact thresholds must be selected during implementation and security review.

### 11.5 Brute Force Protection

The authentication system must protect against repeated credential-guessing attempts.

Possible mechanisms include:

- Endpoint rate limiting.
- Progressive request restrictions.
- Temporary account protection when justified.
- Security event logging.
- Generic authentication error messages.

Permanent account lockout must not be used carelessly because it can be abused to deny service to legitimate users.

### 11.6 Proxy and Deployment Considerations

Rate limiting must account for the deployment architecture.

When the application runs behind Nginx or another trusted reverse proxy, Express proxy configuration must be reviewed carefully.

The Backend must trust forwarded client IP information only from trusted proxies.

Incorrect proxy configuration must not allow clients to bypass rate limits by manipulating forwarded headers.

### 11.7 Future Distributed Rate Limiting

If the system later runs multiple Backend instances, shared rate-limit storage may become necessary.

Redis may be introduced at that stage if required.

It is not part of the initial Phase 1 requirement.

---

## 12. CORS & CSRF Protection

Cross-Origin Resource Sharing and Cross-Site Request Forgery protections must be configured according to the Frontend and authentication transport architecture.

### 12.1 CORS

CORS must use an explicit origin allowlist.

Rules:

- Do not use unrestricted origins in production.
- Do not combine wildcard origins with credentialed requests.
- Allow only required HTTP methods.
- Allow only required request headers.
- Enable credentials only when required by the authentication transport.
- Keep development and production origins configurable.

### 12.2 CSRF

CSRF protection is required when browser authentication relies on automatically attached credentials, particularly cookies.

The Backend must implement a suitable CSRF defense for the selected authentication architecture.

Possible mechanisms include:

- CSRF tokens.
- Appropriate SameSite cookie configuration.
- Origin and Referer validation where applicable.

No single mechanism should be assumed to replace the complete CSRF security policy.

### 12.3 State-Changing Requests

Sensitive state-changing operations must be protected against unauthorized cross-site requests.

This includes relevant:

- POST requests.
- PUT requests.
- PATCH requests.
- DELETE requests.

### 12.4 Authentication Architecture Compatibility

The final CORS and CSRF configuration must be coordinated with the Frontend origin and cookie configuration.

The implementation must document the required client behavior in `api-integration-guide.md`.

---

## 13. Data Protection

The Backend must protect personal, financial, authentication, and operational data.

### 13.1 Sensitive Data Classification

Sensitive information includes:

- User passwords.
- Authentication tokens.
- Session identifiers.
- Password reset tokens.
- Email verification tokens.
- Payment-related identifiers.
- Private integration credentials.
- Personal user information.
- Internal administrative data.

### 13.2 Data Storage

Rules:

- Store passwords only as secure hashes.
- Store Refresh Tokens and other sensitive verification tokens as hashes.
- Avoid storing unnecessary personal information.
- Restrict access to sensitive database records.
- Use appropriate database permissions.
- Keep secrets outside source code and version control.

### 13.3 Data Transmission

Production API communication must use HTTPS.

External service communication must use secure transport whenever supported.

### 13.4 Payment Data

The application must not store raw payment card numbers, CVV values, or other sensitive card authentication data.

Payment provider integration must follow the selected provider's security requirements.

The payment provider remains undecided.

### 13.5 Data Retention

Sensitive records must follow documented retention and deletion policies.

Exact retention periods and data deletion requirements remain subject to future product, legal, and operational decisions.

### 13.6 Backup Protection

Database backups must be protected against unauthorized access.

Backup files must not be publicly accessible.

Access to backup storage must be restricted.

Encryption and retention policies must be defined for the production deployment.

---

## 14. External Integrations Security

The Backend communicates with external systems such as:

- Telegram Bot API.
- n8n.
- AI providers.
- External news sources.
- Payment providers in the future.

All external integrations must follow secure communication and credential-management practices.

### 14.1 API Credentials

External API keys and credentials must:

- Be stored in environment-based secret configuration.
- Never be committed to Git.
- Never be exposed through public API responses.
- Never be written to application logs.
- Be replaceable through a controlled rotation process.

### 14.2 Telegram Security

Telegram integration must:

- Protect the Telegram Bot Token.
- Validate incoming webhook requests using the supported Telegram webhook verification mechanism.
- Avoid exposing bot credentials to the Frontend.
- Validate incoming update payloads.
- Prevent unauthorized administrative Telegram operations.
- Log relevant security events without exposing secrets.

### 14.3 n8n Security

Communication between the Backend and n8n must use an authenticated and controlled integration mechanism.

Requirements:

- Protect webhook endpoints.
- Validate incoming webhook authentication.
- Use secrets or signed verification mechanisms where appropriate.
- Validate payload structure.
- Prevent unauthorized workflow execution.
- Avoid exposing internal automation endpoints publicly without protection.

### 14.4 AI Provider Security

AI provider credentials must remain on the Backend.

Requirements:

- Never expose provider API keys to the Frontend.
- Validate data sent to external AI providers.
- Avoid sending unnecessary personal information.
- Handle provider errors safely.
- Apply request timeouts and appropriate resource limits.
- Treat AI-generated content as untrusted input.

### 14.5 External News Sources

External news content must be treated as untrusted.

The Backend must:

- Validate external response structures.
- Avoid blindly executing or trusting external content.
- Sanitize content where required by its eventual rendering context.
- Handle malformed responses safely.
- Apply reasonable request timeouts.
- Avoid unrestricted outbound requests based on arbitrary user-provided URLs.

### 14.6 Future Payment Integration

Payment provider integration must use secure server-side communication.

Requirements:

- Verify payment results with the provider when supported.
- Do not trust payment success information supplied only by the Frontend.
- Validate payment amounts and currencies against the original order.
- Verify provider transaction identifiers.
- Protect webhook endpoints.
- Apply idempotency.
- Prevent multiple subscription activations for a single paid order.

Payment provider-specific security requirements must be added when a provider is selected.

---

## 15. Logging & Audit Security

The Backend must maintain sufficient security logs for troubleshooting, incident investigation, and administrative accountability.

### 15.1 Security Events

Relevant security events include:

- Successful authentication.
- Failed authentication.
- Logout.
- Refresh Token rotation.
- Refresh Token reuse detection.
- Password changes.
- Password reset completion.
- Email verification.
- Account suspension or disablement.
- Role assignments and changes.
- Permission changes.
- Administrative actions.
- Sensitive access-control failures.
- External integration security failures.

### 15.2 Audit Logging

Important administrative and security-sensitive actions must be recorded.

Audit records should include:

- Actor identifier.
- Action.
- Target resource where applicable.
- Timestamp.
- Outcome.
- Request identifier.
- Relevant contextual information.

The audit model must follow `04-database-design.md`.

### 15.3 Sensitive Information Exclusion

Logs must never contain:

- Plaintext passwords.
- Raw Refresh Tokens.
- Password reset tokens.
- Email verification tokens.
- JWT signing secrets.
- API keys.
- Payment card security information.
- Full sensitive authentication payloads.

Sensitive values must be redacted or excluded.

### 15.4 Request Identification

Each API request should have a traceable request identifier.

The identifier must be included in relevant application logs and standardized error responses.

### 15.5 Logging Access

Access to security and audit logs must be restricted to authorized users and system components.

Audit records must not be editable through ordinary user-facing APIs.

---

## 16. Environment & Secrets Management

All security-sensitive configuration must be managed outside the source code.

### 16.1 Environment Variables

The Backend must use environment variables for configuration such as:

- Database credentials.
- JWT signing secrets or keys.
- Authentication configuration.
- External API credentials.
- Telegram Bot Token.
- n8n integration secrets.
- CORS allowed origins.
- Cookie settings.
- Application environment.
- Other sensitive configuration values.

### 16.2 Secret Management Rules

- Never commit real secrets to Git.
- Never hardcode production credentials.
- Never expose secrets to the Frontend.
- Never log secret values.
- Use separate credentials for development and production.
- Rotate credentials when compromised or when required by policy.
- Restrict access to production secrets.

### 16.3 Environment Files

The project may use:

- `.env`
- `.env.example`

Rules:

- Real `.env` files must be excluded from Git.
- `.env.example` must contain placeholders only.
- Required environment variables must be validated during application startup.
- Missing critical secrets must prevent unsafe application startup.

### 16.4 Production Configuration

Production must use secure configuration defaults.

Examples:

- HTTPS.
- Secure cookies.
- Restricted CORS origins.
- Production JWT secrets.
- Restricted database access.
- Appropriate logging levels.
- Disabled development-only debugging features.

### 16.5 Secret Rotation

The system must support controlled replacement of sensitive credentials.

Rotation procedures must account for dependent services and active sessions where applicable.

---

## 17. Security Testing & Best Practices

Security must be tested throughout development rather than treated as a final deployment task.

### 17.1 Authentication Testing

Tests must cover:

- Valid login.
- Invalid credentials.
- Expired Access Tokens.
- Invalid JWT signatures.
- Missing authentication.
- Disabled accounts.
- Suspended accounts.
- Invalid Refresh Tokens.
- Refresh Token rotation.
- Refresh Token reuse detection.
- Session revocation.
- Password reset token expiration.
- Password reset token reuse prevention.

### 17.2 Authorization Testing

Tests must verify:

- Users cannot access protected resources without authentication.
- Users cannot perform operations without required permissions.
- Users cannot access other users' private resources.
- Administrative operations require appropriate permissions.
- Public registration cannot create administrative accounts.
- Subscription entitlements are enforced independently of roles.
- Admin privileges do not depend on paid subscription plans.

### 17.3 Input Security Testing

Tests must cover:

- Invalid request bodies.
- Invalid query parameters.
- Invalid path parameters.
- Unexpected input fields.
- Oversized requests.
- Malformed external integration payloads.
- Unsafe sorting and filtering values.
- Common injection attempts.

### 17.4 API Security Testing

Tests must cover:

- Rate-limit behavior.
- CORS configuration.
- CSRF protection.
- Sensitive data exposure.
- Error response consistency.
- Resource ownership checks.
- Unauthorized administrative access.

### 17.5 Integration Security Testing

Tests must cover:

- Invalid Telegram webhook requests.
- Invalid n8n webhook authentication.
- External provider failures.
- Invalid external payloads.
- Payment verification failures when payment integration is introduced.
- Idempotency behavior for sensitive operations.

### 17.6 Dependency Security

The project must maintain reasonable dependency security practices.

Requirements:

- Use maintained package versions.
- Review dependency security advisories.
- Avoid unnecessary dependencies.
- Update vulnerable dependencies.
- Review major dependency changes before adoption.

### 17.7 Security Review

Security-sensitive changes must receive additional review before being considered complete.

Examples:

- Authentication changes.
- Authorization changes.
- Role and permission changes.
- Session lifecycle changes.
- Payment operations.
- Webhook authentication.
- Secret-management changes.
- Database changes involving sensitive information.

---

## 18. Security Implementation Scope

### 18.1 Phase 1 Security Requirements

The initial implementation must include:

- Secure password hashing with Argon2id.
- JWT-based short-lived Access Tokens.
- Opaque Refresh Tokens.
- Refresh Token hashing and rotation.
- Session management and revocation.
- Secure cookie configuration where cookie-based transport is used.
- Authentication and authorization middleware.
- RBAC and permission enforcement.
- Subscription entitlement enforcement.
- Zod input validation.
- Prisma-based safe database access.
- Helmet security headers.
- Configurable CORS.
- Appropriate CSRF protection.
- Rate limiting for sensitive endpoints.
- Secure error handling.
- Security event and audit logging.
- Environment-based secret management.
- HTTPS in production.
- Security-focused tests.

### 18.2 Explicitly Excluded from Phase 1

The following must not be introduced without a justified requirement and approval:

- Redis-based session storage.
- Redis-based distributed rate limiting.
- BullMQ.
- Complex distributed authentication infrastructure.
- Microservices-based security architecture.
- Unnecessary third-party authentication frameworks.
- Advanced multi-factor authentication infrastructure unless explicitly approved.

The architecture should remain extensible for future security improvements.

### 18.3 Implementation Responsibility

Claude Code is responsible for implementing the security requirements in this document.

During implementation, Claude Code must:

1. Review the existing architecture and business rules.
2. Review the approved technology stack.
3. Follow the database design for sessions, tokens, roles, and permissions.
4. Implement security middleware and policies.
5. Apply security rules consistently across relevant modules.
6. Add security-focused tests.
7. Document security-sensitive API behavior in `api-integration-guide.md`.
8. Identify unresolved security decisions.
9. Report any deviation from the established security architecture.

Claude Code must not silently weaken security requirements or introduce new security-sensitive product behavior.

Any significant security architecture change must be documented and reviewed.

---

## 19. Decisions & Items Requiring Future Definition

The following items remain configurable or require future decisions:

| Item | Current Status |
|---|---|
| Password hashing | Argon2id |
| Access Token format | JWT |
| Access Token lifetime | Configurable, short-lived |
| JWT signing algorithm | To be selected and explicitly configured |
| JWT issuer and audience | To be configured |
| Refresh Token format | Opaque random token |
| Refresh Token storage | Hashed in PostgreSQL |
| Refresh Token rotation | Required |
| Refresh Token reuse detection | Required |
| Session management | PostgreSQL-based |
| Refresh Token cookie | HttpOnly, Secure in production, appropriate SameSite |
| Access Token transport | To be finalized with Frontend architecture |
| Cookie domain and scope | Deployment configuration |
| CSRF implementation | To be finalized with authentication transport |
| CORS origins | Environment configuration |
| Rate-limit thresholds | Configurable |
| Account lockout policy | To be defined |
| Password policy | To be finalized |
| Super Admin provisioning | Secure procedure to be defined |
| Role-permission matrix | To be finalized |
| Subscription entitlement rules | Defined by business requirements |
| Telegram webhook verification | Required |
| n8n webhook authentication | Required |
| Payment provider security | Future decision |
| Backup encryption and retention | Production policy to be defined |
| Security incident response | Future operational policy |

These decisions must be finalized before the relevant production functionality is released.

---

**Document Status:** Initial Security Specification

**Related Documents:**
- `00-project-overview.md`
- `01-business-logic.md`
- `02-system-architecture.md`
- `03-technology-stack.md`
- `04-database-design.md`
- `05-api-design.md`
- `07-development-rules.md`
- `api-integration-guide.md`