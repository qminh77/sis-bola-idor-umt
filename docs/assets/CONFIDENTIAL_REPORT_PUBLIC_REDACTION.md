# Confidential Report Public Redaction Note

The correct source document for this repository is:

```text
sis_umt_idor_bola_report_confidential.pdf
```

That PDF is a 12-page confidential evidence report and contains real sample data returned by the SIS API during authorized read-only verification.

It includes sensitive personal data such as:

- Student profile fields.
- Phone numbers.
- Citizen ID values.
- Address fields.
- Parent/contact details.
- Academic records and test-score fields.
- Financial receivable amounts.
- Order/payment metadata.

For that reason, the original confidential PDF is **not committed** to this public repository.

The Markdown documentation in this repository is a public-safe English version derived from the confidential report. It preserves:

- Severity and CVSS v4.0 rating.
- Source leak metrics.
- Affected endpoint matrix.
- Five-range confirmed-scope validation.
- Negative controls.
- Raw-evidence structure.
- Safe reproduction and risk-analysis pseudocode.
- Remediation and regression-test guidance.

It removes or redacts:

- Bearer tokens.
- Full victim identifiers.
- Raw PII.
- Raw parent/contact data.
- Raw financial values.
- Bulk extraction details that are not needed for public defensive remediation.
