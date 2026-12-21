
# API Security Review Report

## 1. Executive Summary

- Project name:
- Technology stack:
- Review date:
- Review scope:
- Audit rounds completed:
- Total confirmed findings:
- Fixed and verified findings:
- Remaining findings:

## 2. Severity Summary

| Severity      | Confirmed | Fixed and Verified | Remaining |
|---------------|-----------|--------------------|-----------|
| Critical      |           |                    |           |
| High          |           |                    |           |
| Medium        |           |                    |           |
| Low           |           |                    |           |
| Informational |           |                    |           |

## 3. Security Category Coverage

| Category                              | Status | Evidence or Limitations |
|---------------------------------------|--------|-------------------------|
| Authentication                        |        |                         |
| Authorization and IDOR                |        |                         |
| Input Validation                      |        |                         |
| Injection                             |        |                         |
| Secrets Management                    |        |                         |
| CORS                                  |        |                         |
| Error Handling                        |        |                         |
| Rate Limiting and Resource Protection |        |                         |
| Dependencies                          |        |                         |
| Logging and Monitoring                |        |                         |

Allowed statuses:

- PASS
- FAIL
- PARTIAL
- NOT_CHECKED
- NOT_APPLICABLE

## 4. Detailed Findings

For every finding, include:

- Finding ID:
- Title:
- Security category:
- Severity:
- Confidence:
- Affected file and line:
- Redacted evidence:
- Potential impact:
- Recommended remediation:
- Verification method:
- Fix classification:
- Fix attempts:
- Final status:

Allowed finding statuses:

- OPEN
- FIXED_VERIFIED
- FIXED_UNVERIFIED
- NEEDS_HUMAN_DECISION
- BLOCKED
- DISMISSED_WITH_EVIDENCE

FIXED_UNVERIFIED indicates that a remediation change
was applied but required verification remains incomplete.

Do not include FIXED_UNVERIFIED findings in the
fixed-and-verified count.

For rejected changes, retain the finding status as OPEN
and record the approval status as REJECTED.

## 5. Fixed Items

| Finding ID | Changes Made | Verification Result |
|------------|--------------|---------------------|
|            |              |                     |

## 6. Fix Attempt History

| Finding ID | Attempts (Maximum 3) | Result |
|------------|----------------------|--------|
|            |                      |        |

Record unsuccessful attempts and blocked findings.

## 7. Audit Round History

| Round | New Findings | Verified Fixes | Remaining Findings |
|-------|--------------|----------------|--------------------|
|       |              |                |                    |

- Dynamically add a row for each completed audit round.
- Do not include unused or unexecuted rounds.
- Maximum audit rounds: 4.
- Record the reason the audit loop stopped.
- Document any remaining unresolved findings.

## 8. Testing and Verification

### Baseline

- Build status:
- Tests executed:
- Tests passed:
- Tests failed:
- Tests skipped:
- Application startup:

### Post-Fix Verification

- Build status:
- Tests executed:
- Tests passed:
- Tests failed:
- Tests skipped:
- Regression tests added:
- Application startup:
- Security issue re-verification:

Record actual commands and results.

Never report zero executed tests as successful
test verification.

## 9. Secret Scanning

- Scanner used:
- Scan mode:
- Files scanned:
- Files excluded:
- Potential matches:
- Confirmed exposures:
- False positives:
- Sensitive scanning authorization:
- Limitations:
- Credential rotation recommendations:

Never disclose raw secret values.

## 10. Items Requiring Human Decisions

| Finding ID | Proposed Change | Reason for Approval | Approval Status |
|------------|-----------------|---------------------|-----------------|
|            |                 |                     |                 |

Record findings blocked after three fix attempts.

## 11. Files Changed

| File Path | Change Description | Finding ID |
|-----------|--------------------|------------|
|           |                    |            |

Preserve unrelated developer modifications.

## 12. Limitations and Areas Not Checked

Document:

- Missing test coverage.
- Unavailable dependencies.
- Unavailable vulnerability advisories.
- Unsupported stack-specific checks.
- Missing environment configuration.
- Excluded sensitive files.
- Deployment infrastructure outside scope.
- Other verification limitations.

## 13. Safety Compliance

- Authorized scope respected:
- Existing tests preserved:
- No raw secrets disclosed:
- No unauthorized risky fixes:
- No state-changing Git commands:
- Maximum four audit rounds respected:
- Maximum three fix attempts per finding respected:

Document deviations honestly.

## 14. Final Conclusion

Summarize verified security improvements,
remaining findings, and required developer decisions.

When justified, state:

"No findings in the checked categories."

Never claim that the application is fully secure.
