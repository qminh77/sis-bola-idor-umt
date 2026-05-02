# Affected Endpoints

The following endpoint groups were verified using a normal student token and another student's object identifier. Values are summarized to avoid exposing raw personal data.

## Endpoint Matrix

| Endpoint / Data Group | Status | Count / Size | Sensitive Data Confirmed |
|---|---:|---:|---|
| `GET /api/v1.0/students/{studentBId}` | 200 | 4,322 bytes | Name, email, phone, date of birth, citizen ID, address, emergency/contact details |
| `GET /api/v1.0/sessions/?ses_studentid={studentBId}` | 200 | 40 records / 95,604 bytes | Courses, classes, term, enrollment state, grade-related fields |
| `GET /api/v1.0/testscores/student/{studentBId}` | 200 | 103 records | Test scores, percent of final grade, session IDs |
| `GET /api/v1.0/degreeplanners?ses_studentid={studentBId}` | 200 | 1 record | Degree planner, certification program, expected graduation term |
| `GET /api/v1.0/programmestructures/student/plannerdetails?ses_studentid={studentBId}` | 200 | 306,590 bytes | Program structure, courses, enrolled classes, student grades |
| `GET /api/v1.0/financial/statstudentreceivables?ses_studentid={studentBId}` | 200 | 270 bytes | Debit note total, payment total, balance, tuition fee balance |
| `GET /api/v1.0/orders/?ses_studentid={studentBId}` | 200 | 6 records / 7,658 bytes | Orders, invoice/payment metadata, student email |
| `GET /api/v1.0/shoppingsessions/?ses_studentid={studentBId}` | 200 | 1 record | Amount, subtotal, discount, payment method metadata |
| `GET /api/v1.0/sessions/students/schedule?ses_studentid={studentBId}` | 400 | N/A | Not exploitable in this test |
| `GET /api/v1.0/classes/student/classdates?ses_studentid={studentBId}` | 400 | N/A | Not directly exploitable with Student B ID in this test, but the endpoint is the ID leak source |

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
| No token: `students/{studentBId}` | 403 | Blocked |
| No token: `testscores/student/{studentBId}` | 403 | Blocked |
| No token: `financial/statstudentreceivables` | 403 | Blocked |
| No token: `/api/v2/integration-configs` | 401 | Blocked |
| Tampered JWT signature | 401 | Blocked |

These controls show that authentication is active. The vulnerability is missing object-level authorization for authenticated users.
