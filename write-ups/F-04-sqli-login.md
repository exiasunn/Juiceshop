# F-04 - Login bypass via SQL injection

| | |
|---|---|
| **OWASP Top 10:2025** | A05 Injection |
| **Attacker** | A1 (anonymous) |
| **Severity** | Critical |
| **Where** | `POST /rest/user/login`, `email` field |
| **Found** | 2026-12-05 |

## Summary

The login form builds a SQL query with the email field without sanitising it. A SQL payload in the email field logs in as the administrator without any password.

## How I found it

Sent a normal login to Burp, forwarded it to Repeater, and replaced the email with a SQL injection payload.

## Evidence

Payload in the request body:

```
{"email":"hi' OR 1=1--","password":"hi"}
```

The server returns HTTP 200 with an authentication token for the admin account.

Evidence: `exploitation/evidence/F-04/` (request + response, screenshot of the admin session)

## Impact

Full takeover of the admin account without credentials. From there, an attacker could probably read customers' orders, addresses and payment information, and use admin functions (not tested yet). This is the most severe finding so far.

## Fix / mitigation

- **Fix (code)**: secure queries with parameters (prepared statements); never concatenate user input into SQL.
- **Mitigation (WAF)**: a reverse proxy / WAF can block common SQL injection patterns, but this is not a real fix.

## Status after hardening

<filled in phase 4>