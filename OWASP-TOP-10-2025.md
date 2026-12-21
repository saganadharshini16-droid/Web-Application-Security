# OWASP Top 10:2025 – Web Application Security Risks

The OWASP Top 10 is an awareness document, not a complete security standard or a substitute for a full risk assessment. This repository uses the current 2025 web application list.

## A01:2025 – Broken Access Control
**Meaning:** The application does not correctly enforce what an authenticated user is allowed to access or modify.

**Examples:** A user can access another user's record by changing an object identifier; a normal user can reach an administrator function; server-side checks are missing.

**Impact:** Unauthorized disclosure, modification or deletion of data and privilege escalation.

**Defences:** Enforce authorization server-side on every request; use deny-by-default and least privilege; check ownership and tenant boundaries; avoid relying on hidden UI controls; test horizontal and vertical access boundaries.

## A02:2025 – Security Misconfiguration
**Meaning:** Insecure or incomplete configuration of application, framework, server, cloud, database or security controls.

**Examples:** Default credentials, unnecessary services, verbose error pages, exposed directory listings, overly permissive CORS or missing security headers.

**Impact:** Information disclosure, unauthorized access and expanded attack surface.

**Defences:** Establish secure baselines; remove defaults and unused features; automate configuration checks; separate development and production settings; patch and review configuration regularly.

## A03:2025 – Software Supply Chain Failures
**Meaning:** Weaknesses or compromise in the software components and processes used to build, distribute and maintain an application.

**Examples:** Unmaintained dependencies, compromised packages, untrusted build actions, exposed build secrets or unsigned/unverified artifacts.

**Impact:** Malicious or vulnerable code can enter the application and affect users or infrastructure.

**Defences:** Maintain an inventory/SBOM; use trusted registries; pin and verify dependencies; scan dependencies; protect CI/CD credentials; review build permissions; verify artifact provenance and integrity.

## A04:2025 – Cryptographic Failures
**Meaning:** Sensitive data is not adequately protected through cryptography or data-handling practices.

**Examples:** Sensitive data sent without TLS, weak algorithms, poor key management, passwords stored with fast hashes, or unnecessary retention of sensitive data.

**Impact:** Exposure or alteration of credentials, personal data and business information.

**Defences:** Minimize stored sensitive data; use modern, vetted cryptographic libraries; use TLS; store passwords with dedicated password-hashing algorithms and salts; protect and rotate keys; define retention and deletion rules.

## A05:2025 – Injection
**Meaning:** Untrusted input is interpreted as part of a command or query.

**Examples:** SQL, OS command, LDAP or template injection; unsafe dynamic query construction.

**Impact:** Unauthorized data access, data modification, or execution in the context of the vulnerable component.

**Defences:** Use parameterized queries and safe APIs; avoid shell invocation where possible; validate input; apply context-aware output encoding; use least-privileged service accounts; test error and edge cases.

## A06:2025 – Insecure Design
**Meaning:** Security requirements and threat considerations are missing or inadequate in the design itself.

**Examples:** No abuse-case analysis, weak account recovery design, missing transaction limits, or workflows that trust user-controlled state.

**Impact:** Fundamental weaknesses that cannot reliably be fixed by configuration alone.

**Defences:** Perform threat modeling; define security requirements; map trust boundaries; design authorization and abuse controls; use secure design patterns; review high-risk workflows before implementation.

## A07:2025 – Authentication Failures
**Meaning:** Authentication or session management does not reliably establish and maintain identity.

**Examples:** Weak password policy, credential stuffing exposure, missing MFA for sensitive actions, predictable session IDs, or sessions not invalidated on logout.

**Impact:** Account takeover, impersonation and unauthorized actions.

**Defences:** Use MFA where appropriate; rate-limit authentication attempts; screen against known compromised passwords; use secure password hashing; rotate and invalidate sessions; provide safe recovery workflows; monitor suspicious login activity.

## A08:2025 – Software or Data Integrity Failures
**Meaning:** Software or data is trusted without sufficient verification of its source or integrity.

**Examples:** Unverified updates, insecure deserialization, untrusted plugins, or CI/CD artifacts accepted without integrity checks.

**Impact:** Unauthorized code or data may alter application behavior or compromise systems.

**Defences:** Verify signatures and hashes; use trusted sources; validate serialized data; protect build pipelines; review plugins and dependencies; restrict who can publish and deploy artifacts.

## A09:2025 – Security Logging and Alerting Failures
**Meaning:** Security-relevant events are not logged, monitored, alerted on or acted upon adequately.

**Examples:** No alert for repeated failed logins, missing records of privilege changes, logs that omit useful context, or alerts nobody reviews.

**Impact:** Attacks may continue undetected and incident response may be delayed.

**Defences:** Log authentication, authorization failures and important administrative actions; centralize and protect logs; define alert thresholds and owners; synchronize clocks; avoid logging passwords, tokens or unnecessary sensitive data; test alert response.

## A10:2025 – Mishandling of Exceptional Conditions
**Meaning:** The application does not safely handle unusual errors, resource conditions or partial failures.

**Examples:** Detailed stack traces exposed to users, fail-open authorization during an error, incomplete transactions leaving inconsistent state, or unhandled resource exhaustion.

**Impact:** Information disclosure, inconsistent data, service disruption or security controls being bypassed.

**Defences:** Fail securely; use controlled error messages; validate state transitions; implement transaction rollback; apply timeouts and resource limits; test failure paths; monitor exception patterns.

## Practical testing approach
For each category, identify the relevant asset and trust boundary, define an authorized test case, observe expected versus actual behavior, assess impact, and recommend a fix. Do not infer that a vulnerability exists solely because a scanner reports a warning; validate findings safely and manually.

## Important 2025 changes
The 2025 edition includes Software Supply Chain Failures and Mishandling of Exceptional Conditions as categories. SSRF is included within Broken Access Control, while the former Vulnerable and Outdated Components category expanded into Software Supply Chain Failures.

**Official source:** https://top10.owasp.org/
