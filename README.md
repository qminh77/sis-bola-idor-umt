# UMT SIS BOLA/IDOR Security Report

> Responsible disclosure write-up by **Nguyen Quoc Minh**, a UMT student security reporter.

This repository documents a confirmed **Broken Object Level Authorization (BOLA) / Insecure Direct Object Reference (IDOR)** issue in the UMT Student Information System (`sis.umt.edu.vn`).

The report is intentionally public-safe: it preserves the technical evidence, affected endpoint classes, impact, and remediation guidance while excluding bearer tokens and raw personal data.

## Executive Summary

A regular authenticated student account, referred to as **Student A**, could access data belonging to **Student B** by changing object identifiers such as `ses_studentid` in read-only API requests.

Authentication was enforced, but object-level authorization was missing or inconsistent across several sensitive SIS endpoints.

## Key Findings

| Area | Result |
|---|---|
| Vulnerability class | Broken Object Level Authorization / IDOR |
| OWASP API Top 10 | API1:2023 Broken Object Level Authorization |
| CWE | CWE-639, CWE-862 |
| Technical severity | High |
| Business severity | Critical |
| Proposed CVSS v3.1 | 7.7 High, `AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:N/A:N` |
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
| `docs/assets/sis_umt_idor_bola_report_sanitized_vi.pdf` | Original sanitized PDF artifact |

## Safety Notes

- No bearer token is committed.
- No raw unmasked PII is committed.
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
