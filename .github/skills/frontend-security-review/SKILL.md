---
name: frontend-security-review
description: 'Review front-end code and UI components for security issues, especially around user input handling. Use when writing or reviewing code that contains user input fields, forms, dynamic rendering, client-side storage, or third-party scripts. Also use for general front-end security audits. Trigger phrases: user input field, form security, review frontend, front-end security, XSS, CSRF, input validation, sanitize input, secure form, review UI code, client-side security, render user data, innerHTML, dangerouslySetInnerHTML, front-end auth, secure storage, cookie security, CSP, content security policy, review React/Vue/Angular component.'
argument-hint: 'Paste or describe the component, form, page, or front-end feature to review. Include framework (React, Vue, Angular, vanilla JS) if known.'
---

# Front-End Security Review

## Purpose

Perform a structured security review of front-end code — forms, components, dynamic rendering, client-side storage, and third-party integrations — to identify vulnerabilities and enforce secure input handling, output encoding, and access control patterns before code reaches production.

---

## When to Use

- Writing or reviewing any component that renders user-supplied data
- Adding or modifying forms, search boxes, file uploads, or any user input field
- Reviewing dynamic HTML rendering (innerHTML, dangerouslySetInnerHTML, v-html, [innerHTML])
- Auditing client-side authentication and token storage
- Evaluating third-party script integrations (analytics, chat widgets, CDN-loaded libraries)
- Reviewing Content Security Policy (CSP) configuration
- Assessing how sensitive data (tokens, PII) is stored or transmitted client-side
- General front-end security audit of a page, route, or component

---

## Review Procedure

### Step 1 — Gather Context

Collect as much context as possible before starting:

- Framework in use (React, Vue, Angular, Svelte, vanilla JS/TS)
- Component or page code — especially anything that accepts or renders user data
- API calls the component makes (endpoints, auth headers)
- Any existing CSP headers or security configuration
- Libraries used for form handling, sanitization, or auth

If context is missing, ask the user to share the component file or describe the feature being built.

---

### Step 2 — Input Handling Review

Examine every field, parameter, or data source that accepts user input:

| Check | What to Look For |
|-------|-----------------|
| Validation | Is input validated on the client for type, length, format, and allowed characters? (Note: client-side validation is UX only — always enforce server-side too) |
| Sanitization | Is user data sanitized before being passed to any rendering, storage, or API call? |
| Allow-listing | Are accepted values constrained to an explicit allow-list (file types, roles, categories)? |
| Length limits | Are `maxLength` or equivalent limits enforced on all text inputs? |
| File uploads | Are file types restricted by MIME type *and* extension? Is file size capped? |
| Uncontrolled inputs | Are there any inputs whose values flow directly into DOM APIs, eval(), or URL construction? |

Reference: [Input Security Patterns](./references/input-security-patterns.md)

---

### Step 3 — Output Encoding & XSS Prevention

Trace how user-supplied data reaches the DOM or other outputs:

1. **Identify all rendering paths** — Find every place where a variable is written into the UI.
2. **Check for unsafe APIs** — Flag any use of:
   - `innerHTML`, `outerHTML`, `insertAdjacentHTML` (vanilla JS)
   - `dangerouslySetInnerHTML` (React)
   - `v-html` (Vue)
   - `[innerHTML]` binding (Angular)
   - `document.write()`, `eval()`, `Function()`, `setTimeout(string)`, `setInterval(string)`
3. **Verify safe alternatives are used** — `textContent`, `innerText`, framework template bindings that auto-escape.
4. **Check URL construction** — User data in `href`, `src`, `action`, or `window.location` must be validated and encoded. Reject `javascript:` and `data:` URI schemes.
5. **Review third-party HTML** — Any HTML received from an API or third party must be sanitized with a trusted library (DOMPurify) before rendering.

For each unsafe pattern found:

```
// ❌ Unsafe — XSS risk
element.innerHTML = userInput;

// ✅ Safe
element.textContent = userInput;

// ✅ Safe — when HTML rendering is required
import DOMPurify from 'dompurify';
element.innerHTML = DOMPurify.sanitize(userInput);
```

---

### Step 4 — CSRF Protection Review

Evaluate how state-changing operations are protected:

| Check | What to Verify |
|-------|---------------|
| CSRF tokens | State-changing forms include a CSRF token submitted with the request |
| SameSite cookies | Auth session cookies use `SameSite=Strict` or `SameSite=Lax` |
| Custom headers | AJAX/fetch state-changing requests include a custom header (e.g., `X-Requested-With`) to prevent simple cross-origin requests |
| Origin validation | The server validates the `Origin` or `Referer` header for sensitive operations |
| Double-submit | If stateless CSRF protection is used, verify the token in the cookie matches the token in the request |

---

### Step 5 — Authentication & Authorization (Client-Side)

Review how the front end handles identity and access:

| Area | What to Check |
|------|---------------|
| Token storage | Auth tokens are stored in **HttpOnly cookies**, not `localStorage` or `sessionStorage` (which are XSS-accessible) |
| Token exposure | Tokens are not appended to URLs, logged to the console, or included in error reports |
| Session expiry | The UI handles token expiry and refresh correctly; expired sessions redirect to login |
| Route guards | Protected routes/pages check authorization before rendering — not just at the top-level layout |
| Role-based UI | UI elements hidden by role checks are also restricted server-side — hiding is not authorization |
| Logout | Logout clears all tokens, session data, and sensitive state from memory and storage |

---

### Step 6 — Client-Side Storage Review

Audit everything stored in the browser:

| Storage Type | Risk | Rule |
|---|---|---|
| `localStorage` | Readable by any JS on the page (XSS) | Never store tokens, keys, or sensitive PII |
| `sessionStorage` | Same XSS risk as localStorage | Never store tokens or sensitive data |
| Cookies | Exposed if not `HttpOnly`; CSRF risk if not `SameSite` | Auth cookies must be `HttpOnly`, `Secure`, `SameSite=Strict/Lax` |
| IndexedDB | XSS-accessible | Do not store sensitive credentials or tokens |
| Memory (JS variables) | Cleared on page unload | Preferred for short-lived tokens if HttpOnly cookies are not possible |

---

### Step 7 — Third-Party Scripts & Supply Chain

Review external scripts and dependencies loaded by the page:

1. **Inventory all third-party scripts** — CDN-loaded libraries, analytics, chat widgets, ad scripts.
2. **Check Subresource Integrity (SRI)** — All external `<script>` and `<link>` tags should include `integrity` and `crossorigin` attributes.
3. **Review Content Security Policy (CSP)** — A strict CSP should:
   - Use nonces or hashes, not `'unsafe-inline'`
   - Avoid `'unsafe-eval'`
   - Restrict `script-src`, `connect-src`, `img-src`, and `frame-src` to known origins
   - Include `default-src 'none'` as a baseline
4. **Audit npm/yarn dependencies** — Flag packages with known vulnerabilities or that are unmaintained.
5. **Check for prototype pollution** — Libraries that merge or extend objects with user-controlled keys are a risk.

```html
<!-- ✅ External script with SRI -->
<script
  src="https://cdn.example.com/lib.min.js"
  integrity="sha384-<hash>"
  crossorigin="anonymous">
</script>

<!-- ❌ No integrity check — supply chain risk -->
<script src="https://cdn.example.com/lib.min.js"></script>
```

---

### Step 8 — Sensitive Data Exposure

Check how sensitive data is handled in the front end:

- **Console logs** — No tokens, user PII, or API keys logged in production code. Remove all `console.log` calls with sensitive data.
- **Error tracking** — Ensure error reporting tools (Sentry, Datadog) are configured to scrub sensitive fields before sending.
- **Source maps** — Production source maps should not be publicly accessible; they expose application logic.
- **Hardcoded values** — No API keys, secrets, or internal service URLs hardcoded in client-side code. Use environment variables injected at build time for public-safe config only.
- **Network tab** — Sensitive data in request bodies is expected; ensure it does not appear in URL query strings where it would be logged by proxies and servers.

---

### Step 9 — Generate Findings Report

For each issue found, document:

```
**Finding**: [Short title]
**Severity**: Critical / High / Medium / Low / Informational
**Location**: [Component name, file path, or line reference]
**Description**: [What the issue is and why it matters]
**Evidence**: [Code snippet or description of the vulnerability]
**Recommendation**: [Specific remediation with a corrected code example where possible]
**OWASP Reference**: [e.g., A03:2021 – Injection (XSS)]
```

---

## OWASP Top 10 Mapping

| OWASP Category | Relevant Review Steps |
|----------------|-----------------------|
| A01 – Broken Access Control | Steps 5, 6 |
| A02 – Cryptographic Failures | Steps 6, 8 |
| A03 – Injection (XSS, HTML Injection) | Steps 2, 3 |
| A04 – Insecure Design | Steps 2, 4, 5 |
| A05 – Security Misconfiguration | Steps 4, 7 |
| A06 – Vulnerable and Outdated Components | Step 7 |
| A07 – Identification and Authentication Failures | Step 5 |
| A08 – Software and Data Integrity Failures | Step 7 |
| A09 – Security Logging and Monitoring Failures | Step 8 |

---

## References

- [Front-End Security Checklist](./references/frontend-checklist.md) — Component-level review checklist
- [Input Security Patterns](./references/input-security-patterns.md) — Safe input handling patterns by framework
