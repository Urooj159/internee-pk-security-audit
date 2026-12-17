# OWASP Juice Shop Practice Summary

## Environment
Local Docker-based OWASP Juice Shop at `http://localhost:3000`.

## Challenges reported completed
1. Score Board
2. Privacy Policy
3. Exposed Metrics
4. Error Handling

## Additional exercises
- Malformed login input triggered the Error Handling challenge notification; this is not proof of SQL injection.
- Search input tests did not demonstrate JavaScript execution; no successful XSS was demonstrated.
- A ZAP HTML export is included as `Combined_Target_ZAP_Report.html`. Its report parameters include both `http://localhost:3000` and `https://www.internee.pk`; it must not be described as a Juice Shop-only scan.

## Separation
All Juice Shop challenge results belong only to the local training environment and must not be attributed to Internee.pk.
