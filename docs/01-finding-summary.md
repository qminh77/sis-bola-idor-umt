# Finding Summary

## Overview

An authenticated regular student account could access data belonging to another student by changing object identifiers such as `ses_studentid`.

This is a **Broken Object Level Authorization (BOLA)** vulnerability, also commonly described as **IDOR**.

## Confirmed Root Problem

The backend trusted client-supplied object identifiers when querying student records. For student-role access, the server should derive the internal student record from the authenticated JWT/session and reject or override any conflicting student ID supplied by the client.

## Severity

| Category | Rating |
|---|---|
| Technical severity | High |
| Business severity | Critical |
| Proposed CVSS v3.1 | 7.7 High |
| CVSS vector | `AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:N/A:N` |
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

## Verified Attack Flow

1. Student A logs in normally.
2. Student A calls the classdates endpoint for their own schedule.
3. The response includes `StudentSections` entries for other students.
4. Student A selects one leaked `ses_studentid` belonging to Student B.
5. Student A uses the same token to call read-only endpoints with Student B's ID.
6. The API returns `200 OK` and sensitive data belonging to Student B.

## High-Level Conclusion

The application rejects unauthenticated requests and invalid JWT signatures, so authentication exists. The issue is that authorization is not enforced at the object level after authentication succeeds.
