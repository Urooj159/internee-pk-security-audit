# Project Overview
**Project:** Security Audit of Internee.pk Website

## Purpose
Review selected web-security controls around the Internee.pk public site and account experience, document observable behavior, and recommend defensive improvements.

## Objectives
1. Inspect the sign-in and session-cookie configuration.
2. Observe profile-related and API responses.
3. review available results for SQL injection and cross-site scripting indicators.
4. assess whether CSRF protections can be verified from available evidence.
5. review reported HTTP security-header and Content Security Policy observations.
6. practise web-security concepts separately in local OWASP Juice Shop.

## Scope and constraints
The recorded review includes `https://www.internee.pk`, the sign-in experience, an authenticated profile visit, the `userprofile` request, and `/api/subcategories`. The recorded work is observational and non-destructive. No staging URL or written authorization for intrusive production testing is included in the supplied evidence. Accordingly, the report does not claim exhaustive penetration testing.

## Tools
OWASP ZAP, Google Chrome, Chrome Developer Tools, Docker Desktop, and OWASP Juice Shop.

## Outcome
The evidence supports a limited set of observations and hardening recommendations. It does not establish exploitable SQLi, XSS, or CSRF vulnerabilities.
