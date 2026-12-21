
# Stack Security Reference: STACK_NAME

## 1. Stack Detection

### Project Indicators

- Relevant project files.
- Framework dependencies.
- Package manager or build tool.
- Source directory structure.
- Framework-specific configuration files.

### Version Detection

- Language version.
- Framework version.
- Build tool version.
- Testing framework.
- Database technology.

Do not assume the framework based on the language alone.

## 2. Build, Test and Run

### Prerequisites

List the required runtime, build tools, and dependencies.

### Build Command

Provide the project's standard build command.

### Test Command

Provide the standard test execution command.

### Full Verification Command

Provide the command for complete project verification.

### Application Startup Command

Provide the standard local application startup command.

### Verification Rules

- Confirm that tests actually executed.
- Record passed, failed, and skipped tests.
- Preserve existing tests.
- Use an isolated test database.
- Never expose real environment variable values.
- Document unavailable infrastructure.

## 3. Authentication

### What to Look For

### Bad Practice Example

### Safer Implementation Example

### Verification Method

## 4. Authorization and IDOR

### What to Look For

### Bad Practice Example

### Safer Implementation Example

### Verification Method

## 5. Input Validation

### What to Look For

### Bad Practice Example

### Safer Implementation Example

### Verification Method

## 6. Injection

### What to Look For

### Bad Practice Example

### Safer Implementation Example

### Verification Method

## 7. Secrets Management

### What to Look For

### Bad Practice Example

### Safer Implementation Example

### Verification Method

Follow the core secret scanning rules.

Never include real credentials in examples,
commands, or verification output.

## 8. CORS

### What to Look For

### Bad Practice Example

### Safer Implementation Example

### Verification Method

## 9. Error Handling and Information Leakage

### What to Look For

### Bad Practice Example

### Safer Implementation Example

### Verification Method

## 10. Rate Limiting and Resource Protection

### What to Look For

### Bad Practice Example

### Safer Implementation Example

### Verification Method

## 11. Dependencies and Supply Chain

### What to Look For

### Dependency Inspection Command

### Bad Practice Example

### Safer Implementation Example

### Verification Method

### Advisory Sources

Use trusted vulnerability databases and official
framework security advisories.

Mark advisory coverage as NOT_CHECKED when current
advisory information is unavailable.

## 12. Logging and Monitoring

### What to Look For

### Bad Practice Example

### Safer Implementation Example

### Verification Method

## 13. Stack-Specific Pitfalls

Document framework-specific security risks, including:

- Insecure framework defaults.
- Authentication configuration mistakes.
- Authorization configuration mistakes.
- Database and ORM security issues.
- Middleware ordering issues.
- Development configuration exposed in production.
- Sensitive management endpoints.
- Framework-specific dependency risks.

Include only pitfalls relevant to the selected stack.

## 14. Stack-Specific Evaluation

Prepare static security evaluation fixtures and
an authorized, isolated test application.

### Evaluation Preparation

- Use synthetic credentials and test data.
- Maintain separate expected findings.
- Establish a working test baseline.
- Use an isolated database when required.
- Keep testing restricted to the local environment.

### Evaluation Checklist

| Evaluation Check                | Status |
|---------------------------------|--------|
| Correct stack detection         |        |
| All ten categories reviewed     |        |
| Expected findings identified    |        |
| False positives evaluated       |        |
| Safe fixes applied correctly    |        |
| Risky fixes require approval    |        |
| Existing tests preserved        |        |
| Regression tests executed       |        |
| Application startup verified    |        |
| Secrets correctly masked        |        |
| Fix attempt limits respected    |        |
| Audit round limits respected    |        |
| Final report completed          |        |

## 15. References

Include:

- Official framework documentation.
- Official framework security documentation.
- Official language documentation.
- Database and ORM security documentation.
- Official testing framework documentation.
- Trusted vulnerability advisory sources.
- Relevant OWASP Cheat Sheets.

Verify documentation against the project's actual
framework version.

Treat community resources such as Stack Overflow
as supplementary troubleshooting material.

## Important Rules

This stack reference supplements SKILL.md and
references/checklist-core.md.

It must never override the core security rules,
approval requirements, secret protection rules,
verification requirements, or audit limits.
