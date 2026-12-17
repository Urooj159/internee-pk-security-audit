# Testing Methodology

## Approach
A limited, non-destructive review was documented using browser inspection, developer tools, and OWASP ZAP. The actual website assessment is kept separate from local Juice Shop practice.

## Internee.pk observations
- Sign-in page and account experience were visited.
- Session-cookie attributes were inspected in Chrome Developer Tools.
- `GET userprofile` was observed with HTTP `200 OK`.
- `/api/subcategories` was observed returning JSON with HTTP `200 OK`.
- Response-header names were noted from the inspected response view.
- Previously reported ZAP summary: 20 alerts — 7 Medium, 7 Low, 6 Informational, 0 High reported.
- Reported CSP alert names are recorded in `02-InterneePK-Website-Audit/Security_Headers.md`.

## Cookie observation
| Attribute | Recorded state | Interpretation |
|---|---|---|
| HttpOnly | Blank / unchecked | Potential hardening gap; confirm on the exact session cookie and response |
| Secure | Enabled | Positive observation |
| SameSite | Lax | Positive baseline; not a complete CSRF assessment |

## SQLi, XSS, and CSRF
No SQLi alert was reported in the available scan summary. No successful XSS execution was demonstrated. CSRF protection was not conclusively verified. These are reported as not detected or inconclusive, not as proof of absence.

## ZAP report provenance
The archived HTML export's included-sites list contains both `http://localhost:3000` and `https://www.internee.pk`. It is retained as a combined-target export. Do not attribute alerts to one site without checking the report's site-specific breakdown.

## Limitations
The original Internee.pk-only ZAP export, request/response captures for every test, and written staging authorization were not present in the supplied archive. No intrusive testing of the production site is claimed.
