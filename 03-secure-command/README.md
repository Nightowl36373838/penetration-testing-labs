# Secure Command — SSH Service Discovery

## Overview

Secure Command is a Hackviser training lab documented as an exercise involving SSH discovery and access to a remote lab environment.

## Objective

Identify SSH on the authorized target, investigate the available remote-access path, and locate the lab's hidden flag evidence.

## Tools and concepts

- Nmap
- SSH
- Network reconnaissance
- Secure remote administration

## Methodology

1. Performed Nmap reconnaissance against the Hackviser lab target.
2. Identified SSH as an exposed service.
3. Investigated SSH access within the authorized training environment.
4. Explored the environment and located hidden flag(s).

Exact target address, port, command syntax, authentication details, privilege level, and flag value are not present in the retained notes. Add these only from your own lab evidence.

## Findings

- **Service identified:** SSH
- **Discovery method:** Nmap
- **Recorded outcome:** SSH access enabled exploration of the lab environment and discovery of hidden flags.

## Security implications

SSH is generally preferable to Telnet for remote administration, but it still requires secure configuration. Weak passwords, exposed management interfaces, outdated software, and excessive account privileges can increase risk.

## Defensive recommendations

- Use key-based authentication where practical and protect private keys.
- Disable direct root login where appropriate.
- Enforce strong authentication and MFA where supported.
- Restrict SSH access to trusted hosts or management networks.
- Keep the SSH server patched and monitor authentication logs.
- Apply least privilege to user accounts.

## Evidence

Add sanitized screenshots to `screenshots/`. Suggested evidence:
- Nmap output identifying SSH.
- Redacted SSH session evidence.
- A screenshot showing the lab objective completed, with flags and credentials obscured if required.

## Lessons learned

The lab reinforced the role of reconnaissance in identifying remote administration services and the importance of secure SSH configuration.

## Scope

This activity was performed in a Hackviser training environment. It must not be replicated against systems without explicit authorization.
