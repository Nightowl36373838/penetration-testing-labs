# Ticket Sales — IDOR

## Executive summary

This assessment examined an object-level access-control weakness in the ticket-sales workflow functionality. The reported test result indicates that changing a client-controlled object identifier allowed an operation to cross the expected user-authorization boundary.

## Objective

The exercise tested whether object-level authorization was enforced when interacting with ticket-sales functionality. Requests were inspected and manipulated to determine whether a changed object reference could cross user boundaries.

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

Observed result: The tester reports that changing an object identifier enabled access to or modification of another user’s data in the ticket-sales workflow.

Affected functionality: Ticket-sales workflow.

Evidence: See the numbered images in the `evidence/` directory. The images are supplied as supporting evidence from the exercise; request-specific values are not transcribed into this report.

## Security impact

Depending on the affected operation, unauthorized access or modification could expose ticket information, alter a transaction or booking, or affect the integrity of ticket records. The exact business impact depends on the endpoint and fields affected.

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
