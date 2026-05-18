# Front-End Security Checklist

Use this checklist during the Front-End Security Review skill. Each section maps to a review step.

## Input Handling (Step 2)

- [ ] All text inputs have explicit `maxLength` or server-enforced length limits
- [ ] Inputs are validated against expected type and format (email, phone, date, number)
- [ ] Allow-lists are used for constrained value sets (dropdowns, roles, categories)
- [ ] Free-text inputs are treated as untrusted — never passed raw to DOM, eval(), or URLs
- [ ] File upload inputs restrict accepted MIME types and extensions (`accept` attribute + server validation)
- [ ] File size limits are enforced on upload inputs
- [ ] No hidden inputs carry security-sensitive values (roles, user IDs, permissions) that could be tampered with

## Output Encoding & XSS Prevention (Step 3)

- [ ] No use of `innerHTML`, `outerHTML`, or `insertAdjacentHTML` with user-controlled data
- [ ] No use of `dangerouslySetInnerHTML` in React without DOMPurify sanitization
- [ ] No use of `v-html` in Vue with user-controlled data
- [ ] No use of `[innerHTML]` binding in Angular with user-controlled data
- [ ] No use of `document.write()`, `eval()`, `Function()`, `setTimeout(string)`, `setInterval(string)`
- [ ] `textContent` / `innerText` used instead of `innerHTML` for plain-text rendering
- [ ] Any third-party HTML rendered in the UI is sanitized with DOMPurify before insertion
- [ ] URLs constructed with user data are validated and encoded; `javascript:` and `data:` URI schemes are rejected
- [ ] Anchor `href` and `<img>` `src` attributes populated with user data are validated before assignment

## CSRF Protection (Step 4)

- [ ] All state-changing forms include a CSRF token
- [ ] CSRF token is validated server-side on every state-changing request
- [ ] Auth session cookies are set with `SameSite=Strict` or `SameSite=Lax`
- [ ] AJAX/fetch calls for state-changing operations include a custom header (e.g., `X-Requested-With`)
- [ ] No state-changing operations triggered via GET requests

## Authentication & Authorization (Step 5)

- [ ] Auth tokens are stored in `HttpOnly` cookies, not `localStorage` or `sessionStorage`
- [ ] Tokens do not appear in URLs, query strings, or console logs
- [ ] The UI handles token expiry and redirects to login correctly
- [ ] All protected routes enforce an authorization check before rendering content
- [ ] UI-level role checks (hiding buttons/sections) are backed by server-side enforcement
- [ ] Logout clears all tokens, session data, and sensitive state (memory, storage, cookies)
- [ ] "Remember me" functionality uses a secure, HttpOnly, rotating refresh token — not a long-lived access token

## Client-Side Storage (Step 6)

- [ ] No auth tokens or secrets stored in `localStorage`
- [ ] No auth tokens or secrets stored in `sessionStorage`
- [ ] No auth tokens or secrets stored in `IndexedDB`
- [ ] Auth cookies are `HttpOnly`, `Secure`, and `SameSite=Strict` or `Lax`
- [ ] Sensitive data is cleared from storage on logout
- [ ] No sensitive data serialized into browser history via `pushState`/`replaceState`

## Third-Party Scripts & CSP (Step 7)

- [ ] All external `<script>` tags include `integrity` (SRI) and `crossorigin="anonymous"`
- [ ] All external `<link>` stylesheet tags include `integrity` and `crossorigin="anonymous"`
- [ ] A Content Security Policy (CSP) header is configured
- [ ] CSP does not use `'unsafe-inline'` for scripts
- [ ] CSP does not use `'unsafe-eval'`
- [ ] CSP `script-src`, `connect-src`, `img-src`, and `frame-src` are restricted to known, trusted origins
- [ ] Third-party scripts (analytics, chat, ad networks) are reviewed and scoped in CSP
- [ ] npm/yarn dependencies are free of known critical/high vulnerabilities (`npm audit` / `yarn audit`)
- [ ] No libraries loaded from public CDNs without SRI in production builds

## Sensitive Data Exposure (Step 8)

- [ ] No `console.log`, `console.debug`, or `console.info` calls printing tokens, PII, or credentials in production code
- [ ] Error reporting tools are configured to scrub sensitive fields before transmission
- [ ] Production source maps are not publicly accessible
- [ ] No API keys, secrets, or internal service URLs hardcoded in client-side code
- [ ] Environment variables used in client builds contain only non-secret, public-safe values
- [ ] Sensitive data is not included in URL query strings (appears in server access logs and browser history)
- [ ] Browser autofill is disabled (`autocomplete="off"`) for sensitive fields (CVV, one-time passwords, security questions)
