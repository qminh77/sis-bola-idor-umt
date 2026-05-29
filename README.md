# UMT SIS BOLA/IDOR Security Report

> Responsible disclosure write-up by **Nguyen Quoc Minh**, UMT student.

This repository documents a confirmed **Broken Object Level Authorization (BOLA) / Insecure Direct Object Reference (IDOR)** vulnerability in the UMT Student Information System (`sis.umt.edu.vn`).

The report contains technical findings, affected endpoints, impact analysis, safe reproduction steps, and remediation guidance. No bearer tokens or raw personal data are included.

## Executive Summary

An authenticated student account could access sensitive data of other students by modifying object identifiers (such as `ses_studentid`) in read-only API requests. Authentication was enforced, but object-level authorization was missing or inconsistent on multiple sensitive endpoints.

## Key Findings

| Area                    | Result                                      |
|-------------------------|---------------------------------------------|
| Vulnerability Class     | Broken Object Level Authorization (BOLA/IDOR) |
| OWASP API Top 10        | API1:2023 Broken Object Level Authorization |
| CWE                     | CWE-639, CWE-862                            |
| Severity                | Critical                                    |
| CVSS v4.0               | 9.1 Critical                                |
|                         | `AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:H/SI:N/SA:N` |
| Data Impact             | High (PII, academic records, financial data) |
| Exploitability          | High (only valid student token required)    |
| Testing Method          | Authenticated, read-only                    |

## Confirmed Exposure

A single normal student account could retrieve data of **98 other students** through read-only endpoints, including:

- Profile information
- Academic records and grades
- Financial data and payment history

The source endpoint leaked **666 StudentSections** records containing identifiers of other students, which were then successfully used against additional read-only endpoints.

## Repository Contents

| Path                              | Description                          |
|-----------------------------------|--------------------------------------|
| `docs/01-finding-summary.md`      | Finding summary and scope            |
| `docs/02-affected-endpoints.md`   | Affected endpoint matrix             |
| `docs/03-impact-analysis.md`      | Privacy, academic & financial impact |
| `docs/04-technical-details.md`    | Root cause and technical flow        |
| `docs/05-reproduction.md`         | Safe read-only reproduction steps    |
| `docs/06-remediation.md`          | Recommended fixes                    |
| `docs/07-references.md`           | Standards and references             |

## Safety & Scope

- No bearer tokens or raw PII are stored in this repository.
- All testing was performed in read-only mode.
- No data modification (grades, payments, attendance, etc.) was carried out.

## Author

**Nguyen Quoc Minh**  
UMT Student  

## License

MIT License – Provided for responsible disclosure and educational purposes.
