# Internee.pk Website Security Audit

A practical web application security assessment focused on identifying potential security weaknesses, reviewing security controls, and documenting findings using **OWASP ZAP** and established web security testing practices.

## Project Overview

This project evaluates selected security aspects of the Internee.pk website, with particular attention to authentication, user profiles, API responses, input handling, and HTTP security configurations.

The assessment also includes separate hands-on exercises using **OWASP Juice Shop**, an intentionally vulnerable application designed for security learning and practice.

The purpose is to develop practical web application security testing skills, understand common vulnerabilities, and document recommendations for improving application security.

## Objectives

- Review login and authentication security.
- Examine user profile security and session-related settings.
- Inspect publicly accessible API endpoints and responses.
- Assess potential SQL Injection (SQLi) risks.
- Evaluate Cross-Site Scripting (XSS) risks.
- Review Cross-Site Request Forgery (CSRF) protections.
- Inspect HTTP security headers.
- Document observations, limitations, and remediation recommendations.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| OWASP ZAP | Web application security scanning |
| Google Chrome | Browser-based inspection and testing |
| OWASP Juice Shop | Controlled vulnerability practice |
| Markdown | Technical documentation |
| CSV | Security findings register |
| Python / PDF tools | Report preparation |

## Project Structure

```text
internee-pk-security-audit/
│
├── README.md
│
├── documentation/
│   ├── Project_Overview.md
│   ├── Testing_Methodology.md
│   ├── Scope_and_Limitations.md
│   └── FINAL_SUBMISSION_CHECKLIST.md
│
├── audit-findings/
│   ├── Login_Security_Findings.md
│   ├── User_Profile_Findings.md
│   ├── API_Test_Results.md
│   ├── SQLi_Test_Results.md
│   ├── XSS_Test_Results.md
│   ├── CSRF_Test_Results.md
│   ├── Security_Headers.md
│   └── Findings_Register.csv
│
├── juice-shop-practice/
│   ├── Practice_Summary.md
│   ├── SQLi_Results.md
│   └── XSS_Results.md
│
├── evidence/
│   └── EVIDENCE_INDEX.md
│
└── reports/
    └── Security_Audit_Final_Report.pdf
```

## Areas Assessed

### 1. Authentication and Login Security
Reviewed the login interface and observable session-related security settings.

### 2. User Profile Security
Examined accessible user profile functionality and relevant security considerations.

### 3. API Security
Inspected selected accessible API endpoints and their HTTP responses.

### 4. SQL Injection Testing
Reviewed potential SQL injection exposure through controlled input testing. No confirmed SQL injection vulnerability is claimed.

### 5. Cross-Site Scripting (XSS)
Reviewed input-handling behavior and documented testing observations. No successful XSS execution is claimed for the Internee.pk assessment.

### 6. CSRF Testing
Documented CSRF-related checks and the limitations of the available verification evidence.

### 7. HTTP Security Headers
Reviewed observable response headers and documented potential configuration improvements.

## OWASP Juice Shop Practice

OWASP Juice Shop was used separately as a controlled learning environment to practise web application security concepts.

Documented exercises include:

- Score Board
- Privacy Policy
- Exposed Metrics
- Error Handling
- SQL Injection testing attempts
- XSS testing attempts

**Important:** Juice Shop practice results are not presented as vulnerabilities discovered in Internee.pk.

## Findings and Reporting

The project includes:

- Individual security testing records.
- A consolidated findings register.
- Testing methodology and scope documentation.
- Evidence index and supporting screenshots.
- A security audit report with observations and recommendations.

Findings are classified according to the available testing evidence. An issue that was not detected or conclusively verified is not described as a confirmed vulnerability.

## Security and Ethical Considerations

- Testing should be conducted only with appropriate authorization.
- No destructive testing or unauthorized data access is intended.
- Sensitive credentials, session tokens, and personal information must not be published.
- Evidence should be sanitized before public sharing.
- OWASP Juice Shop exercises are kept separate from the website assessment.

## Limitations

This assessment is limited to the pages, endpoints, browser observations, and testing evidence documented in the project.

Automated scanning and limited manual checks cannot guarantee that an application is free from vulnerabilities. Some security controls, particularly CSRF protections, may require additional authorized testing to verify conclusively.

## Learning Outcomes

Through this project, practical experience was developed in:

- Web application security assessment.
- OWASP Top 10 security concepts.
- Automated vulnerability scanning with OWASP ZAP.
- HTTP request and response analysis.
- Authentication and session security review.
- Security documentation and findings reporting.
- Ethical security testing practices.

## Disclaimer

This repository is intended for educational and portfolio purposes. It documents security testing observations and controlled practice exercises. It does not claim to represent a comprehensive penetration test or an official security certification of Internee.pk.

---

**Project:** Internee.pk Website Security Audit  
**Focus:** Web Application Security  
**Primary Tool:** OWASP ZAP  
**Practice Environment:** OWASP Juice Shop  
**Documentation:** Markdown, CSV, and PDF
