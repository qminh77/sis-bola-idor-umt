# Affected Endpoints

The following endpoint groups were verified using a normal student token and another student's object identifier. Values are summarized to avoid exposing raw personal data.

## Endpoint Matrix

| Endpoint / Data Group | Status | Sensitivity | Exposed Data |
|---|---:|---|---|
| `GET /api/v1.0/students/{studentBId}` | 200 | PII / Critical | Full profile, name, email, phone, date of birth, citizen ID, address, parent/contact details |
| `GET /api/v1.0/sessions/?ses_studentid={studentBId}` | 200 | Academic / High | 40 course/session records, class, term, course, grade-related fields |
| `GET /api/v1.0/testscores/student/{studentBId}` | 200 | Academic / Critical | 103 test score records, score values, final-grade percentage, session ID |
| `GET /api/v1.0/degreeplanners?ses_studentid={studentBId}` | 200 | Academic / High | Degree planner, certification program, expected graduation term |
| `GET /api/v1.0/programmestructures/student/plannerdetails?ses_studentid={studentBId}` | 200 | Academic / High | Program structure, courses, enrolled classes, student grades |
| `GET /api/v1.0/financial/statstudentreceivables?ses_studentid={studentBId}` | 200 | Financial / Critical | Debit notes, tuition balance, financial aid, payments, total balance |
| `GET /api/v1.0/orders/?ses_studentid={studentBId}` | 200 | Financial / High | 6 order records, invoice/payment metadata, student email |
| `GET /api/v1.0/shoppingsessions/?ses_studentid={studentBId}` | 200 | Financial / High | Amount/subtotal/discount/payment method metadata |

## Source Leak Endpoint

The source leak was observed in:

```http
GET /api/v1.0/classes/student/classdates?ses_studentid={studentAId}&ses_start=2026-05-01&ses_stop=2026-05-31
Authorization: Bearer {studentA_token}
```

The response contained nested `StudentSections` for other students, giving Student A the identifiers needed to pivot into other endpoints without guessing or brute force.

## Negative Controls

| Control | Status | Result |
|---|---:|---|
| `unauth_profile` | 403 | Blocked |
| `unauth_testscores` | 403 | Blocked |
| `unauth_receivables` | 403 | Blocked |
| `unauth_v2_integration_configs` | 401 | Blocked |
| Tampered JWT signature | 401 | Blocked |

These controls show that authentication is active. The vulnerability is missing object-level authorization for authenticated users.
