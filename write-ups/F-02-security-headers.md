# F-02 - Weak or missing security headers

| | |
|---|---|
| **OWASP Top 10:2025** | A02 Security Misconfiguration |
| **Attacker** | A1 (anonymous) |
| **Severity** | Low |
| **Where** | Every HTTP response of the application |
| **Found** | 2026-11-28 |

## Summary

Several security headers recommended by the OWASP Secure Headers Project are missing, and one is deprecated. On its own this is not exploitable, but it removes browser protections that would limit other attacks (for example XSS).

## How I found it

Reading the response headers in the Burp HTTP history and comparing them with the OWASP Secure Headers Project recommendations.

## Evidence

Present:

| Header | Comment |
|---|---|
| `X-Content-Type-Options: nosniff` | OK |
| `X-Frame-Options: SAMEORIGIN` | OK |
| `Feature-Policy: payment 'self'` | Deprecated, replaced by `Permissions-Policy`; some browsers ignore it |

Missing (with the OWASP recommended value):

| Header | Role |
|---|---|
| `Content-Security-Policy` | Restricts which scripts and resources the page can load (limits XSS) |
| `Permissions-Policy` | Restricts browser features (camera, payment...) |
| `Referrer-Policy: no-referrer` | Limits the information sent to other sites |
| `X-Permitted-Cross-Domain-Policies: none` | Blocks old plugins (Flash, Acrobat) from reading data |

`Strict-Transport-Security` is not applicable: the application is served over plain HTTP.

Evidence: `exploitation/evidence/F-02/`

## Impact

The most important missing header is `Content-Security-Policy`: without it, an XSS vulnerability has no second line of defence in the browser.

## Fix / mitigation

- **Mitigation (reverse proxy)**: add the missing headers in the proxy configuration.
- `Content-Security-Policy` must be tested in report-only mode first, so it does not break the application.

## Status after hardening

<filled in phase 4>