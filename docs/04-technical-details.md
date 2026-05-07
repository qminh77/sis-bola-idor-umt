# Technical Details

## Root Cause

The backend accepts client-controlled object identifiers such as `ses_studentid` and uses them to retrieve student data without consistently verifying ownership or role scope.

For the Student role, the backend should resolve the current student's internal SIS record from the authenticated server-side identity and enforce that identity for all student-facing endpoints.

## Expected Authorization Model

For a normal student account:

```text
authenticatedUser.role == Student
requestedStudentId must equal authenticatedUser.studentId
```

If the IDs differ, the backend should either:

- Return `403 Forbidden`, or
- Ignore the client-supplied ID and override it with the authenticated user's own student ID.

## Observed Behavior

Student A could replace `ses_studentid` or path-based student IDs with Student B's ID. Multiple read-only endpoints returned `200 OK` and data belonging to Student B.

## Source Leak Object

The classdates response included nested records similar to this sanitized example:

```json
{
  "ses_studentid": "dfe7...14ee",
  "ses_student": "2***",
  "ses_sessionid": "321c...e366",
  "ses_session": "SES-023792",
  "sectionid": "14b4...85cb"
}
```

The key issue is that `ses_studentid` belonged to another student, not the authenticated user.

## Sanitized Evidence Excerpts

Profile data returned for another student:

```json
{
  "endpoint": "GET /students/{studentBId}",
  "body": {
    "id": "dfe7...14ee",
    "ses_student": "2***",
    "ses_studentname": "H*** N*** V*** A***",
    "ses_emailaddress": "an***@st.umt.edu.vn",
    "new_dateofbirth": "[REDACTED_SENSITIVE_VALUE_PRESENT]",
    "new_mobilephone": "[MASKED_PHONE_PRESENT]",
    "new_citizenid": "[MASKED_CITIZEN_ID_PRESENT]",
    "new_address": "[REDACTED_SENSITIVE_VALUE_PRESENT]"
  }
}
```

Financial data returned for another student:

```json
{
  "endpoint": "GET /financial/statstudentreceivables?ses_studentid={studentBId}",
  "body": {
    "totalDebitnote": "[REDACTED_SENSITIVE_VALUE_PRESENT]",
    "totalPayment": "[REDACTED_SENSITIVE_VALUE_PRESENT]",
    "totalFinancialAid": "[REDACTED_SENSITIVE_VALUE_PRESENT]",
    "totalDiscount": "[REDACTED_SENSITIVE_VALUE_PRESENT]",
    "totalBalance": "[REDACTED_SENSITIVE_VALUE_PRESENT]"
  }
}
```

## Why Frontend Controls Are Insufficient

Frontend route guards and permissions improve UX but cannot be treated as security boundaries. Any authenticated user can send API requests directly. Object ownership must be enforced in the backend.
