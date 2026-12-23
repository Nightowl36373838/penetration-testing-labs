# Query Gate — MySQL Service Enumeration

## Overview

Query Gate is a Hackviser training lab documented as an exercise in identifying a MySQL service and exploring database contents using SQL.

## Objective

Discover the database service exposed by the authorized lab target, connect within the training environment, and use SQL to inspect database structures and complete the lab objective.

## Tools and concepts

- Nmap
- MySQL client
- SQL
- Database and table enumeration

## Methodology

1. Used Nmap to identify services on the Hackviser target.
2. Identified MySQL as a service of interest.
3. Connected to the MySQL service within the lab.
4. Used SQL commands to explore databases and tables.
5. Completed the lab's flag objective.

Exact target address, port, commands, credentials, database/table names, and flag value are not present in the retained notes. Add these only from your own lab evidence.

## Findings

- **Service identified:** MySQL
- **Discovery method:** Nmap
- **Recorded outcome:** Connected to MySQL, navigated database structures with SQL, and completed the lab flag objective.

## Security implications

An unnecessarily exposed database service can increase the attack surface. Weak credentials, excessive database privileges, insecure network exposure, and unpatched database software can put data at risk.

## Defensive recommendations

- Do not expose database ports directly to untrusted networks.
- Restrict database access to approved application hosts and administrators.
- Use unique, strong credentials and rotate them according to policy.
- Apply least-privilege permissions to database accounts.
- Encrypt connections where supported.
- Patch the database server and audit access regularly.

## Evidence

Add sanitized screenshots to `screenshots/`. Suggested evidence:
- Nmap output identifying MySQL.
- Redacted database connection and SQL exploration evidence.
- Lab completion evidence with credentials and flag values obscured.

## Lessons learned

The exercise demonstrated how network reconnaissance can identify database services and how database structure can be explored using SQL in a controlled environment.

## Scope

This activity was performed in a Hackviser training environment. It must not be replicated against systems without explicit authorization.
