
# Core API Security Checklist

This checklist defines ten security review categories.

It is informed by OWASP API Security, OWASP Top 10,
ASVS, and applicable framework documentation.

These categories are not a one-to-one reproduction
of the official OWASP API Security Top 10.

## 1. Authentication

### What to Look For

- Protected endpoints accessible without authentication.
- Weak password storage.
- Plaintext passwords.
- Missing token signature verification.
- Missing token expiration checks.
- Insecure session management.
- Weak password reset mechanisms.
- Insecure default credentials.
- Missing protection against repeated failed logins.

### Verification

Verify that valid credentials succeed and missing,
invalid, or expired credentials are rejected.

## 2. Authorization and IDOR

### What to Look For

- Missing resource ownership checks.
- Missing tenant or organization isolation.
- Privilege escalation.
- Client-controlled roles or permissions.
- Access to administrative endpoints by ordinary users.
- Unauthorized access to another user's resources.
- Excessive response data exposure.
- Unauthorized modification of object properties.

### Verification

Use separate synthetic users to verify authorized
and unauthorized resource access.

Verify both object-level and function-level permissions.

## 3. Input Validation

### What to Look For

- Unvalidated request bodies.
- Unvalidated path and query parameters.
- Missing required-field validation.
- Missing length and range restrictions.
- Invalid enum values.
- Mass assignment.
- Unsafe file uploads.
- Unrestricted user-controlled outbound URLs.
- Missing validation of third-party API responses.

### Verification

Check valid, invalid, missing, and boundary inputs.

Ensure invalid input receives an appropriate response.

## 4. Injection

### What to Look For

- SQL constructed using user-controlled string concatenation.
- Unsafe NoSQL queries.
- Command construction using user input.
- Unsafe expression evaluation.
- Unsafe template interpolation.
- Dynamic query identifiers without allowlist validation.

### Verification

Inspect parameter binding and input handling.

Use harmless local regression tests with synthetic inputs.

Do not perform destructive exploitation.

## 5. Secrets Management

### What to Look For

- Hardcoded API keys.
- Hardcoded passwords.
- Hardcoded JWT signing secrets.
- Credentials in source configuration.
- Secrets in logs or API responses.
- Insecure fallback credentials.
- Committed private key material.
- Excessive secret access.

Use the redacting secret scanner.

Inspect sensitive files only through explicitly
authorized redacted scanning.

Never print credential values.

### Verification

Confirm credentials are supplied through appropriate
external configuration or secret-management mechanisms.

Document scanner exclusions, false positives,
and credential rotation requirements.

## 6. CORS

### What to Look For

- Unnecessarily permissive allowed origins.
- Wildcard origin policies on sensitive services.
- Unsafe origin reflection.
- Overly broad credentialed cross-origin access.
- Unnecessary methods or headers.
- Incorrect handling of preflight requests.

Public APIs may intentionally use permissive CORS.

Evaluate the actual API contract and trust model.

### Verification

Verify permitted origins and unapproved origins
using safe local requests.

## 7. Error Handling and Information Leakage

### What to Look For

- Stack traces returned to clients.
- Database exception details.
- Internal filesystem paths.
- Credentials in error responses.
- Detailed authentication failure information.
- Exposed debug endpoints.
- Sensitive management endpoint responses.

### Verification

Trigger controlled validation and application errors.

Confirm responses do not reveal unnecessary
internal implementation details.

## 8. Rate Limiting and Resource Protection

### What to Look For

- Unlimited authentication attempts.
- Missing pagination or result limits.
- Excessive request body sizes.
- Missing timeouts.
- Unbounded queries and expensive operations.
- Unrestricted file uploads.
- Sensitive business operations without abuse controls.
- Missing outbound request restrictions.

Consider reverse proxies and gateway controls
when they are within authorized review scope.

### Verification

Inspect configured limits.

Use small controlled boundary tests.

Do not perform load testing or denial-of-service attacks.

## 9. Dependencies and Supply Chain

### What to Look For

- Known vulnerable direct dependencies.
- Known vulnerable transitive dependencies.
- Unsupported framework versions.
- Unnecessary dependencies.
- Unpinned or untrusted package sources.
- Missing dependency inventories or lockfiles
  where applicable.
- Unused exposed API versions.

### Verification

Resolve the actual dependency versions.

Check trusted advisory databases and vendor advisories
when network access and authorization are available.

Record advisory identifiers and affected versions.

If current advisory data is unavailable, mark
advisory coverage as NOT_CHECKED.

Do not invent vulnerability identifiers.

Request approval before major or breaking upgrades.

## 10. Logging and Monitoring

### What to Look For

- Missing authentication failure events.
- Missing security-relevant audit events.
- Sensitive credentials in log messages.
- Unnecessary personal information in logs.
- Log injection or unsafe log formatting.
- Missing visibility into authorization failures.

### Verification

Generate safe synthetic security events.

Confirm useful events are recorded without revealing
credentials or unnecessary personal information.

## Coverage Status

Use one of:

- PASS: Applicable checks completed without findings.
- FAIL: Confirmed unresolved security findings.
- PARTIAL: Some applicable checks remain unverified.
- NOT_CHECKED: Checks could not be performed.
- NOT_APPLICABLE: Category does not apply, with justification.

### Coverage Status Precedence

If multiple statuses apply to a security category:

- FAIL: At least one confirmed unresolved vulnerability exists.
- PARTIAL: Some checks completed, but verification is incomplete,
  and no confirmed unresolved vulnerability was identified.
- NOT_CHECKED: Applicable checks could not be performed.
- PASS: All applicable checks completed without findings.
- NOT_APPLICABLE: The category does not apply.

FAIL takes precedence over PARTIAL.

Always document incomplete checks separately, even when
the overall category status is FAIL.


## References

Prefer official standards and current vendor guidance.

- OWASP API Security:
  https://owasp.org/www-project-api-security/

- OWASP API Security Top 10:
  https://owasp.org/API-Security/editions/2023/en/0x11-t10/

- OWASP Top 10:2025:
  https://top10.owasp.org/

- OWASP ASVS:
  https://owasp.org/www-project-application-security-verification-standard/

- OWASP Cheat Sheet Series:
  https://cheatsheetseries.owasp.org/

- Open Source Vulnerabilities:
  https://osv.dev/

- GitHub Advisory Database:
  https://github.com/advisories

Use Stack Overflow only as supplementary troubleshooting
material, not as the primary security authority.

Verify current versions and recommendations before use.
