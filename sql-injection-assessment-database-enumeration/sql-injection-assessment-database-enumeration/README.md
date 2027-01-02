# SQL Injection Assessment & Database Enumeration Using SQLmap

## Overview

A practical SQL injection assessment conducted in a controlled training environment. The exercise uses SQLmap to test a web application input, validate SQL injection behaviour, and examine the database information exposed through the vulnerable interaction.

The repository preserves the assessment evidence and documents the testing workflow at a high level.

## Assessment Objectives

- Assess a web application input for SQL injection.
- Use SQLmap to validate and characterise the suspected injection point.
- Enumerate database information exposed by the vulnerable application.
- Capture command output and relevant results as supporting evidence.
- Explain the security impact and recommend defensive controls.

## Tools

- **SQLmap** — automated SQL injection detection and database enumeration.
- **Kali Linux / Linux command line** — assessment environment and execution interface, as shown in the evidence.

## Methodology

1. **Initial assessment:** identify the application request and input selected for testing.
2. **Injection testing:** run SQLmap against the authorised lab target to test whether the input is injectable.
3. **Validation:** review SQLmap output to determine whether injection behaviour is confirmed.
4. **Database enumeration:** use the tool's enumeration functions to inspect database metadata and available structures.
5. **Evidence collection:** retain terminal screenshots documenting the test sequence and observed output.
6. **Reporting:** consider the potential impact and identify remediation measures.

## Observed Results

The supplied screenshots document SQLmap testing and subsequent database enumeration activity, including database and table metadata displayed by the tool. The evidence is intended to support the assessment workflow; exact DBMS/version details, data sensitivity, and the extent of any record-level extraction should only be stated where directly established by the original output.

## Security Impact

A successfully exploitable SQL injection flaw can allow an attacker to read or modify database contents, bypass application-level data boundaries, or affect database availability. The actual impact depends on the database account privileges, application design, and the data accessible through the injection point.

## Recommended Remediation

- Use parameterized queries or prepared statements for all database access.
- Avoid constructing SQL statements through string concatenation with user input.
- Apply server-side input validation as a supplementary control, not as a substitute for parameterization.
- Give application database accounts only the privileges they require.
- Avoid exposing detailed database errors to users; log diagnostic details securely on the server.
- Keep application frameworks, database drivers, and database services updated.
- Add security tests for injection-prone inputs to the development and release process.

## Evidence

The `evidence/` directory contains 19 screenshots in sequence, documenting the SQLmap assessment and database enumeration activity.

## Scope and Ethics

All testing represented here was performed in a controlled training environment. SQL injection testing must only be conducted against systems for which explicit authorisation has been granted.

## Disclaimer

This project is provided for educational and professional portfolio purposes. It does not authorise testing of third-party systems.
