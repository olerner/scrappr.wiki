# Findings Tracker

This page tracks all findings from automated QA, UX, and security reviews. Agents check this page before reporting — dismissed or fixed findings won't be re-reported.

## Statuses

| Status | Meaning |
|--------|---------|
| 🆕 **new** | Just discovered, needs review |
| ✅ **fixed** | Issue has been resolved |
| 🚫 **dismissed** | Not applicable, won't fix, or intentional |
| 👀 **acknowledged** | Aware of it, will address later |

---

## Security Findings

### SEC-001: Exposed Google Places API Key in `.env.production`
- **Status:** 🆕 new
- **Severity:** Critical
- **Found:** 2026-03-26
- **PR:** [#34](https://github.com/olerner/scrappr/pull/34)
- **Details:** Google Places API key committed in `.env.production`. PR #34 removes it from git and updates `.gitignore`.

### SEC-002: XSS via Unescaped User Input in Email Templates
- **Status:** 🆕 new
- **Severity:** Critical
- **Found:** 2026-03-26
- **PR:** [#34](https://github.com/olerner/scrappr/pull/34)
- **Details:** User-controlled values (name, address, etc.) rendered directly in HTML email templates without escaping. PR #34 adds `escapeHtml()` utility.

### SEC-003: S3 Photo Bucket Fully Public
- **Status:** 🆕 new
- **Severity:** High
- **Found:** 2026-03-26
- **Details:** S3 bucket for listing photos has no access restrictions. Should use CloudFront + OAC instead of public access.

### SEC-004: Presigned URLs Missing File Size Limits
- **Status:** ✅ fixed
- **Severity:** Medium
- **Found:** 2026-03-26
- **Details:** Presigned upload URLs don't enforce file size limits.
- **Note:** Second review confirmed presigned URLs now have size+type limits. Marking fixed.

### SEC-005: Google OAuth Secret Uses `unsafePlainText`
- **Status:** 🆕 new
- **Severity:** Medium
- **Found:** 2026-03-26
- **Details:** Should use AWS Secrets Manager instead.

### SEC-006: `/errors` Endpoint Missing Rate Limiting
- **Status:** 🆕 new
- **Severity:** Medium
- **Found:** 2026-03-26
- **Details:** Error reporting endpoint has no rate limiting, potential for abuse.

### SEC-007: API Gateway Access Logging Disabled
- **Status:** 🆕 new
- **Severity:** Low
- **Found:** 2026-03-26
- **Details:** Access logging should be enabled for audit trail.

### SEC-008: Email HTML Injection via `photoUrl`
- **Status:** 🆕 new
- **Severity:** High
- **Found:** 2026-03-26
- **PR:** [#41](https://github.com/olerner/scrappr/pull/41)
- **Details:** `email.mjs` embedded `listing.photoUrl` raw into `<img src="">` — a malicious user could inject HTML attributes/tags into transactional emails. PR #41 adds `sanitizePhotoUrl()` and html-escapes all fields.

### SEC-009: `photoUrl` Not Validated on Write
- **Status:** 🆕 new
- **Severity:** High
- **Found:** 2026-03-26
- **PR:** [#41](https://github.com/olerner/scrappr/pull/41)
- **Details:** `sanitizeListing()` passed `photoUrl` through `...rest` without sanitization. PR #41 adds validation via `sanitizePhotoUrl()`.

### SEC-010: `/errors` Endpoint No Input Validation
- **Status:** 🆕 new
- **Severity:** Medium
- **Found:** 2026-03-26
- **PR:** [#41](https://github.com/olerner/scrappr/pull/41)
- **Details:** Unauthenticated endpoint with no body size or field length limits → CloudWatch log flooding risk. PR #41 adds 64kb body cap and 2000-char field truncation.

### SEC-011: Address Fields Not Sanitized
- **Status:** 🆕 new
- **Severity:** Medium
- **Found:** 2026-03-26
- **PR:** [#41](https://github.com/olerner/scrappr/pull/41)
- **Details:** `label`/`address` written to DynamoDB without `escapeHtml()`. PR #41 adds `sanitizeAddress()` on write.

---

## QA Findings

_(pending — QA rerun in progress)_

---

## UX Findings

_(pending — UX rerun in progress)_

---

## How to Update

Edit this page directly on GitHub to change statuses. Agents will check this page before each run and skip any finding that is **fixed**, **dismissed**, or **acknowledged**.

To dismiss a finding, change its status line to:
```
- **Status:** 🚫 dismissed
```
