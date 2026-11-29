# F-01 - CORS wildcard

| | |
|---|---|
| **OWASP Top 10:2025** | A02 Security Misconfiguration |
| **Attacker** | A1 (anonymous) |
| **Severity** | Low |
| **Where** | Every HTTP response of the application |
| **Found** | 2026-11-28 |

## Summary

Every response contains `Access-Control-Allow-Origin: *`. Any website can therefore read the shop's responses from a visitor's browser.

## How I found it

Reading the response headers in the Burp HTTP history (also visible in Check 1 of [01-architecture.md](../docs/01-architecture.md)).

## Evidence

```
HTTP/1.1 200 OK
Access-Control-Allow-Origin: *
...
```

Evidence: `exploitation/evidence/F-01/`

## Impact

By default, the browser's Same-Origin Policy prevents a page from another site from reading the shop's responses. The `*` value lifts this protection for every site. With `*`, the browser does not send the victim's cookies, so the impact is mainly on data available without logging in.

## Fix / mitigation

- **Fix (code)**: allow only the shop's own origin, or remove the header.
- **Mitigation (reverse proxy)**: remove or override the header in the proxy.

## Status after hardening

<filled in phase 4>