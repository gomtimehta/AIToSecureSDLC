# Test Security Review - Quick Reference

Quick reference for the most common test security issues and fixes.

## 🔴 Critical Issues

| Issue | ❌ Dangerous | ✅ Secure |
|-------|-------------|----------|
| **Hardcoded API Key** | `const apiKey = 'sk_live_abc123'` | `const apiKey = process.env.TEST_API_KEY` |
| **Production Credentials** | `DATABASE_URL=prod-db.company.com` | `DATABASE_URL=test-db-${uuid}.local` |
| **Real PII** | `email: 'john.doe@gmail.com'` | `email: faker.internet.email()` |
| **Committed Secrets** | `.env.test` in Git with secrets | Add to `.gitignore`, use CI secrets |

## 🟡 High Priority Issues

| Issue | ❌ Dangerous | ✅ Secure |
|-------|-------------|----------|
| **Token in Logs** | `console.log(response)` | `console.log(sanitize(response))` |
| **Real SSN** | `ssn: '123-45-6789'` | `ssn: '000-00-0000'` (invalid but formatted) |
| **Screenshot w/ PII** | `await page.screenshot()` | `await page.screenshot({ mask: [page.locator('.sensitive')] })` |
| **Production DB** | Using prod DB in tests | Isolated test DB, synthetic data |

## 🟢 Best Practices

### Test Data Generation

```typescript
import { faker } from '@faker-js/faker';
import { randomUUID } from 'crypto';

// ✅ Secure test user factory
export function createTestUser() {
  return {
    id: randomUUID(),
    email: `test+${randomUUID()}@example.com`,
    name: faker.person.fullName(),
    phone: faker.phone.number('555-01##'),  // Safe range
    ssn: '000-00-0000',  // Invalid but valid format
    address: faker.location.streetAddress(),
  };
}
```

### Sanitize Logs

```typescript
// ✅ Safe logging with redaction
function sanitizeForLog(obj: any): any {
  const sensitive = ['password', 'token', 'apiKey', 'secret', 'authorization'];
  return JSON.parse(JSON.stringify(obj, (key, value) => 
    sensitive.some(s => key.toLowerCase().includes(s)) ? '[REDACTED]' : value
  ));
}

console.log('Response:', sanitizeForLog(apiResponse));
```

### Test Database Setup

```typescript
// ✅ Secure test DB
export async function setupTestDatabase() {
  const testDbName = `test_${randomUUID()}`;
  const dbUrl = process.env.TEST_DATABASE_URL;
  
  // Guard against production
  if (!dbUrl || dbUrl.includes('prod') || dbUrl.includes('production')) {
    throw new Error('Refusing to use production database in tests');
  }
  
  // Create isolated schema
  await db.raw(`CREATE DATABASE ${testDbName}`);
  return testDbName;
}
```

### Environment Variables

```bash
# ❌ NEVER commit .env.test with real secrets
.env.test  # Add to .gitignore

# ✅ Load from CI/CD secrets at runtime
# GitHub Actions example:
env:
  TEST_API_KEY: ${{ secrets.TEST_API_KEY }}
  TEST_DB_URL: ${{ secrets.TEST_DB_URL }}
```

## 🔍 Pre-Commit Checklist

Before committing test code:

- [ ] No hardcoded secrets (API keys, tokens, passwords)
- [ ] No real PII (use faker.js or similar)
- [ ] Logs redact sensitive fields
- [ ] `.env.test` in `.gitignore`
- [ ] Test DB is isolated, not production
- [ ] Test credentials are test-only, minimal permissions
- [ ] Screenshots/videos mask sensitive UI elements
- [ ] Security controls tested, not bypassed

## 🛠️ Tools

**Secret Detection**:
```bash
# Scan for secrets before commit
git diff --staged | grep -E '(password|secret|api[_-]?key|token).*=.*["\047]'

# Or use dedicated tools
npm install -g @trufflesecurity/trufflehog
trufflehog filesystem tests/
```

**Dependency Audit**:
```bash
npm audit --audit-level=moderate
pip-audit
```

**Test Data Generators**:
- Faker.js: `npm install @faker-js/faker`
- Python Faker: `pip install faker`

## 📋 Quick Audit Script

```bash
#!/bin/bash
# quick-test-security-audit.sh

echo "Scanning test files for security issues..."

# Check for hardcoded secrets
if grep -r -E 'sk_live_|pk_live_|ghp_|AKIA' tests/; then
  echo "❌ Potential secrets found in tests/"
  exit 1
fi

# Check for real-looking emails (not @example.com)
if grep -r -E '[a-z0-9]+@(?!example\.com)[a-z0-9]+\.(com|org|net)' tests/; then
  echo "⚠️  Potential real email addresses in tests/"
fi

# Check for committed .env files
if git ls-files | grep -E '\.env\.(test|local)'; then
  echo "❌ .env files committed to Git"
  exit 1
fi

echo "✅ Basic test security checks passed"
```

## 🎯 Common Patterns by Framework

### Vitest / Jest

```typescript
// ✅ Mock authentication properly
import { generateTestToken } from './test-utils';

test('protected endpoint requires auth', async () => {
  const token = await generateTestToken({ role: 'user' });
  const response = await request(app)
    .get('/api/protected')
    .set('Authorization', `Bearer ${token}`);
  expect(response.status).toBe(200);
});
```

### Playwright

```typescript
// ✅ Mask sensitive fields in screenshots
await page.locator('#password').fill(process.env.TEST_PASSWORD);
await page.screenshot({ 
  mask: [
    page.locator('#password'),
    page.locator('.credit-card'),
    page.locator('.ssn')
  ] 
});
```

### Pytest

```python
# ✅ Secure test fixture
import os
from faker import Faker

fake = Faker()

@pytest.fixture
def test_user():
    return {
        'email': f'test+{uuid.uuid4()}@example.com',
        'name': fake.name(),
        'api_key': os.environ['TEST_API_KEY']  # From CI secrets
    }
```

## 📚 References

- [OWASP Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [NIST 800-218 SSDF](https://csrc.nist.gov/publications/detail/sp/800-218/final)
- [GitHub Secret Scanning](https://docs.github.com/en/code-security/secret-scanning)
- [Test Security Review Skill](./SKILL.md)

---

**Remember**: If you wouldn't put it in a public GitHub repo, don't put it in your tests!
