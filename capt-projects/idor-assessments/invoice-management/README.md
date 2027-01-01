# Invoice Management — IDOR

## Executive summary

This assessment examined an object-level access-control weakness in the invoice record access functionality. The reported test result indicates that changing a client-controlled object identifier allowed an operation to cross the expected user-authorization boundary.

## Objective

The exercise tested whether a user could access an invoice that belonged to another user by changing the invoice object reference in an application request.

## Scope and environment

- Environment: Controlled web-application training environment.
- Assessment type: Authenticated web application security testing.
- Focus: Object-level authorization for user-owned resources.
- Tools: Burp Suite and browser Developer Tools.

## Methodology

1. Navigated to the relevant application functionality while authenticated in the test environment.
2. Used Burp Suite and browser Developer Tools to inspect the associated HTTP request and response.
3. Identified the object reference supplied by the client.
4. Changed the object identifier within the authorized environment.
5. Submitted or replayed the modified request and inspected the response and application behaviour.
6. Evaluated whether the server verified that the authenticated user was authorized to access or modify the referenced object.

## Finding

Finding: Insecure Direct Object Reference (IDOR) / insufficient object-level authorization.

Observed result: The tester reports that modifying the invoice identifier allowed access to another user’s invoice. This indicates an IDOR condition caused by missing or insufficient object-level authorization.

Affected functionality: Invoice record access.

Evidence: See the numbered images in the `evidence/` directory. The images are supplied as supporting evidence from the exercise; request-specific values are not transcribed into this report.

## Security impact

Unauthorized invoice disclosure may expose customer identity, billing details, line items, balances, and business relationships. The actual impact depends on the data exposed and the reachability of the affected endpoint.

## Root-cause analysis

The observed behaviour is consistent with an authorization check that is missing, incomplete, or performed using a client-controlled identifier without validating resource ownership. Authentication alone does not establish authorization to every object in the application.

## Remediation recommendations

- Enforce server-side authorization on every read and write operation involving the affected object.
- Resolve the current user’s identity and permitted tenant/account scope from the authenticated session.
- Retrieve or update records using both the supplied object identifier and the authorized owner/tenant constraint.
- Reject unauthorized cross-user requests; do not rely on hiding identifiers in the user interface.
- Apply least privilege and deny-by-default access rules.
- Add regression tests for horizontal privilege escalation, including attempts to read and modify another user’s object.
- Log denied object-access attempts and monitor for sequential or repeated identifier probing.

## Validation and limitations

This report reflects the tester's stated outcome and the supplied screenshots. It does not assign a CVSS score or claim a particular endpoint, HTTP status code, data volume, or exploitability beyond the described observation. Those details should be added only if they are confirmed from the original test evidence.

## Conclusion

The exercise demonstrates why object-level authorization must be checked server-side for every resource operation. A user-controlled identifier must never be treated as proof that the requester is entitled to the referenced object.

## Authorization and ethics

Testing was conducted in a controlled training environment. Do not reproduce these techniques against systems without explicit authorization.
