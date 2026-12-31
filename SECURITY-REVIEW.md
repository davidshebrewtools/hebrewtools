# Security Review

| # | Severity | File | Lines | Vulnerability | Confidence |
|---|----------|------|-------|---------------|------------|
| 1 | 🟠 HIGH | index.html | 4, 7 | Third-party analytics script is allowed by a directory-level CSP source without Subresource Integrity, leaving the page vulnerable to script compromise or supply-chain takeover. | 9/10 |

## Findings

### 1. Analytics script allowlist and integrity

The page loads `https://plausible.io/js/pa-TvruL8W5OEbGZGUeaLBNq.js`, while the CSP `script-src` allows the entire `https://plausible.io/js/` path. The external script has no `integrity` attribute.

Because external scripts execute with the page origin's privileges, compromise of the third-party CDN or script could allow access to the application's DOM and same-origin `localStorage`.

**Recommended remediation:** Remove the external script or exact-match and pin the current script source. Prefer Subresource Integrity plus a CSP source for the exact script URL. If the script is remote but changes frequently, a reviewed and internally hosted copy may be safer.

## Other assessment

- The CSP rejects all content sources by default and restricts connections to Plausible.
- Inline scripts use fixed SHA-256 hashes.
- `base-uri 'none'` and `form-action 'none'` are set.
- Stored and imported JSON is validated field by field with bounded arrays and strings.
- The HTML generation uses escaping for user-controlled text.
- No concrete exploitable XSS, open redirect, SSRF, or direct secret exposure was identified.
