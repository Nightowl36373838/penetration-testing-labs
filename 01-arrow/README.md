# Arrow — Telnet Service Discovery

## Overview

Arrow is a Hackviser training lab documented as an exercise in network reconnaissance and identifying an exposed Telnet service.

## Objective

Identify the services exposed by the lab target, investigate the Telnet service, and understand the security implications of using an insecure remote-access protocol.

## Tools and concepts

- Nmap
- Telnet
- Port and service enumeration
- Remote-access security

## Methodology

1. Conducted network reconnaissance against the authorized Hackviser target using Nmap.
2. Reviewed the scan results and identified an open Telnet service.
3. Used Telnet as the entry point for the lab exercise.
4. Recorded the outcome and considered the security risks associated with the service.

## Findings

- **Observed service:** Telnet
- **Discovery method:** Nmap
- **Recorded outcome:** Telnet was the entry point in the lab.

Exact target address, port, command syntax, authentication details, and final lab objective are not present in the retained notes. Add these only from your own lab evidence; do not guess.

## Security implications

Telnet does not provide the confidentiality protections expected of modern remote administration. Credentials and session data may be exposed to network interception where traffic is not otherwise protected.

## Defensive recommendations

- Disable Telnet where it is not required.
- Use SSH for secure remote administration.
- Restrict management access to trusted networks and hosts.
- Enforce strong authentication and multi-factor authentication where supported.
- Monitor remote-access attempts and review authentication logs.

## Evidence

Place sanitized screenshots in `screenshots/` and reference them here. Suggested evidence:
- Nmap service-discovery output with sensitive details redacted.
- Telnet connection evidence with credentials and flag values hidden.

## Lessons learned

The lab reinforced the importance of service enumeration and recognizing legacy remote-access protocols as potential security weaknesses.

## Scope

This activity was performed in a Hackviser training environment. It must not be replicated against systems without explicit authorization.
