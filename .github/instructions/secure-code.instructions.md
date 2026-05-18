---
description: "Use when writing, editing, or reviewing source code in any language. Enforces secure coding standards at the file level — input validation, output encoding, secrets handling, auth patterns, cryptography, and OWASP Top 10 mitigations. Trigger phrases: write code, create function, implement, add endpoint, build feature, fix bug, refactor."
applyTo: "**/*.{js,ts,jsx,tsx}"
---

# Secure Code Standards

## Input Validation (apply to every function that accepts external data)

- Validate type, length, format, and range **before** processing — reject early, fail safe.
- Use allow-lists over deny-lists for accepted values (file extensions, content types, roles).
- Never trust data from: query params, request bodies, headers, cookies, environment, files, DB, or inter-service calls.
- Enforce maximum lengths on all string inputs to prevent buffer and memory exhaustion.

## Output Encoding

- HTML context → `textContent` (JS),
- SQL context → parameterized queries / prepared statements only. No string interpolation.

## Secrets & Configuration

- Zero hardcoded secrets. Use `os.environ`, `process.env`, Azure Key Vault, AWS Secrets Manager, or HashiCorp Vault.
- `.env` files must be in `.gitignore`. Add a comment `# inject via environment` where a secret is needed.
- Rotate secrets via config — code must not need to change when a secret rotates.

## Authentication & Authorization

- Every endpoint/function that accesses resources must check authorization, not just authentication.

## Error Handling

- Log full error details server-side (structured logs). Return only a generic message + correlation ID to the caller.
- Never expose: stack traces, file paths, DB schema names, internal service names, or library versions.
- Use typed exception hierarchies — catch specific exceptions, not bare `except Exception`.

## Logging

- Log: auth successes/failures, privilege escalation, access denials, input validation failures, key operations.
- Never log: passwords, tokens, secrets, full credit card numbers, SSNs, session IDs, or PII in plaintext.
- Use structured logging (JSON) with correlation IDs to enable tracing without leaking context.
