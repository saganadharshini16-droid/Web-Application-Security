# Lab 02 – Security Controls Review

## Aim
Review common web security controls in the authorized local training application.

## Checklist
- [ ] Authentication is required for protected functions.
- [ ] Authorization is checked on the server for each protected request.
- [ ] A normal user cannot access another user's private data.
- [ ] Session identifiers are not exposed in URLs.
- [ ] Session cookies use appropriate Secure, HttpOnly and SameSite attributes.
- [ ] Logout invalidates the session.
- [ ] Error responses do not reveal stack traces or secrets.
- [ ] Sensitive data is transmitted only over HTTPS in deployments that handle real data.
- [ ] Input is validated server-side.
- [ ] Database access uses parameterized queries or safe ORM APIs.
- [ ] Security-relevant events are logged without recording secrets.

## Procedure
1. Confirm the lab target and test account roles.
2. For each control, define the expected secure behavior.
3. Perform only the minimum interaction needed to verify that behavior.
4. Record actual observations and the response.
5. Mark each control Pass, Fail, Not Tested or Not Applicable.
6. For a failure, describe the risk and recommended remediation.
7. Retest after applying a fix.

## Result
No result is pre-filled. Complete the checklist from actual lab observations.
