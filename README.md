# Hackviser Penetration Testing Labs

A practical cybersecurity portfolio documenting four authorized, hands-on labs completed in Hackviser. The exercises focus on service discovery, enumeration, controlled access to exposed services, and basic database interaction.

> **Scope and authorization:** All activity documented here was performed in Hackviser-provided training environments. Do not run these techniques against systems you do not own or have explicit permission to test.

## Lab index

| Lab | Focus | Recorded learning outcome |
|---|---|---|
| [Arrow](./01-arrow/README.md) | Telnet service discovery and access | Nmap identified an open Telnet service; Telnet was used as the lab entry point. |
| [File Hunter](./02-file-hunter/README.md) | FTP enumeration and file access | Nmap service enumeration was followed by an FTP connection and completion of the lab flag objective. |
| [Secure Command](./03-secure-command/README.md) | SSH service discovery and access | Nmap identified SSH; access to the lab environment enabled discovery of hidden flags. |
| [Query Gate](./04-query-gate/README.md) | MySQL service discovery and SQL exploration | Nmap identified MySQL; SQL commands were used to inspect databases/tables and complete the lab flag objective. |

## Skills demonstrated

- Network reconnaissance and port/service discovery with Nmap
- Enumeration of exposed network services
- Working with Telnet, FTP, SSH and MySQL in a controlled lab
- Basic SQL navigation and database inspection
- Recording technical observations and communicating remediation
- Applying an authorized, evidence-based testing workflow

## Repository structure

```text
.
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

## How to use this portfolio

Each lab folder contains a short report covering the objective, approach, observations, security implications, and defensive recommendations. Add your own sanitized screenshots to the relevant `screenshots/` folder and link them from that lab's report.

## Evidence and accuracy notes

This first version records only the outcomes available in my lab notes. Exact commands, target addresses, ports, credentials, flags, screenshots, and detailed vulnerability conclusions have not been added because they were not retained in those notes. Where relevant, the lab report marks these details as **to be added from personal lab evidence** rather than guessing.

Before publishing:
1. Add screenshots that you captured yourself and are permitted to share.
2. Remove passwords, tokens, session cookies, private IPs if you do not want them public, and any platform-restricted solution content.
3. Do not publish live credentials or actual flag values.
4. Confirm Hackviser's terms allow publication of the level of walkthrough detail you intend to share.

## Disclaimer

This repository is for educational and defensive cybersecurity learning. Testing was limited to authorized training environments. The author does not endorse or accept responsibility for unauthorized access to third-party systems.
