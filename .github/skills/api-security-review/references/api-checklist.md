# API Security Checklist

Use this checklist during Step 2 of the API Security Review skill.

## Authentication

- [ ] All endpoints require authentication unless explicitly intended to be public
- [ ] Public endpoints are documented and justified
- [ ] Authentication failures return 401 (not 403 or 200)
- [ ] Brute-force protection is in place (rate limiting, lockout, CAPTCHA)
- [ ] Credentials are never transmitted in query strings or URLs

## Authorization

- [ ] Every endpoint checks the caller's permissions against the specific resource
- [ ] Authorization logic is enforced server-side, not in client-side code
- [ ] Deny-by-default: access is rejected unless explicitly permitted
- [ ] Admin-only operations are restricted to admin roles
- [ ] Multi-tenant: tenant isolation is enforced per request

## Input Validation

- [ ] All inputs are validated against expected type, format, length, and range
- [ ] JSON/XML bodies are schema-validated
- [ ] Path parameters and query strings are sanitized
- [ ] File upload endpoints restrict MIME types, file sizes, and scan for malware
- [ ] Injection-prone fields (SQL, LDAP, shell, XPath) use parameterized queries or allow-lists

## Output & Response

- [ ] Responses include only fields the caller is authorized to see
- [ ] Error messages do not expose stack traces, internal paths, or sensitive data
- [ ] HTTP status codes are semantically correct
- [ ] Sensitive fields (passwords, secrets, PII) are never included in responses

## Transport Security

- [ ] All API traffic uses TLS 1.2+ (TLS 1.3 preferred)
- [ ] HSTS headers are set where applicable
- [ ] Certificates are valid and auto-renewed
- [ ] Internal service-to-service calls use mTLS or signed tokens

## Token & Session Management

- [ ] Access tokens are short-lived (≤15 minutes recommended)
- [ ] Refresh tokens are rotated on use and invalidated on logout
- [ ] JWT `alg` is RS256 or ES256 — `none` and HS256 with weak secrets are rejected
- [ ] JWT claims `exp`, `iss`, `aud` are validated on every request
- [ ] Tokens are not logged in plaintext

## Rate Limiting & Abuse Prevention

- [ ] Login, registration, and password reset endpoints are rate-limited
- [ ] API-wide rate limits are enforced per user/IP
- [ ] Bulk operations are bounded (pagination limits enforced)
- [ ] Expensive operations (search, export) have stricter limits

## API Design

- [ ] HTTP methods match intent (GET is read-only, POST/PUT/PATCH/DELETE modify state)
- [ ] Deprecated API versions are documented, restricted, and scheduled for removal
- [ ] API versioning strategy is consistent (URL path or header)
- [ ] CORS policy is explicitly configured and not wildcard (`*`) for authenticated APIs
- [ ] Sensitive operations use idempotency keys where appropriate

## GraphQL-Specific (if applicable)

- [ ] Introspection is disabled in production
- [ ] Query depth and complexity limits are enforced
- [ ] Batch query limits are enforced
- [ ] Field-level authorization is implemented (not just resolver-level)

## gRPC-Specific (if applicable)

- [ ] mTLS is enforced between services
- [ ] Server-side interceptors enforce authentication and authorization
- [ ] Proto definitions do not expose internal-only fields to external consumers
