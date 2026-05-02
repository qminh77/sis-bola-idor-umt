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

## Sanitized Evidence Excerpts From The Correct Confidential Report

The source confidential report includes five raw evidence samples. Those samples contain real personal data returned by the SIS API, so the public repository keeps the structure and field-level proof but redacts direct identifiers and sensitive values.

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

First test score record returned for another student:

```json
{
  "endpoint": "GET /testscores/student/{studentBId}",
  "status": 200,
  "body": {
    "ses_testscoredecimal": "[REDACTED_SCORE_PRESENT]",
    "ses_testsubject": "[COURSE_ASSESSMENT_NAME_PRESENT]",
    "ses_percentoffinalgrade": "[REDACTED_PERCENTAGE_PRESENT]",
    "ses_sessionid": "[SESSION_ID_PRESENT]",
    "testcoretest": {
      "ses_testcategory": 3
    }
  }
}
```

First order record returned for another student:

```json
{
  "endpoint": "GET /orders/?ses_studentid={studentBId}",
  "status": 200,
  "body": {
    "order": "[ORDER_CODE_PRESENT]",
    "ses_studentid": "[VICTIM_STUDENT_ID_PRESENT]",
    "ses_student": "[VICTIM_STUDENT_CODE_PRESENT]",
    "ses_studentname": "[VICTIM_NAME_PRESENT]",
    "totalcourse": "5",
    "totalcredit": "14",
    "ses_term": "FALL_2025",
    "paymentmethod": "[PAYMENT_METHOD_PRESENT]",
    "ses_studentemail": "[VICTIM_STUDENT_EMAIL_PRESENT]",
    "enrollmentdeadline": "2025-07-17T10:00:00.000Z"
  }
}
```

## Full-Scale Abuse Model

The confidential report includes pseudocode showing how an attacker with a valid student token could chain the source leak with affected endpoints. The public-safe interpretation is:

```text
1. Resolve Student A internal ID from the authenticated session.
2. Call classdates for Student A.
3. Collect non-current-student IDs from StudentSections.
4. For each leaked ID, the missing object-level authorization can be reused against profile, sessions, test scores, degree planner, program structure, receivables, orders, and shopping sessions.
5. This would produce a dataset containing PII, academic records, grades, financial receivables, order/payment metadata, degree planner and course/session information.
```

This was not executed in bulk. The confidential verification confirmed detailed IDOR impact on one representative Student B and recorded aggregate counts for the broader exposed-ID scope.

## Why Frontend Controls Are Insufficient

Frontend route guards and permissions improve UX but cannot be treated as security boundaries. Any authenticated user can send API requests directly. Object ownership must be enforced in the backend.
