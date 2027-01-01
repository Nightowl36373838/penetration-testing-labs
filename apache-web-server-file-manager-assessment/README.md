# Apache Web Server & File Manager Security Assessment

## Overview

A practical security assessment of a web server and an exposed web-based file management application in a controlled laboratory environment. The exercise documents reconnaissance, web service discovery, application enumeration, authentication interaction and subsequent investigation of the file-management interface.

## Assessment Scope

- Web server discovery and service enumeration.
- Web content and endpoint enumeration.
- Identification and inspection of a web-based file manager.
- Review of the application's exposed authentication interface.
- Investigation of accessible file-management functionality.

## Methodology and Observed Activities

1. **Reconnaissance:** Network scanning and service discovery were performed against the designated lab target.
2. **Web enumeration:** The HTTP service and available web paths were examined to identify the application surface.
3. **Application identification:** The evidence records discovery of a Tiny File Manager interface hosted by the target web service.
4. **Authentication assessment:** The login interface was inspected and authentication attempts were documented.
5. **Post-access investigation:** The evidence includes interaction with the file manager and terminal-based investigation of the lab environment.

## Tools and Technologies Evidenced

- Nmap for network and service discovery.
- Web browser for application inspection and interaction.
- Command-line utilities for enumeration and investigation.
- Apache HTTP Server and Tiny File Manager as observed application components.

## Evidence

The `evidence/` directory contains the original 27 screenshots, renamed sequentially to make the assessment easier to review. The screenshots are retained without modification.

## Findings and Limitations

The screenshots support the discovery and investigation activities described above. They do not, by themselves, establish a specific CVE, affected software version, root cause, or a generalisable vulnerability classification. Any such claim should only be added when independently supported by the lab results and reproducible evidence.

## Security Considerations

A web-based file manager exposed to a network can increase the attack surface, particularly if authentication, access controls, file permissions or deployment configuration are weak. Recommended defensive measures include restricting administrative interfaces, enforcing strong authentication, applying least-privilege file permissions, keeping components updated, monitoring access attempts and placing management tools behind trusted network controls. These are general recommendations, not claims that each weakness was confirmed in this assessment.

## Disclaimer

This assessment was performed in a controlled laboratory environment for educational purposes. Do not scan or test systems without explicit authorisation.
