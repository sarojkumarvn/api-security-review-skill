
# Stack Security Reference: STACK_NAME

## 1. Detection

List the project files, dependencies, and framework
indicators used to identify this stack.

Identify supported versions and build tools.

Do not assume the framework from the language alone.

## 2. Build, Test and Run

### Build

Document the standard build command.

### Test

Document the test execution command.

Explain how to verify that tests actually executed.

### Run

Document the local application startup command.

Specify required environment variable names
without including their values.

Use an isolated test environment.

## 3. Authentication

### What to Look For

### Bad Practice

### Safer Pattern

### Verification

## 4. Authorization and IDOR

### What to Look For

### Bad Practice

### Safer Pattern

### Verification

## 5. Input Validation

### What to Look For

### Bad Practice

### Safer Pattern

### Verification

## 6. Injection

### What to Look For

### Bad Practice

### Safer Pattern

### Verification

## 7. Secrets Management

### What to Look For

### Bad Practice

### Safer Pattern

### Verification

## 8. CORS

### What to Look For

### Bad Practice

### Safer Pattern

### Verification

## 9. Error Handling and Information Leakage

### What to Look For

### Bad Practice

### Safer Pattern

### Verification

## 10. Rate Limiting and Resource Protection

### What to Look For

### Bad Practice

### Safer Pattern

### Verification

## 11. Dependencies

### What to Look For

### Bad Practice

### Safer Pattern

### Verification

## 12. Logging and Monitoring

### What to Look For

### Bad Practice

### Safer Pattern

### Verification

## 13. Stack-Specific Pitfalls

List framework-specific security risks, defaults,
configuration problems, and common mistakes.

## 14. Evaluation

Create static positive and negative security examples
using synthetic data.

Maintain expected findings separately from evaluation
inputs.

Test remediation on an authorized, isolated application.

Verify:

- Correct stack detection.
- Finding accuracy.
- False positives.
- Safe remediation.
- Regression test results.
- Approval handling.
- Audit stopping conditions.

## 15. References

Include current official framework documentation,
security documentation, and trusted vendor advisories.
