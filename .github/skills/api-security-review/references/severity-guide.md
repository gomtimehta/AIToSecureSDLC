# Severity Scoring Guide

Use this guide during Step 7 of the API Security Review skill to rate and prioritize findings consistently.

## Severity Levels

### Critical

**Definition**: Directly exploitable with no authentication, or allows complete compromise of confidentiality, integrity, or availability across all tenants or users.

**Remediate**: Immediately (same day / emergency patch)

**Examples**:
- Unauthenticated access to admin endpoints
- SQL injection with full database read/write
- Authentication bypass
- Hardcoded credentials in source code
- Remote code execution via API input

---

### High

**Definition**: Exploitable with minimal effort, impacts significant data or functionality, but may require authentication or specific conditions.

**Remediate**: Within 7 days

**Examples**:
- IDOR allowing cross-user data access
- JWT `alg: none` accepted
- Missing authorization on sensitive operations (e.g., delete, transfer funds)
- Sensitive PII returned in API responses to unauthorized users
- SSRF via untrusted URL inputs

---

### Medium

**Definition**: Requires specific conditions, chaining, or non-trivial effort to exploit. May impact a subset of users or functions.

**Remediate**: Within 30 days

**Examples**:
- Overly broad CORS policy
- Tokens stored in localStorage (XSS-extractable)
- Verbose error messages exposing internal stack traces
- Missing rate limiting on non-critical endpoints
- Excessive data exposure (fields returned but not needed)
- Insecure redirect URIs in OAuth flows

---

### Low

**Definition**: Limited impact, difficult to exploit, or requires multiple other conditions to be present.

**Remediate**: Within 90 days / next release

**Examples**:
- Missing security headers (CSP, X-Frame-Options)
- Deprecated API version still active but restricted
- Short but not minimal token expiry (e.g., 24h instead of 15min)
- Informational disclosures (server version in headers)

---

### Informational

**Definition**: Not a direct security risk but represents a best-practice gap or design improvement opportunity.

**Remediate**: Backlog / discretionary

**Examples**:
- No API versioning strategy documented
- Inconsistent HTTP method usage
- Missing pagination limits (potential DoS but not exploitable)
- Documentation gaps on public vs. authenticated endpoints

---

## Scoring Factors

When a finding sits between two levels, consider these factors to adjust:

| Factor | Increases Severity | Decreases Severity |
|--------|-------------------|-------------------|
| Exploitability | No auth required, automated | Requires privileged access or chaining |
| Data sensitivity | PII, credentials, financial | Non-sensitive or public data |
| Blast radius | All users/tenants affected | Single user, isolated context |
| Detectability | No logging or alerting | Logged, alerted, WAF in place |
| Business impact | Revenue loss, compliance violation | Minor UX degradation |

---

## CVSS Quick Reference

For findings requiring formal scoring (e.g., CVE filing or compliance reports), use CVSS v3.1:

- **Base Score 9.0–10.0** → Critical
- **Base Score 7.0–8.9** → High
- **Base Score 4.0–6.9** → Medium
- **Base Score 0.1–3.9** → Low
