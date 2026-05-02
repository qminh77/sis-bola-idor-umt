# Remediation

## Priority 1: Backend Object-Level Authorization

Implement a centralized authorization guard for every endpoint that accepts:

- `ses_studentid`
- Path-based student IDs
- Session IDs
- Order IDs
- Payment IDs
- E-form request IDs
- Any object identifier that maps to student-owned data

For the Student role:

```js
if (currentUser.role === 'Student') {
  const ownedStudentId = currentUser.studentId; // resolved server-side

  if (requestedStudentId && requestedStudentId !== ownedStudentId) {
    return response.status(403).json({ error: 'Forbidden' });
  }

  requestedStudentId = ownedStudentId;
}
```

## Priority 2: Remove Client-Controlled Student IDs

For student-facing endpoints, avoid accepting `ses_studentid` from the client when the backend can derive it from the authenticated identity.

Recommended pattern:

```text
Client asks: GET /my/sessions
Backend resolves: currentUser.studentId
Backend queries: sessions for currentUser.studentId only
```

## Priority 3: Fix The Source Leak

The classdates endpoint should not return `StudentSections` for other students to a Student-role user.

Options:

- Return only the current student's section record.
- Return aggregate class size only when needed.
- Split student and faculty/advisor/admin endpoints.
- Apply role-specific response shaping before serialization.

## Priority 4: Role-Scoped Access

Non-student roles also need explicit scope checks:

| Role | Required Scope |
|---|---|
| Student | Own records only |
| Advisor | Assigned advisees only |
| Faculty | Assigned classes/courses only |
| Admin | Explicit administrative permission |

## Priority 5: Regression Tests

Add automated tests for every affected endpoint.

Required cases:

1. Student A requests Student A data: expect `200`.
2. Student A requests Student B data: expect `403` or server-side override to Student A.
3. Student A calls classdates: response must not contain other students' `ses_studentid` values.
4. Advisor/faculty/admin access is allowed only within assigned scope.
5. Unauthenticated requests remain blocked.
6. Tampered JWT remains blocked.

## Priority Endpoint List

```text
GET /api/v1.0/students/:id
GET /api/v1.0/sessions/?ses_studentid=
GET /api/v1.0/testscores/student/:studentId
GET /api/v1.0/degreeplanners?ses_studentid=
GET /api/v1.0/programmestructures/student/plannerdetails?ses_studentid=
GET /api/v1.0/financial/statstudentreceivables?ses_studentid=
GET /api/v1.0/orders/?ses_studentid=
GET /api/v1.0/shoppingsessions/?ses_studentid=
GET /api/v1.0/classes/student/classdates?ses_studentid=
```

## Logging And Detection

Log and alert on suspicious patterns:

- One student token accessing many student IDs.
- `ses_studentid` differing from the authenticated user's student ID.
- Repeated `403` object authorization failures.
- High-volume access to profile, grade, financial, or order endpoints.

After remediation, review historical logs for indicators of prior exploitation.
