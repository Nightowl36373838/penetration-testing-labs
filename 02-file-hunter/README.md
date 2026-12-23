# File Hunter — FTP Enumeration

## Overview

File Hunter is a Hackviser training lab documented as an exercise in network service enumeration and interacting with an FTP service.

## Objective

Identify exposed services on the authorized lab target, investigate FTP, and complete the lab's file/flag objective.

## Tools and concepts

- Nmap
- FTP client
- Service enumeration
- File-transfer access controls

## Methodology

1. Used Nmap to enumerate ports and identify services on the Hackviser target.
2. Reviewed the results and identified FTP as a service of interest.
3. Connected to the FTP service in the lab.
4. Completed the lab's flag objective.

Exact target address, port, commands, authentication method, file paths, and flag value are not present in the retained notes. Add details only after checking your own lab history or screenshots.

## Findings

- **Service investigated:** FTP
- **Discovery method:** Nmap service/port enumeration
- **Recorded outcome:** Connected through FTP and completed the lab flag scenario.

## Security implications

FTP deployments may expose credentials and transferred data if an unencrypted configuration is used. Weak access controls or anonymous access can also expose files that should not be publicly reachable.

## Defensive recommendations

- Prefer SFTP or FTPS over unencrypted FTP.
- Disable anonymous access unless there is a documented business requirement.
- Apply least-privilege permissions to FTP accounts and directories.
- Restrict access by network location and monitor file-transfer activity.
- Keep server software patched and review access logs.

## Evidence

Add sanitized screenshots to `screenshots/`. Suggested evidence:
- Nmap output identifying the FTP service.
- FTP session showing the authorized lab interaction, with credentials and flag values redacted.

## Lessons learned

The exercise provided practice in moving from service discovery to focused enumeration of a file-transfer service.

## Scope

This activity was performed in a Hackviser training environment. It must not be replicated against systems without explicit authorization.
