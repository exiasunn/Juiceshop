# Findings register

Severity criteria and statuses: see [02-methodology.md](../docs/02-methodology.md).

| ID | Title | OWASP Top 10:2025 | Attacker | Severity | Write-up| Status after hardening |
|---|---|---|---|---|---|---|
| F-01 | CORS wildcard (`Access-Control-Allow-Origin: *`) | A02 Security Misconfiguration | A1 | Low | [F-01](F-01-cors-wildcard.md) | |
| F-02 | Weak or missing security headers | A02 Security Misconfiguration | A1 | Low | [F-02](F-02-security-headers.md) | |
| F-03 | Verbose error page on `/rest/admin` | A10 Mishandling of Exceptional Conditions | A1 | Low | [F-03](F-03-verbose-error.md) | |
| F-04 | Login bypass via SQL injection | A05 Injection | A1 | Critical | [F-04](F-04-sqli-login.md) | |
| F-05 | DOM-based XSS in product search | A05 Injection | A1 | Medium | [F-05](F-05-xss-search.md) | |
| F-06 | IDOR: viewing another user's basket | A01 Broken Access Control | A2 | Medium | [F-06](F-06-idor-basket.md) | |
| F-07 | Weak password storage (unsalted MD5) | A04 Cryptographic Failures | A1 | High | [F-07](F-07-weak-password-hash.md) | |
 