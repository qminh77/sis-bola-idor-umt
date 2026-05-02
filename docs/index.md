# UMT SIS BOLA/IDOR Report

This documentation site presents a public-safe English version of the 12-page confidential BOLA/IDOR report affecting the UMT Student Information System.

The issue was discovered and reported from the perspective of a regular student account. The testing approach was authenticated, black-box/gray-box, and read-only.

## Finding At A Glance

| Item | Value |
|---|---|
| Target frontend | `https://sis.umt.edu.vn` |
| Primary API | `https://apisis.umt.edu.vn/api/v1.0/` |
| Admin/helper API | `https://apisisadmin.umt.edu.vn/api/v2/` |
| Vulnerability | Broken Object Level Authorization / IDOR |
| Severity | Critical |
| Proposed CVSS v4.0 | 9.1 Critical |
| Confirmed impact | Cross-student data exposure |
| Data classes | PII, academic data, grades, financial data, order/payment metadata |
| Testing method | `GET` only for vulnerability verification |

## Why This Matters

SIS systems hold highly sensitive student data. A normal student account must never be able to retrieve another student's records by changing a request parameter.

In this case, the system authenticated users correctly but did not consistently enforce authorization at the object level.

## Public-Safe Disclosure Policy

This documentation intentionally excludes:

- Bearer tokens.
- Full raw personal data.
- Bulk dumps of student records.
- Mutation requests or payloads that could change production data.
- The original confidential PDF, because it contains real sample data returned by the SIS API.

It includes enough detail for the system owner to reproduce, prioritize, and remediate the issue using authorized internal test accounts.

## Sections

- [Finding Summary](01-finding-summary.md)
- [Affected Endpoints](02-affected-endpoints.md)
- [Impact Analysis](03-impact-analysis.md)
- [Technical Details](04-technical-details.md)
- [Safe Reproduction](05-reproduction.md)
- [Remediation](06-remediation.md)
- [References](07-references.md)
