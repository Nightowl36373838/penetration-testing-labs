# Query Gate — MySQL Enumeration and SQL Exploration

## Objective

Access the MySQL service in the authorized lab, navigate database structures and locate the hidden lab data.

## Tools and services

- Nmap
- MySQL client
- SQL

## Methodology

### 1. Reconnaissance

Nmap identified a running MySQL service on **TCP port 3306**.

The general scan command used in the warmup labs was:

```bash
nmap <target_ip> -sV -vvv
```

### 2. MySQL connection

The walkthrough records connecting to the MySQL service using the `root` account:

```bash
mysql -u root -h <target_host> -P 3306 -p
```

- `-u root` specifies the MySQL root username.
- `-h <target_host>` specifies the database host.
- `-P 3306` specifies the MySQL port.
- `-p` prompts for the password.

The published article describes successful access using the default root credentials in the training environment. No credential value is published here.

### 3. Database enumeration

The following SQL statements were used:

```sql
SHOW DATABASES;
SELECT DATABASE();
SHOW TABLES;
USE <database_name>;
SELECT * FROM <table_name>;
```

- `SHOW DATABASES;` lists databases available to the account.
- `SELECT DATABASE();` displays the currently selected database.
- `SHOW TABLES;` lists tables in the selected database.
- `USE <database_name>;` selects a database.
- `SELECT * FROM <table_name>;` retrieves rows from the specified table.

These commands were used to navigate the database and locate the lab flag.

## Observations

- MySQL was identified on TCP port 3306.
- The lab allowed connection using the MySQL `root` account and default credentials.
- SQL commands were used to enumerate databases and tables and locate the flag.

The published article does not provide database names, table names, exact server version or flag value.

## Security implications

A database service exposed to untrusted networks, especially one permitting privileged access with default credentials, can expose sensitive information and enable unauthorized database modification.

## Defensive recommendations

- Do not expose MySQL directly to untrusted networks.
- Restrict database connections to approved application hosts and administrators.
- Replace default credentials and avoid using the root account for routine application access.
- Create dedicated accounts with least-privilege permissions.
- Require encrypted connections where appropriate.
- Patch the database server and audit authentication and query activity.

## Key takeaway

Database services are high-value assets. Network exposure, weak credentials and excessive privileges can turn a database into a major security risk.

## Evidence

The original Medium article contained lab screenshots, but the image files are no longer available. No replacement screenshots are presented as original evidence.

## Scope

Performed in a Hackviser training environment for educational purposes.
