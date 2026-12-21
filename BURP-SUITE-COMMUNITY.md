# Burp Suite Community Edition

## Purpose
Burp Suite Community Edition is a web security testing toolkit. It can act as an intercepting proxy between a browser and a web application, allowing an authorized tester to inspect and manually modify HTTP requests and responses.

## Main components
- **Proxy:** Intercepts and displays HTTP/S traffic routed through Burp.
- **HTTP history:** Records requests and responses observed by the proxy.
- **Repeater:** Allows a request to be sent again after controlled manual edits.
- **Decoder:** Helps encode and decode common data formats.
- **Comparer:** Compares selected data items.
- **Sequencer:** Assesses randomness of tokens (availability and features vary by edition).

## Basic workflow in a local lab
1. Download Burp Suite Community Edition from PortSwigger's official site.
2. Start Burp and create a temporary project.
3. Use Burp's built-in browser, or configure a separate test browser to use Burp's proxy.
4. Browse only the local training application.
5. Review HTTP history and understand methods, paths, headers, cookies and response codes.
6. Send a selected request to Repeater to understand how server-side validation responds to controlled changes.
7. Record observations and stop testing when the authorized scope ends.

## What to inspect
- Is HTTPS used?
- Are session cookies marked Secure and HttpOnly?
- Are authentication and authorization checks performed server-side?
- Are sensitive values exposed in URLs or responses?
- Are error messages overly detailed?
- Do security headers match the application's needs?

## Limitations and cautions
Community Edition does not include every automated scanning feature available in paid editions. Proxying traffic can expose credentials and session tokens; use synthetic accounts, protect exported data, and clear lab data after practice.

Official download: https://portswigger.net/burp/communitydownload
