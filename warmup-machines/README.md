# Hackviser Warmup Machines — Penetration Testing Portfolio

A practical portfolio documenting four beginner-level Hackviser Warmup Machines completed by **Muse Abdulrahmon**: Arrow, File Hunter, Secure Command, and Query Gate.

The reports are based on the author's published Medium write-up, **“My Hackviser Warmup Journey: 4 Labs That Kickstarted My Penetration Testing Skills”** (29 September 2025), and preserve the techniques and outcomes described there.

> **Authorization and scope:** These activities were carried out in Hackviser training environments. The commands and techniques are documented for education and authorized security testing only. Never test systems without explicit permission.

## Projects

| Lab | Primary focus | Main services / tools |
|---|---|---|
| [Arrow](./01-arrow/README.md) | Initial access and privilege escalation | Nmap, Telnet |
| [File Hunter](./02-file-hunter/README.md) | FTP enumeration and file retrieval | Nmap, FTP, Linux file commands |
| [Secure Command](./03-secure-command/README.md) | SSH access and system enumeration | Nmap, SSH, Linux commands |
| [Query Gate](./04-query-gate/README.md) | MySQL access and database enumeration | Nmap, MySQL, SQL |

## Skills demonstrated

- Network reconnaissance and service/version detection with Nmap
- Enumeration of Telnet, FTP, SSH and MySQL services
- Working with remote command-line services in a controlled lab
- Basic Linux navigation, identity and file-permission commands
- Database discovery and SQL queries
- Identifying risks associated with default credentials and exposed services
- Translating technical observations into defensive recommendations

## Repository layout

```text
hackviser-penetration-testing-labs/
├── README.md
├── 01-arrow/
│   ├── README.md
│   └── screenshots/
├── 02-file-hunter/
│   ├── README.md
│   └── screenshots/
├── 03-secure-command/
│   ├── README.md
│   └── screenshots/
└── 04-query-gate/
    ├── README.md
    └── screenshots/
```

## Common reconnaissance command

The labs used the following Nmap command to identify open ports and running service versions:

```bash
nmap <target_ip> -sV -vvv
```

- `-sV`: probes open ports to identify service/version information.
- `-vvv`: increases verbosity to provide more detailed scan feedback.

## Key security lessons

1. Exposed services should be identified, justified, restricted and monitored.
2. Default or weak credentials can undermine otherwise useful security controls.
3. Secure protocols such as SSH still require strong authentication and sound configuration.
4. FTP and Telnet should not be exposed unnecessarily; use secure alternatives.
5. Database services should not be reachable from untrusted networks and must use least-privilege accounts.
6. File permissions should be restrictive. Broad permissions such as `777` are unsafe outside an isolated lab.

## Source and evidence

The technical narratives in these reports are based on the author's Medium article published on 29 September 2025. The original article included screenshots, but those image files are no longer available to the author. This repository therefore documents the written methodology and does not present recreated or fabricated screenshots as original evidence.

Where target addresses, exact service versions, credentials, flag values or screenshots are not included in the article, they are intentionally omitted.

## Disclaimer

This repository is an educational record of authorized Hackviser lab exercises. It is not an instruction to access, modify or test systems without written authorization.

## Portfolio Overview

This collection demonstrates practical experience in network reconnaissance, service enumeration, remote access assessment, and basic system enumeration.

Each project documents the testing methodology, technical observations, security implications, and recommended defensive measures.
