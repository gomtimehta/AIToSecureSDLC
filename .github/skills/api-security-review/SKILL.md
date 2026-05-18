---
name: api-security-review
description: 'Review APIs, data flows, identity, and access patterns for security issues. Use when performing secure architecture reviews, analyzing REST/GraphQL/gRPC APIs for vulnerabilities, auditing authentication and authorization design, tracing data flows for sensitive data exposure, reviewing trust boundaries, evaluating OAuth/OIDC/JWT implementations, checking RBAC/ABAC models, or identifying broken access control and insecure direct object references (IDOR). Trigger phrases: review API security, analyze data flow, check identity patterns, access control review, trust boundary analysis, authentication design review, authorization model, secure API design.'
argument-hint: 'Paste or describe your API spec, architecture diagram, or code files to review'
---

# API Security Review

## Purpose

Perform a structured security review of APIs, data flows, identity mechanisms, and access control patterns to identify vulnerabilities and recommend secure-by-design controls.

---

## When to Use

- Reviewing new or existing REST, GraphQL, or gRPC API designs
- Auditing authentication and authorization implementations (OAuth 2.0, OIDC, JWT, API keys)
- Tracing how sensitive data flows through services, queues, and storage
- Evaluating trust boundaries between internal and external services
- Identifying broken access control, IDOR, or privilege escalation risks
- Assessing RBAC/ABAC models for correctness and least-privilege enforcement

---

## Review Procedure

### Step 1 — Gather Input

Collect as much context as possible before starting:

- API specification (OpenAPI/Swagger, GraphQL schema, proto files)
- Architecture or data flow diagram
- Authentication/authorization design docs
- Relevant code files (controllers, middleware, auth handlers)

If context is missing, ask the user to provide the API spec or describe the system.

---

### Step 2 — API Surface Analysis

Review each API endpoint and answer:

| Check | Question |
|-------|----------|
| Authentication | Is every endpoint protected? Are unauthenticated routes intentional? |
| Authorization | Is the caller's permission verified per resource, not just per route? |
| Input Validation | Are all inputs validated, sanitized, and bound to expected types/lengths? |
| Output Filtering | Does the response expose only the data the caller is authorized to see? |
| HTTP Methods | Are unsafe methods (PUT, DELETE, PATCH) restricted appropriately? |
| Rate Limiting | Are sensitive endpoints (login, password reset) rate-limited? |
| Versioning | Are deprecated API versions still exposed and secured? |

Reference: [API Security Checklist](./references/api-checklist.md)

---

### Step 3 — Data Flow Analysis

Trace the lifecycle of sensitive data through the system:

1. **Identify sensitive data** — PII, credentials, tokens, financial data, health records
2. **Map ingress points** — APIs, file uploads, webhooks, message queues
3. **Trace internal paths** — service-to-service calls, database reads/writes, caches, logs
4. **Identify egress points** — API responses, exports, third-party integrations, notifications
5. **Flag risks**:
   - Sensitive data in URLs, logs, or error messages
   - Unencrypted storage or transit
   - Over-broad responses (excessive data exposure)
   - Data reaching untrusted or lower-trust zones without sanitization

---

### Step 4 — Identity & Authentication Review

Evaluate the authentication mechanisms:

| Area | What to Check |
|------|---------------|
| Token design | JWT algorithm is RS256/ES256 (not `none` or HS256 with weak secrets); claims are validated (exp, iss, aud) |
| Token storage | Tokens stored in HttpOnly cookies or secure storage, not localStorage |
| Session management | Sessions invalidated on logout; short-lived access tokens with refresh rotation |
| OAuth 2.0 / OIDC | PKCE enforced for public clients; `state` parameter used; redirect URIs strictly validated |
| API keys | Keys scoped to minimum permissions; rotatable; not embedded in client-side code |
| MFA | MFA enforced for privileged operations and admin access |
| Password policy | Passwords hashed with bcrypt/argon2; no plaintext storage; breach detection |

---

### Step 5 — Access Control & Authorization Review

Evaluate the authorization model:

1. **Identify the model** — RBAC, ABAC, ReBAC, or ad-hoc
2. **Check enforcement point** — Authorization enforced server-side on every request, not just at the UI layer
3. **Verify resource-level checks** — Does the system confirm the authenticated user owns or has rights to the specific resource (prevent IDOR)?
4. **Review privilege separation** — Are admin and user roles separated? Can a regular user escalate to admin?
5. **Audit deny-by-default** — Is access denied unless explicitly granted?
6. **Check cross-tenant isolation** — In multi-tenant systems, can tenant A access tenant B's data?

Common vulnerabilities to flag:
- **IDOR** — `/api/invoices/1234` accessible by any authenticated user
- **Missing function-level access control** — Admin endpoints reachable by non-admin roles
- **Insecure direct references** — Predictable or guessable resource IDs
- **Horizontal privilege escalation** — User can act as another user of the same role

---

### Step 6 — Trust Boundary Assessment

Map trust zones and evaluate each boundary crossing:

```
[ External Client ] → [ API Gateway ] → [ Internal Services ] → [ Data Layer ]
         ↑                   ↑                    ↑                    ↑
    Trust Zone 0        Trust Zone 1          Trust Zone 2         Trust Zone 3
```

At each boundary, verify:
- Identity is re-verified, not blindly forwarded
- Tokens are not passed through with elevated trust internally
- Service-to-service calls use mutual TLS (mTLS) or signed tokens
- Internal APIs are not exposed to external networks without explicit justification

---

### Step 7 — Generate Findings Report

For each issue found, document:

```
**Finding**: [Short title]
**Severity**: Critical / High / Medium / Low / Informational
**Location**: [Endpoint, service, or component]
**Description**: [What the issue is and why it matters]
**Evidence**: [Code snippet, endpoint path, or flow description]
**Recommendation**: [Specific remediation steps]
**OWASP Reference**: [e.g., A01:2021 – Broken Access Control]
```

Reference: [Severity Scoring Guide](./references/severity-guide.md)

---

## OWASP Top 10 Mapping

| OWASP Category | Relevant Review Steps |
|----------------|-----------------------|
| A01 – Broken Access Control | Steps 5, 6 |
| A02 – Cryptographic Failures | Steps 3, 4 |
| A03 – Injection | Step 2 (input validation) |
| A04 – Insecure Design | Steps 2, 3, 6 |
| A07 – Identification and Authentication Failures | Step 4 |
| A08 – Software and Data Integrity Failures | Steps 3, 6 |

---

## References

- [API Security Checklist](./references/api-checklist.md) — Endpoint-by-endpoint review checklist
- [Severity Scoring Guide](./references/severity-guide.md) — How to rate and prioritize findings
- [Secure Design Patterns](./references/secure-design-patterns.md) — Recommended controls by pattern
