# Secure Design Patterns

Reference for recommending security controls during API Security Review (Steps 2–6).

---

## Authentication Patterns

### Pattern: Token-Based Authentication with Short-Lived JWTs

**When to use**: Stateless APIs, microservices, SPAs and mobile clients.

**Controls**:
- Issue access tokens with 15-minute expiry
- Use refresh token rotation (invalidate old token on refresh)
- Sign with RS256 or ES256 (asymmetric); verify on every request
- Store refresh tokens server-side (Redis, DB) to enable revocation
- Validate `exp`, `iss`, `aud` claims on every request

**Anti-pattern**: Long-lived JWTs (days/weeks) with no revocation mechanism.

---

### Pattern: OAuth 2.0 + PKCE for Public Clients

**When to use**: Native apps, SPAs, CLI tools that cannot securely store a client secret.

**Controls**:
- Use Authorization Code flow + PKCE (RFC 7636)
- Validate `state` parameter to prevent CSRF
- Strictly whitelist redirect URIs — no wildcards, no open redirects
- Use short-lived authorization codes (≤60 seconds)

**Anti-pattern**: Implicit flow (deprecated); client credentials flow for user-facing apps.

---

### Pattern: API Key Authentication for Service-to-Service

**When to use**: Server-side integrations, webhooks, partner integrations.

**Controls**:
- Generate cryptographically random keys (≥256 bits)
- Hash keys at rest (HMAC-SHA256); store hash only
- Scope keys to minimum required permissions
- Rotate keys on a schedule and on suspected compromise
- Never embed keys in client-side code or commit to source control

---

## Authorization Patterns

### Pattern: Resource-Level Authorization (Prevent IDOR)

**When to use**: Any endpoint that returns or modifies a resource owned by a specific user.

**Controls**:
- Always check: "Does the authenticated caller own or have permission for resource ID X?"
- Use opaque, non-sequential IDs (UUIDs v4 or ULID) to prevent enumeration
- Enforce at the service layer, not just the route/controller layer

**Example check** (pseudo-code):
```
invoice = db.get_invoice(invoice_id)
if invoice.owner_id != current_user.id and not current_user.has_role("admin"):
    return 403 Forbidden
```

---

### Pattern: Deny-by-Default RBAC

**When to use**: Any system with multiple user roles.

**Controls**:
- Define all roles and their allowed operations explicitly
- Default response to any unmatched permission check: DENY
- Separate read, write, and admin operations into distinct roles
- Store role assignments in a central identity provider or database
- Log all authorization decisions for sensitive operations

---

### Pattern: Tenant Isolation in Multi-Tenant APIs

**When to use**: SaaS applications serving multiple organizations.

**Controls**:
- Include `tenant_id` in every data model and query
- Filter all queries by `tenant_id` derived from the authenticated token (not from user input)
- Test cross-tenant access explicitly in integration and security tests
- Use separate encryption keys per tenant for highly sensitive data

**Anti-pattern**: Trusting a `tenant_id` from the request body or query string.

---

## Data Flow Patterns

### Pattern: Sensitive Data Minimization

**Controls**:
- Return only fields the caller needs (projection/field filtering)
- Mask or redact sensitive fields in logs and error responses
- Never include secrets, passwords, or full card numbers in API responses
- Use separate read models (DTOs) to decouple internal data from API responses

---

### Pattern: Encrypted Data at Rest and in Transit

**Controls**:
- Encrypt all sensitive fields at the database level (column encryption or field-level encryption)
- Use TLS 1.2+ for all API traffic; enforce TLS 1.3 where possible
- Encrypt data in message queues (Kafka, SQS) for sensitive payloads
- Manage encryption keys in a dedicated KMS (AWS KMS, Azure Key Vault, HashiCorp Vault)

---

## Trust Boundary Patterns

### Pattern: Zero-Trust Internal APIs

**When to use**: Microservices architectures where services communicate internally.

**Controls**:
- Each service authenticates the caller even on the internal network
- Use mTLS or short-lived service tokens (SPIFFE/SPIRE, Workload Identity)
- Do not forward user tokens directly between services — use token exchange
- Log all service-to-service calls with caller identity

**Anti-pattern**: Trusting all traffic inside a VPC/network boundary without authentication.

---

### Pattern: API Gateway as Enforcement Point

**Controls**:
- Centralize authentication, rate limiting, and logging at the gateway
- Reject unauthenticated requests at the gateway before they reach backend services
- Validate and transform tokens at the gateway boundary
- Apply WAF rules for common attack patterns (SQLi, XSS, path traversal)

---

## Common Vulnerability → Recommended Pattern Mapping

| Vulnerability | Recommended Pattern |
|---------------|---------------------|
| IDOR | Resource-Level Authorization |
| Broken Auth | JWT Best Practices, OAuth 2.0 + PKCE |
| Excessive Data Exposure | Sensitive Data Minimization |
| Broken Object-Level Authorization | Deny-by-Default RBAC, Tenant Isolation |
| Security Misconfiguration | API Gateway Enforcement, Encrypted Transit |
| Insecure Direct References | Opaque IDs + Resource-Level Authorization |
| Privilege Escalation | Deny-by-Default RBAC |
| Token Theft | Short-Lived JWTs, HttpOnly cookies |
