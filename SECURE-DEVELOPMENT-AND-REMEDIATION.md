# Secure Development and Remediation Recommendations

## Access control
- Enforce authorization in trusted server-side code.
- Check ownership, role and tenant boundaries for every sensitive operation.
- Deny by default and apply least privilege.
- Test direct object references and administrative functions with separate test roles.

## Authentication and sessions
- Use secure password hashing with an established password-hashing algorithm.
- Offer MFA, especially for privileged and sensitive actions.
- Rate-limit login, recovery and verification flows.
- Rotate session identifiers after login and privilege changes.
- Set suitable cookie attributes and invalidate sessions on logout.

## Input and injection prevention
- Prefer parameterized database queries.
- Use safe framework APIs instead of constructing commands from user input.
- Validate data types, lengths, ranges and business constraints on the server.
- Encode output for the correct context.
- Avoid exposing detailed internal errors to end users.

## Cryptography and sensitive data
- Minimize sensitive data collection and retention.
- Use TLS for data in transit.
- Use vetted cryptographic libraries and appropriate key management.
- Never hard-code secrets in source control.
- Store passwords using dedicated password hashing, not reversible encryption or plain hashes.

## Configuration and dependencies
- Remove default accounts and unnecessary services.
- Separate development, test and production configuration.
- Keep frameworks and dependencies supported and patched.
- Maintain a software bill of materials where appropriate.
- Verify dependency sources and protect CI/CD pipelines.

## Logging and exceptional conditions
- Log security-relevant events with timestamps and useful context.
- Protect logs from unauthorized access and tampering.
- Alert on suspicious patterns and assign response ownership.
- Never log passwords, session tokens or unnecessary sensitive data.
- Fail securely, use controlled error messages, and roll back incomplete transactions.

## Verification
After remediation:
1. Re-run the original test case in the authorized environment.
2. Confirm the issue no longer reproduces.
3. Run relevant regression tests.
4. Check that the fix has not broken legitimate user workflows.
5. Record the retest date, version and result.
