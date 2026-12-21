# Module 03 – Web Application Security

**Level:** Intermediate  
**Learning period:** 15/12/2026 – 19/12/2026  
**Focus:** Web fundamentals, OWASP risks, secure testing, vulnerability reporting and remediation.

## Overview
This repository contains learning notes and a structured, authorized web-application security lab workflow. It is designed for learning in intentionally vulnerable applications or systems for which explicit permission has been granted.

## Learning objectives
- Explain the client–server model and HTTP request/response lifecycle.
- Understand cookies, sessions, authentication and authorization.
- Study the OWASP Top 10:2025 web application risks.
- Understand the roles of Burp Suite Community Edition and OWASP ZAP.
- Follow a repeatable Identify → Test → Fix → Document workflow.
- Produce a clear vulnerability assessment report and remediation plan.

## Repository contents
| Folder/file | Purpose |
|---|---|
| `01-Web-Fundamentals/` | Web architecture, HTTP, cookies, sessions and identity |
| `02-OWASP-Top-10/` | Overview of the ten 2025 risk categories |
| `03-Tools/` | Burp Suite and OWASP ZAP notes |
| `04-Practical-Labs/` | Safe lab setup and test procedures |
| `05-Reports/` | Vulnerability report template and sample finding format |
| `06-Remediation/` | Secure coding and operational recommendations |
| `07-References/` | Official learning resources |

## Safe-use statement
Only test applications you own, intentionally vulnerable training targets, or systems for which you have explicit written authorization. Do not scan public websites, production systems, or third-party accounts without permission. Use synthetic accounts and non-sensitive test data.

## Practical status
This repository supplies the learning material, lab instructions, and report templates. It does **not** claim that a live application was tested or that vulnerabilities were discovered. Add factual results only after carrying out the lab. Screenshots and screenshot evidence are intentionally excluded from this repository.

## Suggested learning workflow
1. Read the fundamentals notes.
2. Review all OWASP Top 10:2025 categories.
3. Install the tools from their official sources.
4. Run the labs only against a local training application.
5. Record actual observations in the report template.
6. Apply and verify remediation in the training application.

## Tools
- [Burp Suite Community Edition](https://portswigger.net/burp/communitydownload)
- [OWASP ZAP](https://www.zaproxy.org/download/)
- [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/)

## References
See [`07-References/REFERENCES.md`](07-References/REFERENCES.md).

## Disclaimer
This repository is for education and defensive security practice. The author is not responsible for misuse. Always follow applicable laws, platform terms, and written authorization boundaries.
