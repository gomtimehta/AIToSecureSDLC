---
name: test-security-review
description: 'Review test code (unit, integration, E2E, performance) for security vulnerabilities including hardcoded secrets, exposed PII, insecure test data, credential leaks, and security control bypasses. Use when writing or reviewing test files, test fixtures, test data generators, mock configurations, CI/CD test pipelines, or performing security audits of test suites. Trigger phrases: review test security, secure test code, test has secrets, hardcoded credentials in tests, test data security, test fixture security, mock data security, sanitize test output, test logs expose data, review test suite, E2E test security, integration test security, test configuration security, test environment variables.'
argument-hint: 'Paste or describe the test file, test suite, test fixture, or testing configuration to review. Include testing framework (Jest, Vitest, Mocha, Pytest, JUnit, Playwright, Cypress) if known.'
---

# Test Security Review

## Purpose

Perform a structured security review of test code, test data, fixtures, mocks, and testing infrastructure to identify and prevent credential leaks, PII exposure, insecure test data practices, and security control bypasses that could compromise the application or expose sensitive information.

---

## Why Test Security Matters

Tests are often overlooked in security reviews, yet they pose significant risks:

- **Version Control Exposure** — Test files committed with real credentials or PII can be mined from Git history
- **CI/CD Leakage** — Test logs, artifacts, screenshots, and videos may expose secrets or sensitive data
- **Production Data Risk** — Tests using production data copies violate compliance (GDPR, HIPAA, PCI-DSS)
- **Supply Chain Attack Surface** — Compromised test dependencies or fixtures can inject malicious code
- **False Security Posture** — Tests that bypass security controls mask real vulnerabilities
- **Developer Access Escalation** — Test credentials with elevated permissions create backdoors

**Industry Standard**: Treat test code with the same security rigor as production code (OWASP SAMM, NIST 800-218).

---

## When to Use

- Writing or reviewing unit, integration, E2E, or performance tests
- Creating test fixtures, seed data, or mock responses
- Configuring test databases, test users, or test API keys
- Setting up CI/CD test pipelines and artifact storage
- Auditing test code for compliance (SOC2, ISO 27001, PCI-DSS)
- Debugging test failures that log sensitive information
- Reviewing test code before committing to version control
- Performing pre-deployment security checks on test suites

---

## Review Procedure

### Step 1 — Gather Context

Collect as much context as possible before starting:

- Test files and test suites (unit, integration, E2E)
- Test framework in use (Jest, Vitest, Mocha, Pytest, JUnit, Playwright, Cypress, RSpec)
- Test fixtures, seed files, and mock data files
- Test configuration files (`.env.test`, `jest.config.js`, `pytest.ini`)
- CI/CD pipeline configuration (GitHub Actions, CircleCI, Jenkins)
- Test data generators and factories
- Test database setup and teardown scripts

If context is missing, ask the user to provide the test file or describe the testing scenario.

---

### Step 2 — Secrets & Credentials Audit

Examine all test code and configuration for hardcoded or exposed secrets:

| Check | What to Look For |
|-------|-----------------|
| Hardcoded credentials | API keys, passwords, tokens, private keys, certificates embedded in test code |
| Environment variables | `.env.test`, `.env.local` files committed to Git with real secrets |
| Connection strings | Database URLs, Redis URLs, S3 buckets with access keys in plaintext |
| Test user credentials | Admin passwords, service account keys hardcoded in setup scripts |
| Mock API responses | Mocked responses that include real tokens, JWTs, or session IDs |
| Test fixtures | JSON, YAML, CSV, or SQL files with production credentials or API keys |
| Comments | Secrets left in commented code or TODO notes |
| Commit history | Secrets previously committed and removed (still in Git history) |

**Detection Commands**:
```bash
# Search for common secret patterns in test files
grep -r -E '(api[_-]?key|password|secret|token|private[_-]?key).*=.*["\047]' tests/
grep -r 'Bearer [A-Za-z0-9_-]{20,}' tests/
grep -r 'sk_live_|pk_live_|ghp_|gho_|AKIA' tests/  # Common secret prefixes

# Check for committed .env files
git ls-files | grep -E '\.env\.(test|local|development)'
```

**Remediation**:
- Use environment variables loaded at test runtime, never committed
- Use test-only credentials with minimal permissions, rotated frequently
- Use secret management tools (HashiCorp Vault, AWS Secrets Manager, Azure Key Vault)
- Add `.env.test`, `.env.local` to `.gitignore`
- Use Git hooks (pre-commit, Talisman, git-secrets) to prevent secret commits
- Rotate and revoke any exposed credentials immediately

---

### Step 3 — PII & Sensitive Data Review

Audit test data for personally identifiable information and sensitive data:

| Data Type | Risk | Secure Alternative |
|-----------|------|-------------------|
| Real names | Privacy violation, GDPR/CCPA non-compliance | Faker.js, Factory pattern with randomized names |
| Real email addresses | Spam, phishing, data breach | `test+uuid@example.com`, disposable domains |
| Real phone numbers | Privacy violation | Fake phone numbers (555-0100 to 555-0199 in US) |
| Real addresses | Privacy violation | Faker.js address generator |
| SSNs, Tax IDs | Identity theft risk | Generate fake but valid-format IDs |
| Credit card numbers | PCI-DSS violation | Test card numbers (4111111111111111) |
| Medical records | HIPAA violation | Synthetic health data generators |
| Production data dumps | Multiple compliance violations | Use data masking/anonymization tools |

**Detection**:
```python
# Example: Flag potential PII in test fixtures
import re

def audit_test_data(file_content):
    risks = []
    
    # Email pattern (not @example.com)
    if re.search(r'\b[A-Za-z0-9._%+-]+@(?!example\.com)[A-Za-z0-9.-]+\.[A-Z|a-z]{2,}\b', file_content):
        risks.append("Real email addresses detected")
    
    # SSN pattern
    if re.search(r'\b\d{3}-\d{2}-\d{4}\b', file_content):
        risks.append("Potential SSN pattern detected")
    
    # Credit card pattern
    if re.search(r'\b(?:4[0-9]{12}(?:[0-9]{3})?|5[1-5][0-9]{14}|3[47][0-9]{13})\b', file_content):
        risks.append("Credit card pattern detected")
    
    return risks
```

**Best Practices**:
- Use data generation libraries: Faker.js (JS/TS), Faker (Python), Bogus (.NET)
- Implement factory patterns for test data creation
- Never copy production databases for testing
- Use data masking tools if production-like data is required
- Document test data provenance — clearly mark data as synthetic

---

### Step 4 — Test Logging & Output Security

Review how tests log data and generate artifacts:

| Output Type | Risk | Mitigation |
|-------------|------|------------|
| Console logs | Secrets logged to CI/CD output | Sanitize logs; redact sensitive fields |
| Stack traces | Tokens, keys in error messages | Catch and sanitize exceptions before logging |
| Debug output | Full API responses with tokens | Use structured logging with explicit allow-lists |
| Screenshots (E2E) | PII, session tokens visible in UI | Mask sensitive UI elements before capture |
| Videos (E2E) | Long-lived recording of credentials | Disable for sensitive flows or mask inputs |
| Network logs | Request/response headers with auth tokens | Filter `Authorization`, `Cookie`, `X-API-Key` headers |
| Test reports | Embedded secrets in failure messages | Sanitize assertion error messages |
| Artifacts (CI/CD) | Database dumps, memory dumps | Encrypt artifacts; set short retention; restrict access |

**Example — Safe Logging**:
```typescript
// ❌ Unsafe — logs entire API response including tokens
console.log('API response:', response);

// ✅ Safe — explicit allow-list of safe fields
console.log('API response:', {
  status: response.status,
  userId: response.data.userId,
  // Omit: token, apiKey, sessionId
});

// ✅ Safe — redact sensitive fields
function sanitizeForLog(obj: any) {
  const sensitive = ['password', 'token', 'apiKey', 'secret', 'authorization'];
  return JSON.parse(JSON.stringify(obj, (key, value) => 
    sensitive.some(s => key.toLowerCase().includes(s)) ? '[REDACTED]' : value
  ));
}
console.log('API response:', sanitizeForLog(response));
```

**Playwright/Cypress Example**:
```typescript
// ✅ Mask password input in screenshots
await page.locator('#password').fill(testPassword);
await page.locator('#password').evaluate(el => el.setAttribute('type', 'text')); // Temporarily show
await page.screenshot({ mask: [page.locator('#password')] }); // Mask in screenshot
```

---

### Step 5 — Test Data Generators & Randomness

Evaluate how test data is generated:

| Check | What to Verify |
|-------|---------------|
| Randomness source | Use cryptographically secure random for sensitive test data (not `Math.random()`) |
| Predictable patterns | Avoid sequential IDs, timestamps, or guessable values that leak info |
| Collision risk | Ensure test data uniqueness to prevent race conditions and data leaks across tests |
| Realistic but fake | Data resembles production format but is clearly synthetic (e.g., `test-user-{uuid}`) |
| Deterministic seeds | Tests can use fixed seeds for reproducibility, but seeds themselves must not be secret |

**Example — Secure Test Data Factory**:
```typescript
import { faker } from '@faker-js/faker';
import { randomUUID } from 'crypto';

export class UserFactory {
  static createTestUser() {
    return {
      id: randomUUID(), // Cryptographically secure
      email: `test+${randomUUID()}@example.com`, // Clearly synthetic
      name: faker.person.fullName(), // Realistic but fake
      phone: faker.phone.number('555-01##'), // Safe range
      ssn: '000-00-0000', // Invalid but valid format
      createdAt: faker.date.recent(),
    };
  }
}
```

---

### Step 6 — Test Environment & Configuration Security

Review test environment setup and configuration:

| Area | Risk | Secure Practice |
|------|------|-----------------|
| Test databases | Using production DB | Isolated test DB, wiped between runs |
| Test API endpoints | Hitting production APIs | Mock external APIs or use dedicated test environments |
| Test credentials | Shared developer secrets | Unique credentials per developer/CI runner |
| Test environment variables | Committed `.env` files | Load from secure secret store or CI/CD secrets |
| Test container images | Embedded secrets in Dockerfiles | Use build-time secrets, multi-stage builds |
| Test IAM roles | Overly broad permissions | Least-privilege test roles with resource restrictions |
| Test network access | Unrestricted egress | Firewall rules to block production network access from tests |

**Example — Secure Test DB Setup**:
```typescript
// ✅ Secure: Isolated test database, credentials from environment
import { randomUUID } from 'crypto';

export async function setupTestDatabase() {
  const testDbName = `test_db_${randomUUID()}`;
  const dbUrl = process.env.TEST_DATABASE_URL; // From CI/CD secrets
  
  if (!dbUrl) {
    throw new Error('TEST_DATABASE_URL not set — refusing to use production DB');
  }
  
  if (dbUrl.includes('prod') || dbUrl.includes('production')) {
    throw new Error('Refusing to run tests against production database');
  }
  
  // Create isolated test schema
  await db.raw(`CREATE DATABASE ${testDbName}`);
  return testDbName;
}

export async function teardownTestDatabase(testDbName: string) {
  await db.raw(`DROP DATABASE IF EXISTS ${testDbName}`);
}
```

---

### Step 7 — Security Control Bypass Detection

Identify tests that bypass security mechanisms:

| Anti-Pattern | Why It's Dangerous | Secure Alternative |
|--------------|--------------------|--------------------|
| Mocking authentication | Masks broken auth logic | Test with real auth flow; use test credentials |
| Skipping authorization checks | Hides access control bugs | Test authorization enforcement at boundaries |
| Disabling CSRF protection | Misses CSRF vulnerabilities | Use framework-provided CSRF test helpers |
| Disabling rate limiting | Misses DoS risks | Test with rate limits enabled; adjust thresholds for tests |
| Using admin/root credentials | Over-privileges hide RBAC bugs | Test as the least-privileged user required |
| Stubbing input validation | Misses injection vulnerabilities | Test with real validators; use invalid input |
| Trusting unverified tokens | Hides token validation bugs | Generate valid tokens in tests; verify expiry/signature |

**Example — Secure Auth Testing**:
```typescript
// ❌ Dangerous — bypasses authentication entirely
jest.mock('../middleware/auth', () => ({
  authenticate: jest.fn((req, res, next) => {
    req.user = { id: 1, role: 'admin' }; // Fake user
    next();
  })
}));

// ✅ Secure — uses real auth flow with test credentials
import { generateTestToken } from './helpers';

test('should reject unauthorized access', async () => {
  const response = await request(app)
    .get('/api/admin/users')
    .set('Authorization', 'Bearer invalid_token');
  
  expect(response.status).toBe(401);
});

test('should allow authorized access', async () => {
  const testToken = await generateTestToken({ id: 1, role: 'admin' });
  
  const response = await request(app)
    .get('/api/admin/users')
    .set('Authorization', `Bearer ${testToken}`);
  
  expect(response.status).toBe(200);
});
```

---

### Step 8 — Test Dependency & Supply Chain Security

Audit test-only dependencies for vulnerabilities:

1. **Inventory test dependencies** — Libraries used only in tests (faker, supertest, msw, nock)
2. **Check for known vulnerabilities** — Run `npm audit`, `pip-audit`, `bundle audit`
3. **Review package maintainers** — Flag packages with single maintainers or recent ownership changes
4. **Check for typosquatting** — Verify package names match official registry
5. **Pin versions** — Lock test dependencies to specific versions, not `^` or `~` ranges
6. **Review transitive deps** — Test libraries may pull in vulnerable sub-dependencies
7. **Minimize test-only deps** — Each additional dependency increases attack surface

**Detection Commands**:
```bash
# Check for vulnerabilities in test dependencies
npm audit --only=dev
pip-audit --requirement requirements-test.txt

# List outdated test dependencies
npm outdated --dev
pip list --outdated

# Check for suspicious packages
npx socket security scan
```

---

### Step 9 — CI/CD Test Pipeline Security

Review how tests run in CI/CD:

| Check | What to Verify |
|-------|---------------|
| Secret injection | Secrets injected at runtime, never committed to workflow files |
| Artifact retention | Test artifacts (screenshots, videos, logs) auto-deleted after 7-30 days |
| Artifact access | Artifacts restricted to authorized users, not public |
| Environment isolation | Tests run in ephemeral environments, destroyed after execution |
| Log sanitization | CI/CD logs redact secrets (GitHub Actions: `::add-mask::`) |
| Test result publishing | Test reports don't expose sensitive data or stack traces with secrets |
| Third-party actions | CI/CD uses pinned, verified GitHub Actions (not `@latest`) |

**Example — Secure GitHub Actions Workflow**:
```yaml
name: Run Tests

on: [pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4 # Pinned, not @latest
      
      - name: Mask sensitive values
        run: |
          echo "::add-mask::${{ secrets.TEST_API_KEY }}"
      
      - name: Run tests
        env:
          TEST_DATABASE_URL: ${{ secrets.TEST_DATABASE_URL }}
          TEST_API_KEY: ${{ secrets.TEST_API_KEY }}
        run: npm test
      
      - name: Upload test artifacts
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: test-results
          path: test-results/
          retention-days: 7 # Auto-delete after 7 days
```

---

### Step 10 — Generate Findings Report

For each issue found, document:

```
**Finding**: [Short title]
**Severity**: Critical / High / Medium / Low / Informational
**Location**: [Test file, fixture, or configuration]
**Description**: [What the issue is and why it matters]
**Evidence**: [Code snippet, log output, or configuration excerpt]
**Recommendation**: [Specific remediation steps]
**Compliance Impact**: [GDPR, HIPAA, PCI-DSS, SOC2, etc.]
**Reference**: [OWASP, NIST, CWE link]
```

### Severity Guidelines

| Severity | Examples |
|----------|----------|
| **Critical** | Production credentials in test code; Production database used for testing; Real customer PII in test fixtures |
| **High** | API keys in test files; Test logs exposing tokens; Test artifacts with secrets publicly accessible |
| **Medium** | Weak test credentials; Predictable test data; Security controls bypassed in tests |
| **Low** | Test dependencies with known CVEs (low severity); Overly permissive test IAM roles |
| **Informational** | Test code style issues; Missing test coverage for security controls |

---

## Industry Standards & Compliance

| Standard | Relevant Requirements |
|----------|----------------------|
| **OWASP SAMM** | Security testing practices; Test data management |
| **NIST 800-218 (SSDF)** | Secure test environments; Test data provenance |
| **GDPR Article 25** | Data protection by design — applies to test data |
| **HIPAA** | PHI prohibited in non-production environments without de-identification |
| **PCI-DSS Req 6.4.3** | Test/dev environments separated from production; No live PANs in testing |
| **SOC2 CC6.1** | Logical access controls extend to test environments |
| **ISO 27001 A.12.1.4** | Separation of development, testing, and operational environments |

---

## Quick Reference — Common Vulnerabilities

| Vulnerability | Example | Fix |
|---------------|---------|-----|
| Hardcoded API key | `const apiKey = 'sk_live_abc123'` | Load from `process.env.TEST_API_KEY` |
| Real email in fixture | `email: 'john@gmail.com'` | `email: faker.internet.email()` |
| Token in log | `console.log(response)` | `console.log(sanitize(response))` |
| Production DB in test | `DATABASE_URL=prod.db` | Isolated test DB with synthetic data |
| Admin bypass | `req.user = {role: 'admin'}` | Use real auth flow with test credentials |
| Screenshot with PII | `await page.screenshot()` | `await page.screenshot({ mask: [sensitiveFields] })` |
| Committed .env.test | Contains real secrets | Add to `.gitignore`; rotate secrets |
| Test artifact public | Accessible via URL without auth | Restrict artifact access to authorized users |

---

## Tools & Resources

**Secret Scanning**:
- [git-secrets](https://github.com/awslabs/git-secrets) — Prevent committing secrets
- [TruffleHog](https://github.com/trufflesecurity/trufflehog) — Find secrets in Git history
- [Talisman](https://github.com/thoughtworks/talisman) — Pre-commit hook for secret detection
- [GitHub Secret Scanning](https://docs.github.com/en/code-security/secret-scanning) — Automatic secret detection

**Test Data Generators**:
- [Faker.js](https://fakerjs.dev/) — Generate fake data (JS/TS)
- [Faker](https://faker.readthedocs.io/) — Generate fake data (Python)
- [Bogus](https://github.com/bchavez/Bogus) — Generate fake data (.NET)
- [Factory Bot](https://github.com/thoughtbot/factory_bot) — Test data factories (Ruby)

**Data Masking**:
- [Microsoft Presidio](https://github.com/microsoft/presidio) — PII detection and anonymization
- [ARX Data Anonymization Tool](https://arx.deidentifier.org/) — De-identification for research

**Compliance**:
- [OWASP Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [NIST 800-218 SSDF](https://csrc.nist.gov/publications/detail/sp/800-218/final)

---

## Workflow Integration

**Pre-Commit Hook Example**:
```bash
#!/bin/bash
# .git/hooks/pre-commit

echo "Scanning for secrets in staged test files..."

# Run secret detection
git diff --staged --name-only | grep -E '^(tests?|spec|__tests__)/' | while read file; do
  if git diff --staged "$file" | grep -qE '(password|secret|api[_-]?key|token).*=.*["\047][^"\047]{8,}'; then
    echo "❌ Potential secret detected in $file"
    exit 1
  fi
done

echo "✅ No secrets detected"
```

**CI/CD Integration**:
```yaml
# Add to CI pipeline before running tests
- name: Audit test security
  run: |
    # Check for hardcoded secrets
    ! grep -r -E 'sk_live_|pk_live_|ghp_|AKIA' tests/
    
    # Check for committed .env files
    ! git ls-files | grep -E '\.env\.(test|local)'
    
    # Run dependency vulnerability scan
    npm audit --audit-level=moderate
```

---

## Summary Checklist

Before merging test code, verify:

- [ ] No hardcoded credentials, API keys, tokens, or secrets
- [ ] No real PII (names, emails, SSNs, phone numbers) in test data
- [ ] Test fixtures use synthetic data generators (Faker.js, etc.)
- [ ] Sensitive fields redacted from logs, screenshots, and artifacts
- [ ] Test database is isolated, not production
- [ ] Test environment variables loaded from secure secret store
- [ ] Security controls (auth, CSRF, rate limiting) tested, not bypassed
- [ ] Test dependencies audited for vulnerabilities
- [ ] CI/CD artifacts restricted and auto-deleted
- [ ] `.env.test`, `.env.local` in `.gitignore`
- [ ] Pre-commit hooks enforce secret scanning
- [ ] Test data provenance documented (all data is synthetic)

---

## Support & Questions

If unsure whether test data or credentials are secure, escalate to the security team before committing. When in doubt, treat all test data as if it could be publicly exposed.

**Golden Rule**: If you wouldn't want it in a public GitHub repo, don't put it in your tests.
