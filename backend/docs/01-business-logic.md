# 01 — Business Logic

## 1. User Management

The system must support user account management and maintain user-related information.

Core business requirements:

- Manage user accounts and profile information.
- Track user account status.
- Support user authentication and authorization.
- Associate users with their subscription plans.
- Manage user access based on account status and subscription level.
- Support Telegram account association.

Detailed authentication and authorization implementation rules will be documented separately.

## 2. User Subscription Plans

The platform must support three subscription levels:

- Free
- Normal
- Premium

Each subscription level has a different business purpose.

### 2.1 Free Subscription

The Free plan is designed to attract new users and increase the platform's user base.

Business rules:

- Free access must be available to users without purchasing a subscription.
- Free users must have access to the platform's basic capabilities.
- The Free plan must support configurable usage limitations.
- Limitations must be manageable without requiring major changes to the application.
- The Free plan is primarily intended for user acquisition and platform growth.

### 2.2 Normal Subscription

The Normal plan is a paid monthly subscription.

Its primary business purpose is to help cover infrastructure, hosting, and system maintenance costs.

Business rules:

- Users must purchase a monthly subscription to access the Normal plan.
- The subscription must have a defined validity period.
- Subscription expiration must be tracked.
- Users must be able to renew their subscriptions.
- The Normal plan does not currently provide special or exclusive features.
- Its primary purpose is financial support for maintaining the platform's infrastructure.

### 2.3 Premium Subscription

The Premium plan represents a future advanced subscription level.

Business rules:

- Premium is part of the planned subscription structure.
- Its exclusive features and benefits have not yet been defined.
- Premium-specific development is outside the scope of the current development phase.
- The system should be designed to support Premium in the future without requiring major architectural changes.
- No Premium-specific features should be implemented until their requirements are defined and approved.

### 2.4 Subscription Comparison

| Feature | Free | Normal | Premium |
|---|---|---|---|
| Subscription type | Free | Paid monthly | Future paid plan |
| Main purpose | User acquisition | Infrastructure funding | Future advanced features |
| Usage limitations | Configurable | Not yet defined | Not yet defined |
| Exclusive features | No | No | Future definition |
| Current development | Yes | Yes | Out of scope |

## 3. News Management

The system must manage news articles collected from multiple technology and programming news sources.

Core business rules:

- News articles must be collected from approved sources.
- Collected articles must be stored in the system.
- Duplicate news articles must be identified and handled.
- News articles must have trackable processing statuses.
- Invalid or incomplete news articles must not be published.
- Processed news content must be available for newsletter preparation.
- News management must support future expansion of news sources.

## 4. AI Processing

The platform uses AI services to analyze and summarize collected news articles.

### 4.1 Shared Processing Model

The system must follow a shared AI processing model.

Business rules:

- Each news article must be processed once for general platform usage.
- AI-generated results must be stored and reused.
- The same general news content must not be independently processed for every user.
- Processed content must be available for newsletter distribution.
- AI processing results must be associated with their original news articles.

### 4.2 Processing Failures

The system must be able to identify unsuccessful AI processing attempts.

Failed processing operations must be trackable and must support future retry mechanisms.

Specific retry policies and AI processing constraints will be defined during implementation planning.

## 5. Newsletter Management

The system must manage newsletter content generated from collected and processed news articles.

### 5.1 Newsletter Distribution Policy

The platform must follow an All Users distribution policy.

Business rules:

- General newsletters must be distributed to all eligible users.
- Free, Normal, and Premium users must be included in the general newsletter distribution policy.
- Newsletter content must be shared across subscription levels.
- Subscription levels must not automatically determine different newsletter content.
- User eligibility and account status must still be considered before distribution.

### 5.2 Newsletter Lifecycle

The newsletter management process must support:

- Preparing newsletter content.
- Managing newsletter publishing status.
- Publishing approved newsletters.
- Distributing newsletters through Telegram.
- Tracking delivery results.
- Identifying failed delivery attempts.

Newsletter scheduling and delivery frequency will be defined separately.

## 6. Telegram Integration

Telegram is the primary communication channel between the platform and its users.

Business rules:

- Users must be associated with their Telegram accounts when required.
- Telegram user identifiers must be managed correctly.
- The system must support receiving Telegram bot requests.
- The system must support sending newsletters through Telegram.
- Delivery statuses must be trackable.
- Failed deliveries must be identifiable.
- Duplicate newsletter deliveries must be prevented.

Telegram-specific technical implementation details will be documented separately.

## 7. Automation Workflows

The platform uses n8n to support automated system workflows.

Automation responsibilities include:

- Collecting news from configured sources.
- Triggering AI processing operations.
- Transferring data between processing stages.
- Preparing newsletter content.
- Triggering newsletter distribution.
- Reporting workflow execution results.

Business rules:

- Automated workflows must follow the approved business processes.
- Workflow execution failures must be identifiable.
- Data transferred between workflows and Backend must be validated.
- Automation must not bypass Backend business rules.
- Important workflow operations must be traceable.

## 8. Business Rules and Constraints

The following rules must be respected throughout Backend development:

1. The platform must support Free, Normal, and Premium subscription levels.
2. Free subscriptions are primarily intended for user acquisition.
3. Normal subscriptions are monthly paid plans intended to help cover infrastructure and maintenance costs.
4. Normal subscriptions do not currently include exclusive features.
5. Premium-specific features are outside the scope of the current development phase.
6. The system must support configurable limitations for Free users.
7. AI processing must follow the shared processing model.
8. General news content must be shared across subscription levels.
9. Newsletter distribution must follow the All Users policy.
10. Subscription level alone must not determine access to general newsletters.
11. Duplicate news articles and duplicate newsletter deliveries must be handled.
12. Important processing and delivery operations must be trackable.
13. Business rules must not be bypassed by external automation workflows.
14. Future capabilities must be introduced through approved requirements rather than assumptions.

## 9. Development Scope and Future Considerations

The current development phase focuses on establishing the business foundations of the platform.

### In Current Scope

- Free subscription management.
- Normal monthly subscription management.
- Basic Premium subscription structure support.
- News collection and management.
- Shared AI processing.
- General newsletter management.
- Telegram-based newsletter distribution.
- Integration with n8n workflows.

### Outside Current Scope

- Premium-exclusive features.
- Advanced Premium subscription benefits.
- Unapproved monetization features.
- Subscription-specific newsletter content.
- Any business functionality that has not yet been defined and approved.

New business requirements must be reviewed and documented before implementation.