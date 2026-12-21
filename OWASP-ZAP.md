# OWASP ZAP (Zed Attack Proxy)

## Purpose
OWASP ZAP is a free, open-source web application security testing tool. It can proxy browser traffic, explore an application and help identify potential security issues.

## Common features
- **Automated scanner:** Performs active tests; use only where explicitly authorized.
- **Passive scanner:** Reviews observed traffic for potential issues without sending attack payloads.
- **Spider/crawler:** Discovers links and application paths.
- **AJAX Spider:** Helps explore JavaScript-heavy applications.
- **Request/response editor:** Allows inspection and controlled testing.
- **Alerts:** Lists potential findings with risk, confidence and supporting details.

## Safe local-lab workflow
1. Download ZAP from the official project site.
2. Start ZAP and choose a temporary session.
3. Launch or configure a browser through ZAP.
4. Visit only the local training target.
5. Allow passive scanning to inspect normal traffic.
6. Review alerts and read each alert's evidence and confidence.
7. If active scanning is part of the exercise, confirm the target is local and in scope before running it.
8. Validate findings manually and document false positives or limitations.

## Interpreting alerts
A scanner alert is a lead, not proof. Confirm whether the affected route and parameter exist, whether the issue is reproducible, what security boundary is affected, and what impact is realistic. Record tool version, target scope, date and test conditions.

Official download: https://www.zaproxy.org/download/
