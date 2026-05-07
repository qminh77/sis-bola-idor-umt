# Impact Analysis

## Confirmed Data Exposure

The vulnerability affects multiple sensitive data categories.

| Category | Examples |
|---|---|
| Personal data | Full name, student code, email, phone number, date of birth, citizen ID, address, parent/emergency-contact details |
| Academic data | Courses, classes, terms, grade-related fields, test scores, degree planner, program structure |
| Financial data | Tuition receivables, debit notes, payments, balances, financial aid, order/payment metadata |
| Identifiers | Student internal IDs, session IDs, section IDs |

## Business Impact

Because SIS data is highly sensitive, the business impact is critical even when the direct technical impact is read-only.

Potential consequences include:

- Student privacy violations.
- Exposure of government identity or citizen ID fields.
- Exposure of academic performance and grades.
- Exposure of financial or tuition status.
- Targeted phishing using accurate student profile data.
- Blackmail or harassment based on private academic or financial data.
- Compliance and reputational risk for the university.

## Enumeration Amplification

The issue is more serious than a single-record IDOR because the classdates endpoint leaked identifiers for other students.

Observed source leak metrics:

| Metric | Value |
|---|---:|
| Total `StudentSections` | 666 |
| Unique student IDs | 99 |
| Other student IDs exposed to Student A | 98 |

An attacker with a normal student account would not need to brute-force IDs. The system response itself provides IDs that can be reused against other endpoints.

## Scope Caveat

The minimum confirmed scope is 98 other student IDs visible from one normal student account in the tested classdates response. The real scope may be larger across other classes, terms, cohorts, or accounts.

No bulk extraction was performed.
