# Arrow — Telnet Enumeration and Initial Access

## Objective

Gain initial access to the Hackviser target and practice the lab's privilege-escalation objective.

## Tools and services

- Nmap
- Telnet

## Methodology

### 1. Reconnaissance

The target was scanned to identify open ports and running services:

```bash
nmap <target_ip> -sV -vvv
```

The scan revealed an exposed Telnet service. Service/version detection helped guide the next enumeration step.

### 2. Initial access

Telnet was used to connect to the target:

```bash
telnet <target_ip>
```

The lab accepted default service credentials, providing access to the target host.

### 3. Basic system enumeration

The following commands were used:

```bash
pwd
hostname
```

- `pwd` displays the current working directory.
- `hostname` displays the system's hostname. In this lab, it was used as part of the flag-discovery objective.

## Observations

- Nmap identified an exposed Telnet service.
- Default credentials were accepted in the training environment.
- The Telnet session provided an initial foothold on the host.

The published write-up does not state the target IP, exact port/service version, credential values, or the literal flag. These details are not reproduced here.

## Security implications

Telnet does not encrypt its session by default. Credentials and session data can therefore be exposed to interception on an untrusted network. Allowing default credentials also creates a serious access-control weakness.

## Defensive recommendations

- Disable Telnet and use SSH for remote administration.
- Remove default credentials and enforce unique, strong authentication.
- Restrict administrative services to trusted management networks.
- Monitor authentication attempts and investigate unexpected remote logins.

## Key takeaway

Enumeration matters: an exposed, poorly secured legacy service can provide an attacker with an initial access path.

## Evidence

The original Medium article contained lab screenshots, but the image files are no longer available. No replacement screenshots are presented as original evidence.

## Scope

Performed in a Hackviser training environment for educational purposes.
