# Finding Summary

## Overview

An authenticated regular student account could access data belonging to another student by changing object identifiers such as `ses_studentid`.

This is a **Broken Object Level Authorization (BOLA)** vulnerability, also commonly described as **IDOR**.

## Confirmed Root Problem

The backend trusted client-supplied object identifiers when querying student records. For student-role access, the server should derive the internal student record from the authenticated JWT/session and reject or override any conflicting student ID supplied by the client.

## Severity

| Category | Rating |
|---|---|
| Severity | Critical |
| Proposed CVSS v4.0 | 9.1 Critical |
| CVSS vector | `AV:N/AC:L/AT:N/PR:L/UI:N/VC:H/VI:N/VA:N/SC:H/SI:N/SA:N` |
| Data impact | High: PII, academic data, financial data |
| Exploitability | High: only a valid student token is required |
| OWASP API Top 10 | API1:2023 Broken Object Level Authorization |
| CWE | CWE-639, CWE-862 |

## Testing Principles

The testing was deliberately constrained:

- Only `GET` requests were used to verify the vulnerability.
- No payment creation or payment callback was triggered.
- No e-form creation or update was performed.
- No file upload was performed.
- No attendance mutation was performed.
- No grade mutation was performed.
- No bearer token is included in this repository.
- No bulk data dump is included in this repository.

## Confirmed Source Leak Metrics

The student schedule/classdates response for Student A included nested `StudentSections` records for other students.

| Metric | Observed Value |
|---|---:|
| HTTP status | 200 |
| Classes returned | 8 |
| Total `StudentSections` | 666 |
| Unique student IDs in `StudentSections` | 99 |
| Unique non-current-student IDs | 98 |
| Important fields | `ses_studentid`, `ses_student`, `ses_sessionid`, `ses_session`, `sectionid` |

## Additional Confirmed Scope Validation

Only `GET /classes/student/classdates` was called across representative date ranges. Counts were recorded, and detailed profile/grade/financial endpoints were not called in bulk for the newly observed IDs.

| Test range | Date range | Status | Total sections | Other student IDs |
|---|---|---:|---:|---:|
| 2024 Fall | 2024-09-01 to 2024-12-31 | 200 | 666 | 98 |
| 2025 Spring | 2025-01-01 to 2025-05-31 | 200 | 666 | 98 |
| 2025 Summer | 2025-06-01 to 2025-08-31 | 200 | 666 | 98 |
| 2025 Fall | 2025-09-01 to 2025-12-31 | 200 | 666 | 98 |
| 2026 Spring-May | 2026-01-01 to 2026-05-31 | 200 | 666 | 98 |

After deduplication, **98 student IDs not belonging to Student A** were exposed from one normal student account. The practical scope may be larger if other approved student accounts, classes, or terms are tested.

## Verified Attack Flow

1. Student A logs in normally.
2. Student A calls the classdates endpoint for their own schedule.
3. The response includes `StudentSections` entries for other students.
4. Student A selects one leaked `ses_studentid` belonging to Student B.
5. Student A uses the same token to call read-only endpoints with Student B's ID.
6. The API returns `200 OK` and sensitive data belonging to Student B.

## High-Level Conclusion

The application rejects unauthenticated requests and invalid JWT signatures, so authentication exists. The issue is that authorization is not enforced at the object level after authentication succeeds.
