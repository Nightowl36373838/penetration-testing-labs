# Virtual Host Discovery & Subdomain Enumeration Using Gobuster

## Assessment Overview

A practical reconnaissance exercise exploring virtual-host discovery against a web server using Gobuster. The assessment demonstrates how candidate hostnames can be tested by supplying entries from a DNS wordlist and observing HTTP responses.

## Objective

Identify candidate virtual hosts associated with a target domain and review the HTTP responses returned during enumeration. Testing was performed in a controlled lab environment.

## Tools and Configuration

- **Gobuster:** v3.8
- **Mode:** VHOST enumeration
- **HTTP method:** GET
- **Wordlist:** SecLists `Discovery/DNS/subdomains-top1million-5000.txt`
- **Threads:** 20
- **Request timeout:** 10 seconds
- **Append domain:** Enabled

## Methodology

1. Configure Gobuster in VHOST mode with the target web address.
2. Supply a DNS subdomain wordlist as the candidate hostname source.
3. Run enumeration using the recorded thread and timeout settings.
4. Observe HTTP status codes and response sizes returned for candidate hostnames.
5. Review errors and completion output to assess the reliability and completeness of the run.

## Observations

The captured terminal output shows a response with **HTTP status 200** and a **16-byte response size** for a candidate during enumeration. The run also records request timeouts for several candidate names and reaches completion.

A status-200 response alone does not prove that a distinct virtual host exists: default web-server responses or wildcard behaviour can produce similar results. The candidate should be validated by comparing response bodies, response sizes, headers and behaviour against a baseline request, and by repeating the request where appropriate. The available screenshots do not establish a separately verified subdomain, so this report records the observed response without claiming confirmed host discovery.

## Evidence

- `evidence/evidence-01.png` — Gobuster VHOST scan configuration, progress and observed HTTP 200 response.
- `evidence/evidence-02.png` — Completed enumeration output, including timeout messages and the observed response.

## Limitations

- Some requests timed out, which may affect enumeration completeness.
- The screenshots do not provide a response-body comparison or independent validation of the candidate hostname.
- The target address is not reproduced in this report.

## Recommended Validation and Defensive Considerations

For an authorised follow-up assessment, compare candidate responses with a baseline request to the primary host, inspect response headers and body hashes, and test suspected virtual hosts individually. Administrators should review web-server virtual-host configuration, remove unintended default-host exposure, and monitor unexpected host-header values.

## Skills Demonstrated

- Web infrastructure reconnaissance
- Virtual-host enumeration
- Wordlist-driven testing with Gobuster
- HTTP response observation and interpretation
- Recording technical evidence and assessment limitations

## Disclaimer

All testing documented here was conducted in a controlled laboratory environment. Only enumerate domains and systems for which you have explicit authorisation.
