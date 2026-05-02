# UMT SIS BOLA/IDOR Security Report

> Responsible disclosure write-up by **Nguyen Quoc Minh**, a UMT student security reporter.

This repository documents a confirmed **Broken Object Level Authorization (BOLA) / Insecure Direct Object Reference (IDOR)** issue in the UMT Student Information System (`sis.umt.edu.vn`).

This English write-up is derived from the 12-page confidential report `sis_umt_idor_bola_report_confidential.pdf`. The public repository intentionally preserves the technical findings, affected endpoint classes, impact, safe reproduction flow, and remediation guidance while excluding bearer tokens and raw personal data.

## Executive Summary

A regular authenticated student account, referred to as **Student A**, could access data belonging to **Student B** by changing object identifiers such as `ses_studentid` in read-only API requests.

Authentication was enforced, but object-level authorization was missing or inconsistent across several sensitive SIS endpoints.

## Key Findings

| Area | Result |
|---|---|
| Vulnerability class | Broken Object Level Authorization / IDOR |
| OWASP API Top 10 | API1:2023 Broken Object Level Authorization |
| CWE | CWE-639, CWE-862 |
| Severity | Critical |
| Proposed CVSS v4.0 | 9.1 Critical, `AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:H/SI:N/SA:N` |
| Data impact | High: PII, academic data, financial data |
| Exploitability | High: only a valid student token is required |
| Testing mode | Authenticated, black-box/gray-box, read-only |
| Mutation endpoints | Not used |

## Confirmed Exposure

The source leak endpoint returned nested `StudentSections` records containing identifiers for other students:

| Metric | Observed Value |
|---|---:|
| Classes returned | 8 |
| Total `StudentSections` | 666 |
| Unique student IDs in `StudentSections` | 99 |
| Unique non-current-student IDs | 98 |

Those leaked IDs were then usable against other read-only endpoints to retrieve profile, academic, grade, financial, order, and shopping/payment metadata for another student.

Additional read-only validation across five date/term ranges returned `200 OK` and exposed the same `98` non-current-student IDs from the same normal student account. Profile, grade, and financial endpoints were not called in bulk for those IDs.

## Repository Contents

| Path | Description |
|---|---|
| `docs/index.md` | Documentation home page |
| `docs/01-finding-summary.md` | Finding summary and verified scope |
| `docs/02-affected-endpoints.md` | Affected endpoint matrix |
| `docs/03-impact-analysis.md` | Privacy, academic, financial, and compliance impact |
| `docs/04-technical-details.md` | Root cause and technical flow |
| `docs/05-reproduction.md` | Safe read-only reproduction workflow |
| `docs/06-remediation.md` | Recommended fixes and regression tests |
| `docs/07-references.md` | Standards and references |
| `docs/assets/CONFIDENTIAL_REPORT_PUBLIC_REDACTION.md` | Public-redaction note for the confidential PDF |

## Safety Notes

- No bearer token is committed.
- No raw unmasked PII is committed.
- The confidential PDF itself is not committed because it contains real sample data returned by the SIS API.
- No payment, e-form, upload, attendance, or grade mutation was performed.
- Reproduction steps are limited to authorized internal testing.

## Recommended Reading Order

1. [Finding Summary](docs/01-finding-summary.md)
2. [Affected Endpoints](docs/02-affected-endpoints.md)
3. [Technical Details](docs/04-technical-details.md)
4. [Remediation](docs/06-remediation.md)

## Author

**Nguyen Quoc Minh**  
Student security reporter  
UMT student ID: `2403700068`

## License

This repository is licensed under the MIT License. The vulnerability evidence is provided for responsible disclosure, defensive remediation, and educational security review.
