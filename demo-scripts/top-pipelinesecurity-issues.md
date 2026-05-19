# Top CI/CD Pipeline Security Issues

## A03 – Injection

### Script Injection
- Unsanitized user inputs (PR titles, branch names, issue body) interpolated directly into `run:` steps
- Allows arbitrary command execution in the pipeline runner context
- Example vulnerable pattern:
  ```yaml
  - run: echo "PR title: ${{ github.event.pull_request.title }}"
  ```
- Fix: assign to an intermediate environment variable first:
  ```yaml
  - env:
      PR_TITLE: ${{ github.event.pull_request.title }}
    run: echo "PR title: $PR_TITLE"
  ```

### Action Injection
- Malicious or compromised third-party Actions executing in your pipeline context
- Attacker-controlled Actions can exfiltrate secrets, modify artifacts, or pivot to cloud resources

---

## A02 – Secrets & Credential Exposure

- Hardcoded secrets, tokens, and API keys in workflow YAML or referenced shell scripts
- Secrets leaked via `echo`, debug output (`ACTIONS_STEP_DEBUG=true`), or unhandled error messages
- Overly broad token scopes — using `permissions: write-all` when only `contents: read` is needed
- Long-lived PATs (Personal Access Tokens) used instead of short-lived OIDC-federated credentials
- Secrets scoped at the repository or organization level but available to all workflows and environments

---

## A06 – Vulnerable & Untrusted Components (Supply Chain)

- Actions pinned to **mutable tags** (`uses: actions/checkout@v4`) instead of immutable commit SHAs
  - A tag can be force-pushed to point at malicious code at any time
  - Fix: `uses: actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683 # v4.2.2`
- Unpinned build dependencies — vulnerable to **dependency confusion** and **typosquatting** attacks
- No SBOM (Software Bill of Materials) generation for build outputs
- No build provenance attestation (SLSA level compliance not enforced)
- Third-party Actions used without reviewing source code or verifying publisher identity

---

## A05 – Security Misconfiguration

### `pull_request_target` Privilege Escalation
- Using `pull_request_target` trigger combined with `actions/checkout` of the fork's `head.sha`
- Runs untrusted fork code in a privileged context with access to repository secrets
- One of the most exploited GitHub Actions misconfigurations

### Overpermissioned `GITHUB_TOKEN`
- Default or explicit `permissions: write-all` grants excessive access
- Every job should declare the minimum required permissions explicitly

### Misconfigured Triggers
- Missing `if:` conditions allow security jobs to be skipped on certain branches or event types
- Workflow `if:` bypass — logic errors that let attackers craft events to skip required checks

### Self-Hosted Runner Isolation
- Self-hosted runners shared across trust boundaries (public fork PRs vs. internal protected branches)
- Persistent runner state between jobs enables environment poisoning attacks
- No runner group isolation between production and development workloads

### Missing Branch Protection
- No required reviewers for changes to `.github/workflows/` — pipeline changes bypass code review
- No required status checks — security scan jobs can be skipped before merge

---

## A01 – Broken Access Control

- No **environment protection rules** — deployments to production without required human approvers
- Secrets available to all jobs instead of scoped to specific protected environments
- No **deployment branch policies** — any branch can trigger a production deployment
- Missing CODEOWNERS entries for `.github/workflows/` — anyone can modify pipeline definitions
- Reusable workflows (`workflow_call`) invoked from untrusted contexts without caller validation

---

## A08 – Software & Build Integrity Failures

- No artifact signing — container images and release binaries published without cryptographic signatures
- No signature verification at deployment time — unsigned artifacts deployed without challenge
- No build provenance (who built what, from what commit, with what inputs) — SLSA non-compliant
- Workflow YAML changes not subject to the same review requirements as application code
- Build artifacts not stored in a trusted, access-controlled registry with immutable tags

---

## A09 – Logging & Monitoring Failures

- No audit trail for pipeline configuration changes (workflow file edits, secret rotation)
- Missing alerts on unexpected secret access patterns or anomalous runner behavior
- Debug logging (`ACTIONS_STEP_DEBUG`) left enabled in production workflows — can expose secrets in logs
- No centralized log aggregation for pipeline execution — security events go undetected
- Insufficient retention of pipeline logs for incident investigation

---

## A07 – Authentication Failures

- Long-lived static credentials (PATs, service account passwords) instead of OIDC federation
- No MFA enforcement on accounts with pipeline administration access
- Shared service account credentials used across multiple pipelines without rotation
- Cloud credentials stored as long-lived secrets rather than obtained via OIDC at runtime

---

## Summary Table

| OWASP Category | Issue | Severity |
|---|---|---|
| A03 Injection | Script injection via `${{ github.event.* }}` in `run:` | Critical |
| A03 Injection | Compromised/malicious third-party Action execution | Critical |
| A02 Cryptographic/Secrets | Hardcoded credentials in workflow YAML | Critical |
| A06 Vulnerable Components | Actions pinned to mutable tags (not SHA) | High |
| A06 Vulnerable Components | No SBOM or build provenance | High |
| A05 Misconfiguration | `pull_request_target` + fork checkout | Critical |
| A05 Misconfiguration | `permissions: write-all` on GITHUB_TOKEN | High |
| A05 Misconfiguration | Self-hosted runners shared across trust boundaries | High |
| A01 Access Control | No environment protection rules for production | High |
| A01 Access Control | No CODEOWNERS on `.github/workflows/` | Medium |
| A08 Integrity | No artifact signing or verification | High |
| A08 Integrity | Workflow changes bypass code review | High |
| A09 Logging | No audit trail for pipeline config changes | Medium |
| A07 Auth Failures | Long-lived static credentials instead of OIDC | High |
