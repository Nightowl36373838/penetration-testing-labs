# IDOR Vulnerability Assessments

## Executive overview

This portfolio documents three practical web-application security exercises involving Insecure Direct Object Reference (IDOR), an access-control weakness in which an application accepts a client-controlled object reference without correctly verifying whether the authenticated user is authorized to access or modify the referenced resource.

The exercises cover invoice records, ticket-sales functionality, and account-profile updates. Testing used Burp Suite and browser Developer Tools to inspect and manipulate HTTP requests and observe application responses.

## Assessment summary

| Assessment | Functionality | Reported outcome |
|---|---|---|
| [Invoice Management](./invoice-management/README.md) | Invoice record access | Changing an invoice reference exposed another user’s invoice. |
| [Ticket Sales](./ticket-sales/README.md) | Ticket workflow | Changing an object reference enabled access to or modification of another user’s data. |
| [Account Management](./account-management/README.md) | Profile/account update | Changing an account reference enabled access to or modification of another user’s data. |

## Methodology

1. Identify the application function and the object reference used in its HTTP request.
2. Capture and inspect the request using Burp Suite or browser Developer Tools.
3. Modify the object identifier within the authorized test environment.
4. Replay or submit the request and inspect the response and resulting application state.
5. Determine whether the server enforced authorization for the referenced object.
6. Record evidence, assess business impact, and recommend server-side controls.

## Tools

- Burp Suite: request interception, inspection, modification, and replay.
- Browser Developer Tools: Network-panel inspection of browser requests and responses.

## Overall security observations

The reported results indicate missing or insufficient object-level authorization checks. The application appears to have relied on client-supplied object identifiers without consistently verifying that the authenticated user was entitled to the requested resource.

## Recommended controls

- Enforce authorization on every object read, update, and delete operation on the server.
- Derive user and tenant scope from the authenticated session, not from untrusted request parameters.
- Query objects using both the object identifier and the authorized owner/tenant context.
- Apply deny-by-default access control and least privilege.
- Add automated cross-user authorization tests for all object endpoints.
- Log and monitor repeated attempts to access objects outside a user’s permitted scope.
- Treat UUIDs or other hard-to-guess identifiers only as defence-in-depth; they do not replace authorization.

## Risk rating note

A final severity or CVSS score is not assigned in this compilation because the complete endpoint behaviour, authentication prerequisites, data sensitivity, and operational impact have not been independently measured. Severity should be scored per affected endpoint using the verified evidence and the organization's risk model.

## Evidence handling

Evidence images are included in each assessment's `evidence/` folder. Obvious profile and invoice identity fields have been masked in the compiled copies. Review every image before making the repository public, particularly request URLs, headers, cookies, tokens, identifiers, and any personal data that may remain.

## Scope and ethics

These exercises were performed in controlled training environments. The techniques and findings are documented for education and authorized security testing only. No real third-party systems are in scope.
