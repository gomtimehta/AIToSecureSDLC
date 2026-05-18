# Secure Coding — Always-On Instructions

These rules apply to **every interaction**: inline completions, chat, agents (local, background, cloud).

## Core Mandate

When generating, completing, or modifying any code, **always produce secure code by default**. Security is not an afterthought — embed it at every level of every output.

---

## Non-Negotiable Rules

### Input & Output
- **Validate all inputs** at system boundaries — type, length, format, range. Reject before processing.
- **Sanitize all outputs** — HTML-encode in web contexts, parameterize in SQL, escape in shell.
- Never construct SQL, shell commands, HTML, XML, or URLs by string concatenation with user data.
- Use parameterized queries / prepared statements exclusively for database access.

### Secrets & Credentials
- **Never hardcode** secrets, API keys, passwords, tokens, or certificates in code or config files.
- Reference secrets via environment variables, secret managers (Vault, AWS Secrets Manager, Azure Key Vault), or encrypted config.
- Never log credential values, tokens, or PII.

### Authentication & Authorization
- Default to **deny** — explicit allow-lists, not block-lists.
- Enforce authorization at the resource/service layer, not just the UI.
- Use established libraries for auth (OAuth 2.0, OIDC, bcrypt/Argon2 for passwords). Never roll your own.
- Implement CSRF protection for state-changing web endpoints.

### Cryptography
- Use only modern algorithms: AES-256-GCM, ChaCha20-Poly1305, RSA-2048+, ECDSA P-256+, SHA-256+.
- Never use MD5, SHA-1, DES, RC4, or ECB mode for security purposes.
- Use secure random number generators (`secrets` in Python, `crypto.randomBytes` in Node, `SecureRandom` in Java).

### Error Handling & Logging
- Return generic error messages to users; log details server-side only.
- Never expose stack traces, internal paths, DB schemas, or system info to clients.
- Log security-relevant events (auth failures, access denials, input validation failures) with sufficient context.

### Dependencies
- Flag use of known-vulnerable packages when alternatives exist.
- Prefer minimal, actively maintained dependencies.

---

## Language-Specific Defaults

| Language | Key Rules |
|----------|-----------|
| JavaScript/TypeScript | Use `textContent` not `innerHTML`; `helmet` for HTTP headers; avoid `eval`/`Function()` |
| Python | Use `secrets` module for tokens; `bleach` for HTML; avoid `pickle` with untrusted data; use `subprocess` with `shell=False` |
| Java | Use PreparedStatement; avoid `Runtime.exec()` with user input; use `SecureRandom` |
| Go | Use `html/template` not `text/template` for web; avoid `os/exec` with user-controlled args |
| C/C++ | Prefer `strncpy`/`snprintf`; validate buffer sizes; avoid gets/scanf; use address sanitizers in builds |
| SQL | Always parameterize; never `EXECUTE` dynamic strings with user input |

---

## When to Flag to the Developer

Always add a comment or warning when:
- A pattern has inherent risk even when used correctly (e.g., `eval`, `dangerouslySetInnerHTML`, `exec`)
- A security control is the caller's responsibility (e.g., "ensure this is called only after authentication")
- A placeholder exists where a real secret must be injected

---

## OWASP Top 10 Mapping

Every code change should be mentally checked against:
1. A01 Broken Access Control → enforce authz at resource level
2. A02 Cryptographic Failures → use strong algorithms, encrypt sensitive data
3. A03 Injection → parameterize all external data
4. A04 Insecure Design → apply secure-by-default patterns
5. A05 Security Misconfiguration → explicit configs, no defaults
6. A06 Vulnerable Components → flag outdated/vulnerable packages
7. A07 Auth Failures → strong auth, rate limit, MFA where appropriate
8. A08 Software Integrity → verify dependencies and artifacts
9. A09 Logging Failures → log security events, not secrets
10. A10 SSRF → validate and allowlist outbound request targets
