# Lab 01 – Local Web Application Security Practice

## Aim
Learn the web request/response lifecycle and practice safe observation of common web security controls using OWASP Juice Shop in a local environment.

## Scope and authorization
Target: a local OWASP Juice Shop instance controlled by the learner. Do not substitute a public website or another person's system.

## Requirements
- Windows, macOS or Linux computer.
- Current browser.
- Burp Suite Community Edition and/or OWASP ZAP.
- OWASP Juice Shop running locally using the official project instructions.

Official project: https://owasp.org/www-project-juice-shop/

## Procedure
1. Read the official Juice Shop setup instructions and start the application locally.
2. Confirm that the application is reachable through the local address shown by the setup.
3. Open the application in a browser.
4. Open the proxy tool and route the browser through it.
5. Browse ordinary pages and observe GET and POST requests.
6. Identify request methods, paths, status codes, content types and cookie attributes.
7. Sign in using a synthetic lab account if the exercise requires authentication.
8. Compare unauthenticated and authenticated behavior only within the local lab.
9. Review passive scanner alerts, if available.
10. For every observation, record expected behavior, actual behavior, potential impact and recommended fix.
11. Stop the application and clear temporary lab credentials or captured sensitive data.

## Questions to answer
- Which requests retrieve pages or data?
- Which requests submit data?
- Which cookies are used for session handling?
- Which security headers are present?
- Does the server enforce authorization for sensitive actions?
- Which alerts require manual validation?

## Result
Complete this section only after performing the local exercise. Record factual observations in the report template. Do not claim a vulnerability was found unless it was reproduced and validated.
