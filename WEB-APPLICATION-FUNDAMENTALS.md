# Web Application Fundamentals

## 1. What is a web application?
A web application is software accessed through a web browser or HTTP-capable client. It commonly includes a client interface, a web or application server, business logic, and a database or other data store.

Examples include online banking portals, e-commerce platforms, student portals, email services and content-management systems.

## 2. Client–server architecture
- **Client:** Browser or mobile application that sends requests and displays responses.
- **Web server/reverse proxy:** Accepts connections and routes requests.
- **Application layer:** Executes business rules, validates input and enforces authorization.
- **Database/storage:** Persists application data.
- **External services:** Payment, identity, email or other APIs.

A request normally travels from the client to the server and the response returns to the client. TLS can protect data in transit between endpoints.

## 3. HTTP
HTTP (Hypertext Transfer Protocol) is an application-layer protocol used for communication between clients and servers. It follows a request/response model.

### Common methods
| Method | Typical purpose |
|---|---|
| GET | Retrieve a representation of a resource |
| POST | Submit data or request processing |
| PUT | Create or replace a resource at a known URI |
| PATCH | Partially update a resource |
| DELETE | Request deletion of a resource |
| HEAD | Retrieve response headers without the response body |
| OPTIONS | Discover communication options supported by a resource |

The method alone does not guarantee that an operation is safe or authorized. The server must enforce access rules.

### Request components
- Request line: method, path and HTTP version.
- Headers: metadata such as `Host`, `Accept`, `Content-Type`, `Authorization` and cookies.
- Optional body: submitted form data, JSON or other content.

### Response components
- Status line: HTTP version and status code.
- Headers: content type, caching, cookies and security policy.
- Optional body: HTML, JSON, file content or an error message.

### Common status codes
| Code | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 204 | No Content |
| 301 / 302 | Redirect |
| 400 | Bad Request |
| 401 | Authentication required or failed |
| 403 | Request understood but forbidden |
| 404 | Resource not found |
| 405 | Method not allowed |
| 429 | Too many requests |
| 500 | Internal server error |
| 503 | Service unavailable |

## 4. HTTPS and TLS
HTTPS is HTTP protected by TLS. TLS provides encryption, integrity protection and server authentication when certificates are correctly validated. HTTPS does not fix application-level problems such as broken authorization, injection or insecure business logic.

Good practices:
- Redirect HTTP traffic to HTTPS.
- Use valid certificates and modern TLS configuration.
- Enable HSTS where appropriate.
- Avoid mixed content.
- Never place passwords or secret tokens in URLs.

## 5. Cookies
A cookie is a small value stored by a browser and sent to matching servers according to its scope and attributes. Cookies commonly maintain sessions and preferences.

Important attributes:
- `Secure`: send only over secure transport.
- `HttpOnly`: prevent ordinary browser JavaScript from reading the cookie.
- `SameSite`: controls cross-site cookie sending behavior.
- `Path` and `Domain`: limit where the cookie is sent.
- `Expires` / `Max-Age`: control lifetime.

Cookies are not automatically secure merely because they are used for sessions. Session identifiers should be unpredictable, rotated after authentication or privilege changes, and invalidated on logout.

## 6. Sessions
HTTP is stateless. Applications often maintain user state through a session identifier, commonly stored in a cookie. The server maps that identifier to session state.

Secure session practices:
- Generate high-entropy session identifiers.
- Use HTTPS and `Secure`, `HttpOnly`, and suitable `SameSite` attributes.
- Rotate session identifiers after login and privilege changes.
- Enforce idle and absolute timeouts.
- Invalidate sessions on logout and account compromise.
- Do not store passwords or sensitive personal data directly in client-side cookies.

## 7. Authentication vs authorization
- **Authentication:** verifies who a user or service is.
- **Authorization:** decides what an authenticated identity may do.
- **Accounting/auditing:** records relevant actions for accountability.

Examples:
- Logging in with a password and MFA is authentication.
- Checking whether a user may view an administrator page is authorization.
- Recording a privileged configuration change is auditing.

Apply least privilege, deny by default, and validate authorization on the server for every sensitive operation.

## 8. Input validation and output encoding
- Validate data on the server using allowlists, type checks, length limits and business rules.
- Use parameterized queries for database access.
- Encode output for its destination context (HTML, attribute, JavaScript, URL).
- Do not rely on client-side validation as a security boundary.
- Avoid building commands or queries by concatenating untrusted input.

## 9. Web request lifecycle
1. User action causes the browser to construct a request.
2. DNS resolves the hostname.
3. A connection is established; TLS negotiation occurs for HTTPS.
4. Browser sends the HTTP request.
5. Server routes the request and authenticates the caller when required.
6. Application validates input and checks authorization.
7. Business logic accesses data or services.
8. Server creates a response and security headers.
9. Browser processes the response and updates the interface.

## 10. Security headers to understand
- `Content-Security-Policy`: restricts permitted content sources and helps mitigate some injection impact.
- `Strict-Transport-Security`: instructs browsers to use HTTPS for a period.
- `X-Content-Type-Options: nosniff`: prevents MIME-type sniffing.
- `Referrer-Policy`: limits referrer information.
- `Permissions-Policy`: controls selected browser features.
- `frame-ancestors` in CSP: controls which sites may embed a page.

Headers must be configured for the application's requirements; copying a policy without testing can break functionality.
