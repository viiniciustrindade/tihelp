# Identity Service — Technical Development Specification

## 📑 Overview

The **Identity Service** is the centralized Identity and Access Management (IAM) service for the Help Desk ecosystem. It centralizes authentication, authorization, user profiles, team/organizational management, and token issuance/validation.

It serves as the **single source of truth** for identity data and Role-Based Access Control (RBAC), publishing domain events to ensure seamless integration across the entire ecosystem.

---

## 🛠️ Technology Stack

* **Framework Core:** Spring Boot 3.x & Spring Security 6.x (Configured as an OAuth2 Authorization Server and Resource Server).
* **Primary Database:** PostgreSQL 15+ (Production) | H2 Database (Development/Testing).
* **Database Migrations:** Flyway.
* **Cache & Infrastructure State:** Redis (For token blacklist management and session state).
* **Message Broker:** RabbitMQ (Backed by the Spring AMQP abstraction).
* **Token Library:** Java JWT (jjwt) or Spring Security Jose (Asymmetric RS256 signing).
* **Observability:** Spring Boot Actuator & Micrometer (Prometheus compatible).

---

## 🚀 How to Run Locally (Development Environment)

By default, the application is pre-configured to run under the **`dev`** profile. It utilizes an **in-memory H2 database** and disables rigid external infrastructure dependencies to ensure a friction-free onboarding experience for new developers.

### Prerequisites

* Java 21 installed.
* Maven 3.x or the included Maven Wrapper (`./mvnw`).

### Step-by-Step Setup

1. Clone this service's repository.
2. Verify that `src/main/resources/application.yml` has the `dev` profile active (`spring.profiles.active: dev`).
3. Run the application via the terminal:
```bash
./mvnw spring-boot:run

```



* **Local API Endpoint:** `http://localhost:8080`
* **H2 Database Console:** `http://localhost:8080/h2-console` (Available strictly in the `dev` profile).

---

## ⚙️ Environment Profile Management

The `application.yml` file is structured as a multi-profile document, divided into 3 distinct environments:

| Profile | Purpose | Target Infrastructure | Default Port |
| --- | --- | --- | --- |
| **`dev`** | Local Development | In-Memory H2 Database, Active H2 Console | `8080` |
| **`test`** | Automated Testing (CI) | Isolated In-Memory DB (`jdbc:h2:mem:testdb`) | `8081` |
| **`prod`** | Production Environment | Live PostgreSQL, Redis, and RabbitMQ | `80` or `443` |

### Required Environment Variables in Production (`prod`)

When the `prod` profile is triggered on the server using the `SPRING_PROFILES_ACTIVE=prod` environment variable, ensure the following variables are injected into the container/host context:

* `DB_URL`: PostgreSQL connection string (e.g., `jdbc:postgresql://host:5432/identity_db`).
* `DB_USERNAME`: Production database user credential.
* `DB_PASSWORD`: Production database user password.

---

## 🧪 Test Suite

To execute the automated unit and integration test suite (the GitHub Actions pipeline will trigger this command automatically utilizing the `test` profile configuration):

```bash
./mvnw test

```

---

## 📡 API Endpoints

### Authentication and Lifecycle

* `POST /api/v1/auth/register` - User registration.
* `POST /api/v1/auth/login` - Credentials-based authentication (returns JWT + Refresh Token).
* `POST /api/v1/auth/refresh` - Token renewal using long-lived Refresh Tokens.
* `POST /api/v1/auth/logout` - Token invalidation (adds the JTI claim to the Redis blacklist).
* `POST /api/v1/auth/password-reset` - Self-service account recovery workflow.
* `GET /.well-known/jwks.json` - Public endpoint exposing the Public Key for token verification.

### User Management

* `GET /api/v1/users` | `POST /api/v1/users`
* `GET /api/v1/users/{id}` | `PATCH /api/v1/users/{id}` | `DELETE /api/v1/users/{id}`
* `GET /api/v1/users/search?q={query}` - High-performance user directory lookup and search.

### Roles and Structures

* `GET /api/v1/roles` - Lists access profiles and permissions (RBAC).
* `GET /api/v1/teams` | `POST /api/v1/teams` - Internal organizational team management.

---

## 🧠 Data Model Overview

### Relational Database Schema (PostgreSQL / H2)

* **User:** `id (UUID)`, `email`, `passwordHash`, `name`, `phone`, `mfaEnabled`, `mfaSecret`, `roleIds`, `teamId`, `preferences (JSONB)`, `status (ACTIVE, SUSPENDED, DELETED)`.
* **Role:** `id (UUID)`, `name` (Unique), `scopes` (Array of granular operational permissions), `description`.
* **Team:** `id (UUID)`, `name`, `managerId` (Self-reference to User table).
* **AuditLog:** `id (UUID)`, `userId`, `action`, `ipAddress`, `userAgent`, `success`.

### In-Memory Key-Value Schema (Redis)

* **TokenBlacklist:** Keys structured as `blacklist:<jti>` storing revoked JWT identifiers. The TTL is dynamically computed based on the remaining expiration duration of the original token.

---

## 📣 Messaging & Event-Driven Architecture

This service operates as the definitive source of truth, publishing domain events to the **Exchange: `identity.events**`:

### Produced Events:

* `user.registered`: Dispatched immediately upon successful account creation.
* `user.updated`: Dispatched following profile or preference mutations.
* `user.deleted`: Dispatched on physical or logical user deletions.
* `user.login.success` / `user.login.failed`: Emitted for security auditing and tracking credential failure rates.

### Asynchronous Integrations:

* Events emitted by this service are asynchronously consumed by the **Notifications Service** to distribute verification tokens, MFA challenges, and password reset instructions via email.

---

## 🔒 Security Considerations

1. **Password Hashing:** Enforced using BCrypt with a secure work factor of `12` rounds.
2. **Data Privacy:** Column-level AES-256 data encryption at rest for sensitive Personally Identifiable Information (PII) attributes (GDPR/LGPD compliance).
3. **Cookie Protection:** Refresh tokens are bound to client contexts using strictly configured `HttpOnly`, `Secure`, and `SameSite=Strict` cookies.
4. **Brute-Force Protection:** Accounts suffer a temporary lockout period of 15 minutes upon registering 5 consecutive authentication failures from the same IP/account identifier.
5. **Privilege Enforcement:** MFA enrollment is unconditionally mandatory for identities holding administrative privileges (`ADMIN`).
6. **Compliance:** Complete, immutable system audit logs retained for an unalterable period of 2 years.

---

## 📈 Telemetry and Monitoring

The service exposes operational indicators and health statuses via Spring Boot Actuator endpoints:

* **Health Check:** `GET /actuator/health`
* **Prometheus Metrics:** `GET /actuator/prometheus`