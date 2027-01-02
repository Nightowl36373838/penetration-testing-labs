# Password Hash Analysis & Recovery Using John the Ripper

## Project overview

A practical password-hash auditing exercise demonstrating identification of a SHA-1 hash, a dictionary-based recovery attempt with John the Ripper, and review of command-line documentation for John the Ripper and Hashcat.

The work was performed in a controlled Linux lab environment. The repository preserves the original screenshots and supplied sample hash as supporting evidence.

## Objectives

- Identify the hash format used in a supplied sample.
- Perform a controlled password-auditing exercise with John the Ripper and a wordlist.
- Review the available command-line options and usage of John the Ripper and Hashcat.
- Record the outcome and distinguish tools actually executed from tools whose documentation was reviewed.

## Tools and environment

- Kali Linux
- John the Ripper (`john`)
- Hashcat documentation (`man hashcat`)
- RockYou wordlist (`/usr/share/wordlists/rockyou.txt`)
- Raw SHA-1 sample hash

## Methodology and observed results

1. A supplied hash was provided to John the Ripper with the Raw SHA-1 format specified.
2. The RockYou wordlist was used for a dictionary-based password audit.
3. The terminal output identified the input as a Raw SHA-1 hash and reported a completed session with a recovered match.
4. The John the Ripper and Hashcat manual pages were reviewed to understand their command-line interfaces and supported workflows.

**Observed outcome:** The screenshot evidence shows John the Ripper completing the Raw SHA-1 audit and recovering a matching password. Hashcat appears in the evidence as documentation review; the screenshots do not demonstrate a completed Hashcat cracking run.

## Evidence

- `evidence/evidence-01.png` — John the Ripper Raw SHA-1 dictionary audit and completed session.
- `evidence/evidence-02.png` — Hashcat command-line manual review.
- `evidence/evidence-03.png` — John the Ripper manual review.
- `sample/hash.txt` — Sample hash supplied for the lab exercise.

## Security observations

SHA-1 is a fast general-purpose hash and is not suitable for password storage. Fast hashes allow attackers to test large numbers of guesses efficiently when password hashes are exposed. A successful dictionary match also illustrates the risk of weak or commonly chosen passwords.

## Recommendations

- Do not use SHA-1 or other fast general-purpose hashes for password storage.
- Store passwords with a purpose-built password hashing scheme such as Argon2id, scrypt, or bcrypt, using unique salts and appropriate cost parameters.
- Enforce long, unique passwords and screen new passwords against commonly used or compromised password lists.
- Protect password-hash databases with least-privilege access, encryption at rest where appropriate, monitoring, and tested incident-response procedures.
- Use multi-factor authentication as an additional account-protection control.

## Scope and limitations

This project documents a controlled password-auditing exercise using the supplied sample hash. It does not establish compromise of a real user account or production system. Hashcat usage is documented as a tool review only; no Hashcat recovery result is claimed.

## Disclaimer

All activities are intended for educational purposes and authorised password auditing in controlled environments. Only test hashes and systems for which you have explicit permission.
