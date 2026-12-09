# F-06 - IDOR: viewing another user's basket

| | |
|---|---|
| **OWASP Top 10:2025** | A01 Broken Access Control |
| **Attacker** | A2 (authenticated customer) |
| **Severity** | Medium |
| **Where** | `GET /rest/basket/{id}` (API endpoint) |
| **Found** | 2026-12-06 |

## Summary

The basket is fetched from the API by a numeric id in the request path (`GET /rest/basket/{id}`). The app does not check that the basket belongs to the logged-in user, so sending a request with another id returns another user's basket. The id is not visible in the browser address bar; the call is made in the background and can be changed with a proxy like Burp.

## How I found it

1. Logged in as a normal customer (basket id 6), added a product, and opened my basket.
2. In Burp, I saw the background request `GET /rest/basket/6`.
3. I sent it to Repeater and changed the id to `/rest/basket/1`.
4. The JSON response returned the admin's basket (id 1), which is not mine. A normal user can therefore read another user's basket.

## Evidence

My own basket:
```
GET /rest/basket/6 HTTP/1.1
Authorization: Bearer <JWT redacted>

HTTP/1.1 200 OK
{"status":"success","data":{"id":6,"UserId":26, ... (my items) ...}}
```

Another user's basket (id changed to 1 in Burp):
```
GET /rest/basket/1 HTTP/1.1
Authorization: Bearer <JWT redacted>

HTTP/1.1 200 OK
{"status":"success","data":{"id":1,"UserId":1, ... (the admin's items, not mine) ...}}
```

Same token in both requests: my basket belongs to `UserId` 26 (my test account), basket 1 belongs to `UserId` 1 (the admin).

Evidence: `exploitation/evidence/F-06/` (`own-basket.txt` for basket 6, `request-response.txt` for basket 1, captured in Burp)

## Impact

Any authenticated user can read any other user's basket by changing the id in the API request. The exposed data here is low-sensitivity (basket contents), which is why I rate it Medium. If other endpoints (orders, addresses, payment data) have the same missing check, the impact would be much higher. I have not tested them yet.

## Fix / mitigation

- **Fix (code)**: before returning a basket, check server-side that it belongs to the authenticated user. Authorization must never rely on the id being hard to guess.

## Status after hardening

<filled in phase 4>