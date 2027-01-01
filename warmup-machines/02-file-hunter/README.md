# File Hunter — FTP Enumeration and File Retrieval

## Objective

Explore the target's accessible FTP service and retrieve the hidden lab flag.

## Tools and services

- Nmap
- FTP client
- `pwd`, `ls`, `ls -la`, `chmod`, `get`, `cat`

## Methodology

### 1. Reconnaissance

The target was scanned with:

```bash
nmap <target_ip> -sV -vvv
```

The scan identified an accessible FTP service.

### 2. FTP access

The published walkthrough records connecting to the FTP target and authenticating with default credentials:

```text
ftp open <target_ip>
```

The exact FTP client syntax can vary by client; use the syntax supported by the client in the authorized lab environment.

### 3. Directory and file enumeration

The following commands were used during the lab:

```text
pwd
ls
ls -la
```

- `pwd` displays the current working directory.
- `ls` lists visible files and directories.
- `ls -la` includes hidden files and additional file details.

### 4. File retrieval

The walkthrough also records:

```text
chmod 777 <filename>
get <filename>
cat <filename>
```

- `chmod 777 <filename>` changes the file permissions to allow read, write and execute access to all users.
- `get <filename>` downloads a file from the FTP server.
- `cat <filename>` displays a file's contents.

The lab exercise used these steps to retrieve and inspect the flag file.

> **Security note:** `chmod 777` is excessively permissive and should not be treated as a recommended remediation or normal operational practice. In real environments, preserve least privilege and grant only the minimum permissions required. Do not change permissions on systems unless authorized.

## Observations

- Nmap identified an FTP service.
- Default credentials were accepted in the training environment.
- FTP access enabled directory enumeration and retrieval of the lab file.

The published article does not include the target address, exact port/service version, credential values, filename or flag value.

## Security implications

Unencrypted FTP can expose credentials and transferred data. Default credentials and overly broad file permissions can also expose sensitive files to unauthorized users.

## Defensive recommendations

- Replace unencrypted FTP with SFTP or properly configured FTPS.
- Disable anonymous or default access unless explicitly required and controlled.
- Restrict FTP access to approved users and networks.
- Apply least-privilege file and directory permissions.
- Monitor file access and transfer logs.

## Key takeaway

Service enumeration followed by careful file and directory inspection can reveal exposures that should be corrected through secure authentication and restrictive permissions.

## Evidence

The original Medium article contained lab screenshots, but the image files are no longer available. No replacement screenshots are presented as original evidence.

## Scope

Performed in a Hackviser training environment for educational purposes.
