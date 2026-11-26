# 04 — Database Design

## 1. Database Overview

This document defines the database structure, entities, relationships, constraints, and data integrity rules for the News Platform Backend.

The primary database is PostgreSQL, and Prisma ORM is used for database access and schema management.

The database design must support:

- User account management.
- Authentication and session management.
- Role-Based Access Control (RBAC).
- Subscription plans and user subscriptions.
- Subscription entitlements and limitations.
- Orders and payments.
- News collection and management.
- Shared AI processing.
- Newsletter management and delivery tracking.
- Telegram integration.
- Future platform expansion.

### 1.1 Database Design Principles

The database must follow these principles:

1. Referential Integrity: All relationships must be protected by foreign keys.
2. Normalization: Avoid unnecessary duplication of data.
3. Data Consistency: Use appropriate constraints and transactions.
4. Historical Data: Preserve important business history.
5. Separation of Concerns: Keep unrelated business entities separate.
6. Scalability: Design entities to support future growth.
7. Security: Never store plain-text passwords or authentication tokens.
8. Maintainability: Use consistent naming conventions and clear relationships.

### 1.2 Naming Conventions

- Use `snake_case` for database table and column names.
- Use plural names for database tables.
- Use UUID identifiers for primary keys.
- Use `created_at` and `updated_at` for timestamps where appropriate.
- Use explicit foreign key names.
- Use database constraints for data integrity.

Prisma models may use PascalCase while mapping to snake_case database tables and columns.

### 1.3 Common Fields

The following fields should be used where appropriate:

| Field | Type | Description |
|---|---|---|
| id | UUID | Primary identifier |
| created_at | TIMESTAMPTZ | Record creation time |
| updated_at | TIMESTAMPTZ | Last update time |

Not every table requires every common field. Historical and immutable records may require different update policies.

---

## 2. User Management

### 2.1 users

Stores the primary account information for all platform users.

| Field | Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | User identifier |
| first_name | VARCHAR | NULL | First name |
| last_name | VARCHAR | NULL | Last name |
| email | VARCHAR | UNIQUE, NOT NULL | User email |
| password_hash | VARCHAR | NOT NULL | Argon2id password hash |
| status | VARCHAR | NOT NULL | Account status |
| email_verified_at | TIMESTAMPTZ | NULL | Email verification time |
| last_login_at | TIMESTAMPTZ | NULL | Last successful login |
| created_at | TIMESTAMPTZ | NOT NULL | Creation time |
| updated_at | TIMESTAMPTZ | NOT NULL | Last update time |

Suggested account statuses:

- ACTIVE
- PENDING_VERIFICATION
- SUSPENDED
- DISABLED

Rules:

- Email addresses must be unique.
- Passwords must be stored as secure hashes.
- Account status must be validated before protected operations.
- User deletion must not automatically delete financial or historical records.
- Administrative roles must not be inferred from subscription plans.

### 2.2 User Relationships

- One User can have multiple Sessions.
- One User can have multiple Refresh Tokens through Sessions.
- One User can have multiple Roles.
- One User can have multiple Subscriptions over time.
- One User can create multiple Orders.
- One User can have multiple Telegram Connections.
- One User can have multiple Newsletter Delivery Records.

---

## 3. Authentication & Session Management

Authentication data must be separated from general user profile information.

### 3.1 user_sessions

Stores authenticated user sessions and device information.

| Field | Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Session identifier |
| user_id | UUID | FK, NOT NULL | Related user |
| device_name | VARCHAR | NULL | Device description |
| ip_address | INET | NULL | Session IP address |
| user_agent | TEXT | NULL | Client user agent |
| status | VARCHAR | NOT NULL | Session status |
| expires_at | TIMESTAMPTZ | NOT NULL | Session expiration |
| revoked_at | TIMESTAMPTZ | NULL | Session revocation |
| created_at | TIMESTAMPTZ | NOT NULL | Creation time |
| updated_at | TIMESTAMPTZ | NOT NULL | Last update |

Relationship:

- `users.id` → `user_sessions.user_id`
- One User has many Sessions.
- Each Session belongs to one User.

### 3.2 refresh_tokens

Stores hashed refresh token records.

| Field | Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Token identifier |
| session_id | UUID | FK, NOT NULL | Related session |
| token_hash | VARCHAR | UNIQUE, NOT NULL | Hashed refresh token |
| token_family_id | UUID | NOT NULL | Token rotation family |
| expires_at | TIMESTAMPTZ | NOT NULL | Expiration |
| revoked_at | TIMESTAMPTZ | NULL | Revocation time |
| replaced_by_token_id | UUID | FK, NULL | Replacement token |
| created_at | TIMESTAMPTZ | NOT NULL | Creation time |

Relationships:

- `user_sessions.id` → `refresh_tokens.session_id`
- One Session can have multiple Refresh Token records over time.
- Each Refresh Token belongs to one Session.
- `refresh_tokens.id` → `refresh_tokens.replaced_by_token_id` represents token replacement history.

Rules:

- Never store plain-text refresh tokens.
- Refresh tokens must be rotated securely.
- Revoked tokens must never be accepted again.
- Reuse detection must be considered for token rotation.
- Token expiration and session expiration must both be checked.

### 3.3 email_verification_tokens

Stores email verification tokens.

| Field | Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Token identifier |
| user_id | UUID | FK, NOT NULL | Related user |
| token_hash | VARCHAR | UNIQUE, NOT NULL | Hashed token |
| expires_at | TIMESTAMPTZ | NOT NULL | Expiration |
| used_at | TIMESTAMPTZ | NULL | Usage time |
| created_at | TIMESTAMPTZ | NOT NULL | Creation time |

Relationship:

- `users.id` → `email_verification_tokens.user_id`
- One User can have multiple verification token records over time.

### 3.4 password_reset_tokens

Stores password recovery tokens.

| Field | Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Token identifier |
| user_id | UUID | FK, NOT NULL | Related user |
| token_hash | VARCHAR | UNIQUE, NOT NULL | Hashed token |
| expires_at | TIMESTAMPTZ | NOT NULL | Expiration |
| used_at | TIMESTAMPTZ | NULL | Usage time |
| created_at | TIMESTAMPTZ | NOT NULL | Creation time |

Relationship:

- `users.id` → `password_reset_tokens.user_id`
- One User can have multiple password reset records over time.

---

## 4. Roles & Permissions (RBAC)

Roles and permissions must be independent of subscription plans.

### 4.1 roles

Stores system roles.

| Field | Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Role identifier |
| name | VARCHAR | UNIQUE, NOT NULL | Role name |
| description | TEXT | NULL | Role description |
| is_system | BOOLEAN | NOT NULL | System-defined role |
| created_at | TIMESTAMPTZ | NOT NULL | Creation time |
| updated_at | TIMESTAMPTZ | NOT NULL | Last update |

Initial roles:

- USER
- ADMIN
- SUPER_ADMIN
- CONTENT_MANAGER
- SUPPORT

These roles are initial definitions. Their exact permissions must be defined separately.

### 4.2 permissions

Stores individual system permissions.

| Field | Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Permission identifier |
| name | VARCHAR | UNIQUE, NOT NULL | Permission name |
| description | TEXT | NULL | Permission description |
| module | VARCHAR | NOT NULL | Related module |
| created_at | TIMESTAMPTZ | NOT NULL | Creation time |

Examples:

- users.read
- users.update
- users.suspend
- news.create
- news.update
- news.delete
- subscriptions.read
- subscriptions.manage
- orders.read
- payments.read

The final permission list must be defined according to actual backend operations.

### 4.3 user_roles

Many-to-many relationship between users and roles.

| Field | Type | Constraints | Description |
|---|---|---|---|
| user_id | UUID | PK, FK | Related user |
| role_id | UUID | PK, FK | Related role |
| assigned_by | UUID | FK, NULL | Assigning administrator |
| assigned_at | TIMESTAMPTZ | NOT NULL | Assignment time |

Relationships:

- `users.id` → `user_roles.user_id`
- `roles.id` → `user_roles.role_id`
- One User can have multiple Roles.
- One Role can belong to multiple Users.

Composite primary key:

`(user_id, role_id)`

### 4.4 role_permissions

Many-to-many relationship between roles and permissions.

| Field | Type | Constraints | Description |
|---|---|---|---|
| role_id | UUID | PK, FK | Related role |
| permission_id | UUID | PK, FK | Related permission |
| created_at | TIMESTAMPTZ | NOT NULL | Creation time |

Relationships:

- `roles.id` → `role_permissions.role_id`
- `permissions.id` → `role_permissions.permission_id`

Composite primary key:

`(role_id, permission_id)`

Rules:

- Administrative access must be granted through roles and permissions.
- Subscription plans must never grant administrative permissions.
- Role assignment must be protected by authorization checks.
- Super Admin privileges must be protected against unauthorized modification.

---

## 5. Subscription Plan Management

Subscription plans define the commercial packages available on the platform.

### 5.1 subscription_plans

Stores subscription plan definitions.

| Field | Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Plan identifier |
| code | VARCHAR | UNIQUE, NOT NULL | Stable plan code |
| name | VARCHAR | NOT NULL | Display name |
| description | TEXT | NULL | Plan description |
| price | DECIMAL(12,2) | NOT NULL | Current plan price |
| currency | VARCHAR(3) | NOT NULL | Currency code |
| billing_interval | VARCHAR | NOT NULL | Billing interval |
| is_active | BOOLEAN | NOT NULL | Availability |
| created_at | TIMESTAMPTZ | NOT NULL | Creation time |
| updated_at | TIMESTAMPTZ | NOT NULL | Last update |

Initial plans:

- FREE
- NORMAL
- PREMIUM

Rules:

- Plan codes must be unique.
- Plan definitions must be independent of user accounts.
- Deactivating a plan must not delete existing subscription history.
- Plan prices may change over time.
- Orders must preserve the price and plan details that were valid when the order was created.

Initial commercial policy:

- FREE: No expiration and no purchase required.
- NORMAL: Paid subscription with a defined billing period.
- PREMIUM: Future commercial plan; its features and pricing are not yet defined.

The exact NORMAL limitations and PREMIUM features remain subject to product decisions.

---

## 6. Subscription Entitlements

Entitlements define the features and usage limitations associated with subscription plans.

### 6.1 entitlements

Stores available platform features and limits.

| Field | Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Entitlement identifier |
| code | VARCHAR | UNIQUE, NOT NULL | Stable entitlement code |
| name | VARCHAR | NOT NULL | Display name |
| description | TEXT | NULL | Description |
| value_type | VARCHAR | NOT NULL | BOOLEAN, INTEGER, STRING, JSON |
| created_at | TIMESTAMPTZ | NOT NULL | Creation time |
| updated_at | TIMESTAMPTZ | NOT NULL | Last update |

Examples:

- advanced_search
- daily_request_limit
- saved_articles_limit
- export_enabled

These are examples, not finalized product features.

### 6.2 plan_entitlements

Connects subscription plans to their available entitlements.

| Field | Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Record identifier |
| plan_id | UUID | FK, NOT NULL | Related plan |
| entitlement_id | UUID | FK, NOT NULL | Related entitlement |
| value | JSONB | NOT NULL | Configured entitlement value |
| created_at | TIMESTAMPTZ | NOT NULL | Creation time |
| updated_at | TIMESTAMPTZ | NOT NULL | Last update |

Relationships:

- `subscription_plans.id` → `plan_entitlements.plan_id`
- `entitlements.id` → `plan_entitlements.entitlement_id`
- One Plan can have multiple Entitlements.
- One Entitlement can be assigned to multiple Plans.

Unique constraint:

`(plan_id, entitlement_id)`

Rules:

- Entitlements must be evaluated by backend services.
- Client-side checks are not sufficient for access enforcement.
- Entitlement values must be validated according to their value type.
- Changing a plan entitlement must not silently modify historical order information.

---

## 7. User Subscriptions

### 7.1 subscriptions

Stores individual subscription periods for users.

Each subscription record represents one subscription period or one assigned plan period.

| Field | Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Subscription identifier |
| user_id | UUID | FK, NOT NULL | Related user |
| plan_id | UUID | FK, NOT NULL | Related plan |
| order_id | UUID | FK, NULL, UNIQUE | Related purchase order |
| status | VARCHAR | NOT NULL | Subscription status |
| starts_at | TIMESTAMPTZ | NOT NULL | Start time |
| ends_at | TIMESTAMPTZ | NULL | Expiration time |
| canceled_at | TIMESTAMPTZ | NULL | Cancellation time |
| created_at | TIMESTAMPTZ | NOT NULL | Creation time |
| updated_at | TIMESTAMPTZ | NOT NULL | Last update |

Relationships:

- `users.id` → `subscriptions.user_id`
- `subscription_plans.id` → `subscriptions.plan_id`
- `orders.id` → `subscriptions.order_id`

Cardinality:

- One User can have multiple Subscription records over time.
- One Plan can be associated with multiple Subscriptions.
- One paid Order can create at most one Subscription record.
- A default Free subscription does not require an Order.

Suggested statuses:

- ACTIVE
- EXPIRED
- CANCELED
- PENDING
- SUSPENDED

### 7.2 Free Subscription Policy

Every newly registered user must receive a default FREE subscription.

Rules:

1. The FREE subscription is assigned automatically during registration.
2. The FREE subscription has no expiration date.
3. `ends_at` must be NULL for a permanent FREE subscription.
4. A FREE subscription does not require an Order or Payment.
5. FREE access is determined by the plan's entitlements.
6. The FREE subscription must remain independent of administrative roles.

Admin and Super Admin accounts must also have permanent FREE subscriptions.

Their administrative access comes from RBAC, not from their FREE subscription.

### 7.3 Paid Subscription Policy

NORMAL and future PREMIUM subscriptions are time-based subscriptions.

Rules:

- Paid subscriptions must have a defined start and expiration time.
- A paid subscription must only become active after successful payment verification or an explicitly authorized administrative action.
- Expired subscriptions must no longer provide paid entitlements.
- Previous subscription records must be preserved.
- Renewal must preserve subscription history.
- A failed payment must never activate a paid subscription.

### 7.4 Subscription History

The `subscriptions` table itself preserves historical subscription periods.

A separate subscription history table is not required initially unless a more detailed audit trail becomes necessary.

Changes such as cancellation, suspension, and administrative overrides must be recorded through an appropriate audit mechanism.

### 7.5 Active Subscription Rules

The application must prevent conflicting active paid subscriptions for the same user.

Requirements:

- A user must have one effective subscription at a time.
- The system must define a consistent transition process between plans.
- Renewal must not create overlapping active periods unintentionally.
- Subscription changes must use database transactions.
- Subscription status and date validity must both be checked.

The exact implementation of active-subscription uniqueness must be verified against PostgreSQL and Prisma capabilities. Database constraints and application-level transactional checks must work together.

---

## 8. Orders Management

Orders represent purchase requests for subscription plans.

Orders and subscriptions must remain separate entities.

### 8.1 orders

Stores subscription purchase and renewal orders.

| Field | Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Order identifier |
| order_number | VARCHAR | UNIQUE, NOT NULL | Human-readable order number |
| user_id | UUID | FK, NOT NULL | Ordering user |
| plan_id | UUID | FK, NOT NULL | Selected plan |
| status | VARCHAR | NOT NULL | Order status |
| amount | DECIMAL(12,2) | NOT NULL | Order amount |
| currency | VARCHAR(3) | NOT NULL | Currency code |
| billing_interval | VARCHAR | NOT NULL | Purchased billing interval |
| plan_snapshot | JSONB | NOT NULL | Relevant plan details at purchase time |
| expires_at | TIMESTAMPTZ | NULL | Order expiration |
| paid_at | TIMESTAMPTZ | NULL | Successful payment time |
| created_at | TIMESTAMPTZ | NOT NULL | Creation time |
| updated_at | TIMESTAMPTZ | NOT NULL | Last update |

Relationships:

- `users.id` → `orders.user_id`
- `subscription_plans.id` → `orders.plan_id`
- One User can create multiple Orders.
- One Plan can appear in multiple Orders.
- One Order can have multiple Payment attempts.
- One paid Order can create at most one Subscription.

Suggested order statuses:

- PENDING
- AWAITING_PAYMENT
- PAID
- FAILED
- CANCELED
- EXPIRED
- REFUNDED

Rules:

- Every order must belong to one user.
- Every order must reference a valid plan.
- Order amount and currency must be preserved.
- Plan price changes must not modify existing orders.
- Failed or expired orders must not activate subscriptions.
- Free subscriptions must not require purchase orders.

The plan snapshot must preserve the relevant commercial details at the time of purchase, not replace the relational reference to the plan.

---

## 9. Payments Management

Payments represent payment attempts and their results.

A payment is not the same as an order.

### 9.1 payments

Stores payment attempts associated with orders.

| Field | Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Payment identifier |
| order_id | UUID | FK, NOT NULL | Related order |
| provider | VARCHAR | NOT NULL | Payment provider |
| provider_transaction_id | VARCHAR | NULL | External transaction identifier |
| amount | DECIMAL(12,2) | NOT NULL | Payment amount |
| currency | VARCHAR(3) | NOT NULL | Currency code |
| status | VARCHAR | NOT NULL | Payment status |
| idempotency_key | VARCHAR | UNIQUE, NULL | Duplicate request protection |
| paid_at | TIMESTAMPTZ | NULL | Successful payment time |
| failed_at | TIMESTAMPTZ | NULL | Failure time |
| created_at | TIMESTAMPTZ | NOT NULL | Creation time |
| updated_at | TIMESTAMPTZ | NOT NULL | Last update |

Relationships:

- `orders.id` → `payments.order_id`
- One Order can have multiple Payment attempts.
- Each Payment belongs to one Order.

Suggested payment statuses:

- PENDING
- PROCESSING
- SUCCEEDED
- FAILED
- CANCELED
- REFUNDED

Rules:

- Payment results must be verified server-side.
- Never trust client-side payment success messages.
- Payment callbacks must be validated.
- Duplicate payment callbacks must not create duplicate subscriptions.
- A successful payment must be associated with the correct order and amount.
- Payment history must be preserved.
- Refund handling must be considered separately from subscription cancellation.

The payment provider and gateway implementation remain TBD.

The database must support future gateway integration without coupling orders to a specific provider.

---

## 10. News Management

### 10.1 news_sources

Stores news source information.

| Field | Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Source identifier |
| name | VARCHAR | NOT NULL | Source name |
| website_url | TEXT | NULL | Source website |
| feed_url | TEXT | NULL | RSS or feed URL |
| source_type | VARCHAR | NOT NULL | Source type |
| is_active | BOOLEAN | NOT NULL | Source status |
| created_at | TIMESTAMPTZ | NOT NULL | Creation time |
| updated_at | TIMESTAMPTZ | NOT NULL | Last update |

### 10.2 news_articles

Stores collected news articles.

| Field | Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Article identifier |
| source_id | UUID | FK, NOT NULL | Original source |
| external_id | VARCHAR | NULL | External source identifier |
| title | TEXT | NOT NULL | Article title |
| original_url | TEXT | UNIQUE, NOT NULL | Original article URL |
| canonical_url | TEXT | NULL | Normalized URL |
| content | TEXT | NULL | Extracted content |
| author | VARCHAR | NULL | Article author |
| language | VARCHAR | NULL | Article language |
| published_at | TIMESTAMPTZ | NULL | Original publication time |
| collected_at | TIMESTAMPTZ | NOT NULL | Collection time |
| status | VARCHAR | NOT NULL | Article status |
| created_at | TIMESTAMPTZ | NOT NULL | Creation time |
| updated_at | TIMESTAMPTZ | NOT NULL | Last update |

Relationships:

- `news_sources.id` → `news_articles.source_id`
- One News Source can provide multiple News Articles.
- Each News Article belongs to one primary News Source.

Rules:

- Use unique constraints and duplicate-detection logic.
- Preserve the original source URL.
- Do not delete articles simply because their source becomes inactive.
- Canonical URL normalization must be handled consistently.

### 10.3 categories

Stores news categories.

| Field | Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Category identifier |
| name | VARCHAR | NOT NULL | Category name |
| slug | VARCHAR | UNIQUE, NOT NULL | URL-friendly identifier |
| description | TEXT | NULL | Description |
| created_at | TIMESTAMPTZ | NOT NULL | Creation time |
| updated_at | TIMESTAMPTZ | NOT NULL | Last update |

### 10.4 tags

Stores reusable news tags.

| Field | Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Tag identifier |
| name | VARCHAR | NOT NULL | Tag name |
| slug | VARCHAR | UNIQUE, NOT NULL | URL-friendly identifier |
| created_at | TIMESTAMPTZ | NOT NULL | Creation time |

### 10.5 news_categories

Junction table between news articles and categories.

| Field | Type | Constraints | Description |
|---|---|---|---|
| news_id | UUID | PK, FK | Related article |
| category_id | UUID | PK, FK | Related category |

Relationships:

- `news_articles.id` → `news_categories.news_id`
- `categories.id` → `news_categories.category_id`

Cardinality:

- One Article can have multiple Categories.
- One Category can contain multiple Articles.

Composite primary key:

`(news_id, category_id)`

### 10.6 news_tags

Junction table between news articles and tags.

| Field | Type | Constraints | Description |
|---|---|---|---|
| news_id | UUID | PK, FK | Related article |
| tag_id | UUID | PK, FK | Related tag |

Relationships:

- `news_articles.id` → `news_tags.news_id`
- `tags.id` → `news_tags.tag_id`

Cardinality:

- One Article can have multiple Tags.
- One Tag can belong to multiple Articles.

Composite primary key:

`(news_id, tag_id)`

---

## 11. AI Processing

AI processing must be shared across the platform.

Each article should be processed once for a given processing version and processing configuration, rather than independently for every user.

### 11.1 ai_processing_records

Stores AI processing operations.

| Field | Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Processing identifier |
| news_id | UUID | FK, NOT NULL | Related article |
| processing_type | VARCHAR | NOT NULL | Processing type |
| provider | VARCHAR | NULL | AI provider |
| model | VARCHAR | NULL | AI model |
| processing_version | VARCHAR | NOT NULL | Processing version |
| status | VARCHAR | NOT NULL | Processing status |
| started_at | TIMESTAMPTZ | NULL | Start time |
| completed_at | TIMESTAMPTZ | NULL | Completion time |
| error_message | TEXT | NULL | Failure information |
| metadata | JSONB | NULL | Additional processing data |
| created_at | TIMESTAMPTZ | NOT NULL | Creation time |
| updated_at | TIMESTAMPTZ | NOT NULL | Last update |

Relationship:

- `news_articles.id` → `ai_processing_records.news_id`
- One Article can have multiple AI Processing Records over time.
- Each Processing Record belongs to one Article.

A uniqueness rule must prevent accidental duplicate active processing for the same article, processing type, version, and configuration.

The exact database constraint must account for the processing lifecycle and retry strategy.

### 11.2 ai_processing_results

Stores reusable AI-generated results.

| Field | Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Result identifier |
| processing_id | UUID | FK, UNIQUE, NOT NULL | Related processing record |
| summary | TEXT | NULL | Generated summary |
| classification | JSONB | NULL | Classification result |
| output_data | JSONB | NULL | Structured AI output |
| created_at | TIMESTAMPTZ | NOT NULL | Creation time |

Relationships:

- `ai_processing_records.id` → `ai_processing_results.processing_id`
- One Processing Record can have zero or one Result.
- Each Result belongs to one Processing Record.

Rules:

- AI results are shared platform data.
- User accounts must not own independent copies of shared article processing results.
- Failed processing attempts must not be treated as completed results.
- Processing retries must not create inconsistent duplicate outputs.

---

## 12. Newsletter Management

### 12.1 newsletters

Stores generated newsletters.

| Field | Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Newsletter identifier |
| title | VARCHAR | NOT NULL | Newsletter title |
| subject | VARCHAR | NULL | Email subject |
| content | TEXT | NULL | Newsletter content |
| status | VARCHAR | NOT NULL | Newsletter status |
| scheduled_at | TIMESTAMPTZ | NULL | Scheduled time |
| published_at | TIMESTAMPTZ | NULL | Publication time |
| created_at | TIMESTAMPTZ | NOT NULL | Creation time |
| updated_at | TIMESTAMPTZ | NOT NULL | Last update |

### 12.2 newsletter_articles

Junction table between newsletters and news articles.

| Field | Type | Constraints | Description |
|---|---|---|---|
| newsletter_id | UUID | PK, FK | Related newsletter |
| news_id | UUID | PK, FK | Related article |
| position | INTEGER | NOT NULL | Display order |

Relationships:

- `newsletters.id` → `newsletter_articles.newsletter_id`
- `news_articles.id` → `newsletter_articles.news_id`

Cardinality:

- One Newsletter can contain multiple Articles.
- One Article can appear in multiple Newsletters.

Composite primary key:

`(newsletter_id, news_id)`

### 12.3 newsletter_delivery_records

Stores newsletter delivery attempts and recipient history.

| Field | Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Delivery identifier |
| newsletter_id | UUID | FK, NOT NULL | Related newsletter |
| user_id | UUID | FK, NOT NULL | Recipient user |
| status | VARCHAR | NOT NULL | Delivery status |
| provider_message_id | VARCHAR | NULL | External message identifier |
| sent_at | TIMESTAMPTZ | NULL | Successful send time |
| error_message | TEXT | NULL | Delivery error |
| created_at | TIMESTAMPTZ | NOT NULL | Creation time |
| updated_at | TIMESTAMPTZ | NOT NULL | Last update |

Relationships:

- `newsletters.id` → `newsletter_delivery_records.newsletter_id`
- `users.id` → `newsletter_delivery_records.user_id`

Cardinality:

- One Newsletter can have multiple Delivery Records.
- One User can have multiple Delivery Records.

Unique constraint:

`(newsletter_id, user_id)`

Rules:

- Newsletter distribution policy is currently ALL users.
- The actual delivery recipient list must be determined according to account eligibility and valid contact information.
- Subscription plan must not automatically restrict public newsletter distribution.
- Delivery failures must be recorded.

---

## 13. Telegram Integration

Telegram integration must remain separate from user authentication and subscription management.

### 13.1 telegram_connections

Stores Telegram account connections.

| Field | Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Connection identifier |
| user_id | UUID | FK, NOT NULL | Related user |
| telegram_user_id | VARCHAR | UNIQUE, NOT NULL | Telegram user identifier |
| username | VARCHAR | NULL | Telegram username |
| first_name | VARCHAR | NULL | Telegram first name |
| status | VARCHAR | NOT NULL | Connection status |
| connected_at | TIMESTAMPTZ | NULL | Connection time |
| created_at | TIMESTAMPTZ | NOT NULL | Creation time |
| updated_at | TIMESTAMPTZ | NOT NULL | Last update |

Relationships:

- `users.id` → `telegram_connections.user_id`
- One User can have multiple Telegram Connections only if the product later supports multiple accounts.
- Each Telegram Connection belongs to one User.

The initial implementation may enforce one active Telegram connection per user.

### 13.2 telegram_chat_subscriptions

Stores Telegram notification preferences.

| Field | Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Subscription identifier |
| connection_id | UUID | FK, NOT NULL | Related Telegram connection |
| chat_id | VARCHAR | NOT NULL | Telegram chat identifier |
| status | VARCHAR | NOT NULL | Subscription status |
| subscribed_at | TIMESTAMPTZ | NULL | Subscription time |
| created_at | TIMESTAMPTZ | NOT NULL | Creation time |
| updated_at | TIMESTAMPTZ | NOT NULL | Last update |

Relationships:

- `telegram_connections.id` → `telegram_chat_subscriptions.connection_id`
- One Telegram Connection can have multiple Chat Subscriptions if required by future functionality.

The initial product requirements must determine whether multiple chats per user are supported.

### 13.3 telegram_delivery_records

Stores Telegram message delivery history.

| Field | Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Delivery identifier |
| chat_subscription_id | UUID | FK, NOT NULL | Related chat subscription |
| news_id | UUID | FK, NULL | Related news article |
| telegram_message_id | VARCHAR | NULL | Telegram message identifier |
| status | VARCHAR | NOT NULL | Delivery status |
| sent_at | TIMESTAMPTZ | NULL | Successful send time |
| error_message | TEXT | NULL | Delivery error |
| created_at | TIMESTAMPTZ | NOT NULL | Creation time |

Relationships:

- `telegram_chat_subscriptions.id` → `telegram_delivery_records.chat_subscription_id`
- `news_articles.id` → `telegram_delivery_records.news_id`

---

## 14. Audit & Administrative History

Important administrative actions should be traceable.

### 14.1 audit_logs

Stores security-sensitive and administrative activity.

| Field | Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK | Audit record identifier |
| actor_user_id | UUID | FK, NULL | User performing the action |
| action | VARCHAR | NOT NULL | Action identifier |
| entity_type | VARCHAR | NOT NULL | Affected entity type |
| entity_id | UUID | NULL | Affected entity identifier |
| metadata | JSONB | NULL | Relevant action details |
| ip_address | INET | NULL | Request IP |
| created_at | TIMESTAMPTZ | NOT NULL | Action time |

Relationship:

- `users.id` → `audit_logs.actor_user_id`
- One User can generate multiple Audit Logs.
- Audit records may have no actor when generated by an automated system.

Examples:

- Role assignment.
- Permission changes.
- User suspension.
- Subscription override.
- Order status changes.
- Administrative payment confirmation.

Rules:

- Do not store passwords, tokens, or other secrets in audit metadata.
- Audit records must not be silently modified or deleted through normal application operations.
- Retention policy must be defined according to operational and legal requirements.

---

## 15. Database Relationships Summary

The following table summarizes the primary database relationships.

| Parent Table | Child Table | Relationship |
|---|---|---|
| users | user_sessions | One-to-Many |
| user_sessions | refresh_tokens | One-to-Many |
| refresh_tokens | refresh_tokens | Self-referencing |
| users | email_verification_tokens | One-to-Many |
| users | password_reset_tokens | One-to-Many |
| users | user_roles | One-to-Many |
| roles | user_roles | One-to-Many |
| roles | role_permissions | One-to-Many |
| permissions | role_permissions | One-to-Many |
| users | subscriptions | One-to-Many |
| subscription_plans | subscriptions | One-to-Many |
| subscription_plans | plan_entitlements | One-to-Many |
| entitlements | plan_entitlements | One-to-Many |
| users | orders | One-to-Many |
| subscription_plans | orders | One-to-Many |
| orders | payments | One-to-Many |
| orders | subscriptions | One-to-Zero-or-One |
| news_sources | news_articles | One-to-Many |
| news_articles | news_categories | One-to-Many |
| categories | news_categories | One-to-Many |
| news_articles | news_tags | One-to-Many |
| tags | news_tags | One-to-Many |
| news_articles | ai_processing_records | One-to-Many |
| ai_processing_records | ai_processing_results | One-to-Zero-or-One |
| newsletters | newsletter_articles | One-to-Many |
| news_articles | newsletter_articles | One-to-Many |
| newsletters | newsletter_delivery_records | One-to-Many |
| users | newsletter_delivery_records | One-to-Many |
| users | telegram_connections | One-to-Many |
| telegram_connections | telegram_chat_subscriptions | One-to-Many |
| telegram_chat_subscriptions | telegram_delivery_records | One-to-Many |
| news_articles | telegram_delivery_records | One-to-Many |
| users | audit_logs | One-to-Many |

Many-to-many relationships are implemented through explicit junction tables.

---

## 16. Relationship & Referential Integrity Rules

All foreign key relationships must be enforced by PostgreSQL.

### 16.1 Primary Keys

- Every entity table must have a primary key.
- UUID is the default identifier strategy.
- Junction tables may use composite primary keys.
- Primary key values must never be reused.

### 16.2 Foreign Keys

- Every relationship must have an explicit foreign key.
- Foreign keys must reference valid parent records.
- Application-level validation does not replace database foreign keys.

### 16.3 Unique Constraints

Important unique constraints include:

- `users.email`
- `roles.name`
- `permissions.name`
- `subscription_plans.code`
- `entitlements.code`
- `categories.slug`
- `tags.slug`
- `orders.order_number`
- `refresh_tokens.token_hash`
- `email_verification_tokens.token_hash`
- `password_reset_tokens.token_hash`
- `telegram_connections.telegram_user_id`
- Junction table composite keys.

Additional uniqueness constraints must be added where required by business rules.

### 16.4 Delete Rules

Deletion behavior must be explicitly defined for every relationship.

Recommended policies:

- Users: Prefer account deactivation or soft deletion where appropriate.
- Authentication tokens: May be deleted or expired after their retention period.
- Roles and permissions: Restrict deletion when assigned or referenced.
- Subscription plans: Deactivate instead of deleting plans with historical references.
- Subscriptions: Preserve historical records.
- Orders: Never cascade-delete financial order history.
- Payments: Never cascade-delete financial transaction history.
- News sources: Deactivation must not delete collected articles.
- News articles: Deletion must consider related processing and publication records.
- Categories and Tags: Prevent deletion while referenced unless reassignment or controlled cleanup is performed.
- Newsletters: Preserve delivery history.
- Audit logs: Do not cascade-delete audit history when an actor account is removed.

The exact `onDelete` behavior must be configured in Prisma and verified against PostgreSQL constraints.

### 16.5 Transactions

The following operations must use database transactions:

- User registration and initial FREE subscription creation.
- Role assignment and related permission updates where atomicity is required.
- Order payment confirmation and subscription activation.
- Subscription renewal.
- Subscription cancellation when multiple records must be updated.
- AI result persistence when processing state and output must change together.

A payment callback must be idempotent and must not create duplicate subscription activations.

---

## 17. Indexing Strategy

Indexes must be created for frequently queried fields and foreign keys where appropriate.

Recommended indexes:

### Users

- Unique index on `email`.
- Index on `status`.
- Index on `created_at`.

### Authentication

- Index on `user_sessions.user_id`.
- Index on `user_sessions.status`.
- Unique index on `refresh_tokens.token_hash`.
- Index on `refresh_tokens.session_id`.
- Index on token expiration fields.

### RBAC

- Index on `user_roles.role_id`.
- Index on `role_permissions.permission_id`.

### Subscriptions

- Index on `subscriptions.user_id`.
- Index on `subscriptions.plan_id`.
- Index on `subscriptions.status`.
- Index on `subscriptions.ends_at`.

### Orders & Payments

- Unique index on `orders.order_number`.
- Index on `orders.user_id`.
- Index on `orders.status`.
- Index on `orders.created_at`.
- Index on `payments.order_id`.
- Index on `payments.status`.
- Index on `payments.provider_transaction_id` where uniqueness is required by the provider.

### News

- Unique index on `news_articles.original_url`.
- Index on `news_articles.source_id`.
- Index on `news_articles.published_at`.
- Index on `news_articles.status`.
- Index on category and tag junction foreign keys.

### AI Processing

- Index on `ai_processing_records.news_id`.
- Index on `ai_processing_records.status`.
- Index on `ai_processing_records.processing_type`.

### Newsletter & Telegram

- Index on `newsletter_delivery_records.newsletter_id`.
- Index on `newsletter_delivery_records.user_id`.
- Index on `telegram_connections.user_id`.
- Index on `telegram_delivery_records.chat_subscription_id`.

Indexes must be justified by query patterns and measured performance. Avoid creating unnecessary indexes.

---

## 18. Data Types & Storage Rules

### 18.1 Monetary Values

- Use `DECIMAL` or PostgreSQL `NUMERIC` for monetary values.
- Never use floating-point types for financial amounts.
- Store currency explicitly.
- Preserve the amount and currency used in each order and payment.

### 18.2 Timestamps

- Use `TIMESTAMPTZ` for timestamps representing actual moments in time.
- Store timestamps consistently in UTC.
- Convert to the user's local timezone at the application or presentation layer.

### 18.3 Flexible Data

Use `JSONB` only when data is genuinely flexible or provider-specific.

Examples:

- Entitlement values.
- AI structured output.
- AI metadata.
- Plan purchase snapshots.
- Audit metadata.

Core relational information must remain in normal columns with appropriate constraints.

### 18.4 Status Fields

Status values must be controlled by application enums or equivalent validated definitions.

Avoid arbitrary status strings.

---

## 19. Prisma Schema & Migration Management

Prisma ORM is the approved database access and migration tool.

Requirements:

- Define database models in `prisma/schema.prisma`.
- Use Prisma relations to represent foreign keys.
- Use explicit relation names for ambiguous or self-referencing relationships.
- Use migrations for all database schema changes.
- Do not manually modify production database structures without a migration.
- Review generated migrations before applying them.
- Keep Prisma models and database constraints consistent.
- Use seed scripts for initial system data.

### 19.1 Initial Seed Data

The initial seed process must create:

- FREE subscription plan.
- NORMAL subscription plan.
- PREMIUM subscription plan.
- Initial system roles.
- Initial permissions.
- Role-permission assignments.
- Initial entitlement definitions.
- Initial plan-entitlement assignments.

Premium features and exact Normal limitations must remain configurable and must not be invented during seeding.

### 19.2 Initial User Registration

Registration must create the user account and the default FREE subscription atomically.

The process must ensure:

1. User account is created.
2. Initial FREE subscription is assigned.
3. The subscription has no expiration date.
4. The user receives the default USER role.
5. No paid order or payment is created.

Admin and Super Admin accounts must receive their roles through a protected administrative provisioning process.

They also retain a permanent FREE subscription.

---

## 20. Backup & Data Recovery

Database backup and recovery must be considered before production deployment.

Requirements:

- Define a PostgreSQL backup strategy.
- Keep backups separate from the primary database instance.
- Protect backups with appropriate access controls.
- Test restoration procedures.
- Define retention requirements.
- Avoid exposing production database credentials.

Exact backup frequency, retention periods, and recovery objectives remain TBD until deployment requirements are defined.

---

## 21. Implementation Scope & Constraints

Claude Code is responsible for:

- Translating this database design into Prisma models.
- Defining explicit database relationships.
- Creating foreign keys and constraints.
- Creating indexes.
- Implementing Prisma migrations.
- Preparing initial seed data.
- Implementing transactional database operations.
- Verifying referential integrity.
- Testing critical database workflows.

Claude Code must not:

- Remove required relationships without technical justification.
- Replace relational relationships with unvalidated JSON structures.
- Delete historical orders, payments, or subscriptions.
- Couple administrative permissions to subscription plans.
- Activate subscriptions from unverified payment results.
- Introduce unnecessary database tables or infrastructure.
- Add Redis or BullMQ in Phase 1.

If a database design issue or technical limitation is discovered, Claude Code must explain the issue and propose a solution before changing important business relationships.

---

## 22. Decisions & Items Requiring Future Definition

The following items are intentionally not finalized:

- Exact Normal plan limitations.
- Premium plan features and pricing.
- Payment gateway provider.
- Manual payment confirmation policy.
- Refund and partial refund rules.
- Subscription renewal and expiration behavior.
- Subscription upgrade and downgrade policy.
- Exact entitlement definitions and values.
- Newsletter delivery eligibility and unsubscribe policy.
- Telegram multi-account and multi-chat support.
- Data retention and account deletion policy.
- Backup frequency and retention periods.

These decisions must not be guessed during implementation.

They should be recorded and updated when product requirements are finalized.