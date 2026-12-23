# Secure Command — SSH Access and System Enumeration

## Objective

Use the SSH service to access the authorized lab host, enumerate the system and locate hidden flag information.

## Tools and services

- Nmap
- SSH
- `whoami`, `pwd`, `ls`, `cd`, `su`, `ls -la`

## Methodology

### 1. Reconnaissance

The target was scanned using:

```bash
nmap <target_ip> -sV -vvv
```

The scan revealed an active SSH service.

### 2. SSH connection

The provided lab username and password were used to connect:

```bash
ssh username@<target_host>
```

### 3. System enumeration

The following commands were used:

```bash
whoami
pwd
ls
cd <directory>
su
ls -la
```

- `whoami` confirms the currently logged-in user.
- `pwd` displays the present working directory.
- `ls` lists visible files and directories.
- `cd <directory>` changes the working directory.
- `su` switches to another user account. The lab walkthrough records switching to root using the default password.
- `ls -la` lists all files, including hidden files.

## Observations

- Nmap identified SSH as an active service.
- The provided credentials enabled SSH access.
- The walkthrough records successful switching to the root account using a default password.
- System enumeration was used to locate hidden flag information.

The published article does not include the target address, SSH port/version, credential values, exact directory path or flag value.

## Security implications

SSH is a secure remote-administration protocol when correctly configured, but weak or default passwords and excessive privileges can still lead to compromise. A default root password is particularly dangerous.

## Defensive recommendations

- Replace default passwords and enforce strong, unique credentials.
- Prefer SSH key authentication and protect private keys.
- Disable direct root login where appropriate.
- Restrict SSH access to trusted hosts and management networks.
- Apply least privilege and remove unnecessary accounts.
- Monitor SSH authentication and privilege-escalation events.

## Key takeaway

A secure protocol does not compensate for weak identity and access management. Authentication hygiene and privilege control remain essential.

## Evidence

The original Medium article contained lab screenshots, but the image files are no longer available. No replacement screenshots are presented as original evidence.

## Scope

Performed in a Hackviser training environment for educational purposes.
