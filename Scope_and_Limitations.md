# Scope and Limitations

## In scope
- Internee.pk sign-in and session-cookie observation.
- Profile page visit and `userprofile` request observation.
- `/api/subcategories` JSON response observation.
- Review of available ZAP summary and reported CSP alerts.
- Local OWASP Juice Shop practice, clearly separated from target findings.

## Out of scope / not established
- Source-code review or database review.
- Exhaustive authenticated role/authorization testing.
- Destructive or high-volume testing.
- Confirmed exploitation of SQL injection, XSS, or CSRF.
- Proof that every response from Internee.pk lacks a CSP header.
- Attribution of combined-report alerts without examining per-site breakdown.
- Written permission or staging-environment details (not included in available evidence).

## Safety
Do not test production systems beyond explicitly authorized scope. Obtain written permission and a designated staging environment before active exploit validation.
