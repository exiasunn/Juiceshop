# F-03 - Verbose error page on `/rest/admin`

| | |
|---|---|
| **OWASP Top 10:2025** | A10 Mishandling of Exceptional Conditions |
| **Attacker** | A1 (anonymous) |
| **Severity** | TBD |
| **Where** | `GET /rest/admin` |
| **Found** | 2026-11-28 |

## Summary

Requesting `/rest/admin` returns an HTTP 500 error page with a full stack trace. It reveals the framework and its version, the installation path and internal file names. This also solved the Juice Shop "Error Handling" challenge.

## Evidence

```
$ curl -si http://172.16.27.1:3000/rest/admin

HTTP/1.1 500 Internal Server Error
Content-Type: text/html; charset=utf-8
...
<h1>OWASP Juice Shop (Express ^4.22.1)</h1>
<h2><em>500</em> Error: Unexpected path: /rest/admin</h2>
<ul id="stacktrace">
  <li>at /juice-shop/build/routes/angular.js:18:18</li>
  <li>at /juice-shop/build/lib/utils.js:275:26</li>
  <li>at Layer.handle [as handle_request] (/juice-shop/node_modules/express/lib/router/layer.js:95:5)</li>
  ...
  <li>at /juice-shop/build/lib/insecurity.js:218:5</li>
</ul>
```

Full response: `exploitation/evidence/F-03/response.txt`. Rendered page: `error-page.png`.

## Impact

An anonymous attacker learns:
- the technology and version (Node.js, Express 4.x), to look for known vulnerabilities;
- the installation path on the server (`/juice-shop/`);
- internal file names (`routes/verify.js`, `lib/insecurity.js`), which point to interesting parts of the code.

On its own this does not compromise the shop, but it makes the next attacks easier.

## Fix / mitigation

- **Fix (code)**: return a generic error message; log the details on the server only.
- **Mitigation (reverse proxy)**: replace the application's error pages with a generic page.

## Status after hardening

<filled in phase 4>