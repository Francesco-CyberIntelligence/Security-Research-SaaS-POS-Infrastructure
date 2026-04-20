# Security-Research-SaaS-POS-Infrastructure
Independent security analysis of a leading SaaS Point of Sale (POS) infrastructure. Documentation of Stored HTML Injection and potential internal CRM exploitation vectors.
# Security Research Report: Stored HTML Injection in SaaS Demo Infrastructure

## Summary
- **Target:** Confidential SaaS POS Provider
- **Severity:** Medium (CVSS 5.4)
- **Vulnerability Type:** Stored HTML Injection / Lack of Server-Side Sanitization
- **Status:** Closed (Out of Scope) - Technical Finding Validated

## Description
During a security assessment of the public-facing demo request infrastructure, a vulnerability was identified in the input validation logic. Specifically, the fields for geographic and contact data (ZIP/Phone) lack proper server-side sanitization.

By bypassing client-side restrictions, it was possible to submit and store arbitrary HTML tags (e.g., `<u>`, `<h1>`) within the provider's database.

## Impact & Risk Assessment
The injected payloads are designed to be rendered within internal administration panels and **CRM (Customer Relationship Management)** systems used by the vendor's internal staff. This leads to several critical risks:

1. **Internal Phishing:** Attackers could inject malicious links or fake login overlays into the internal employee dashboard.
2. **Data Integrity:** Manipulation of the visual information displayed to internal representatives.
3. **Stored XSS Escalation:** If the internal environment lacks secondary sanitization, this could allow for session hijacking of privileged administrative accounts.

## Proof of Concept (PoC)
Testing confirmed that the backend accepted and stored raw HTML elements without encoding.
- **Example Payloads:** `12345 <u>test_verification</u>`, `<h1>Internal_Alert_Test</h1>`

## Recommended Mitigation
- Implement strict server-side Regex validation for all numeric/alphanumeric fields.
- Apply HTML Entity Encoding on the output level before rendering user-supplied data in internal dashboards.
