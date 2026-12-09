# F-05 - DOM-based XSS in product search

| | |
|---|---|
| **OWASP Top 10:2025** | A05 Injection |
| **Attacker** | A1 (anonymous) |
| **Severity** | Medium |
| **Where** | Product search, reflected in `<span id="searchValue">` |
| **Found** | 2026-12-05 |

## Summary

The search term is put back into the page as HTML, without being sanitised. An attacker can make the victim's browser run their own JavaScript on the shop. I used it to read the victim's session token, through a crafted link.

## How I found it

1. I searched a simple tag `<b>test</b>`. The word showed up in **bold**, so the app renders my input as HTML, not as plain text.
2. I tried a `<script>` payload. It did not run. In the browser developer tools, I found that the app's JavaScript inserts the search term with `innerHTML` (`innerHTML`,t.searchValue in the minified code), and browsers do not execute `<script>` tags added this way.
3. I used an `<img>` tag with an `onerror` handler instead:
   ```
   <img src=1 onerror=alert(document.domain)>
   ```
   The image source `1` is invalid, so the browser runs the `onerror` code. An alert popped up showing `172.16.27.1` (the app's own domain), which proves my JavaScript ran in the context of the application.
4. To show real impact, I read the session token from local storage:
   ```
   <img src=1 onerror="alert(localStorage.getItem('token'))">
   ```
   The alert showed the full JWT of the logged-in user, so the injected script can read the session token.
5. I delivered the same payload through the URL, so it fires when the page loads, without typing anything in the search bar:
   ```
   http://172.16.27.1:3000/#/search?q=%3Cimg%20src%3D1%20onerror%3D%22alert(localStorage.getItem('token'))%22%3E
   ```
   The special characters are URL-encoded (`<` = `%3C`, `>` = `%3E`, space = `%20`, `=` = `%3D`, `"` = `%22`). Opening this link pops the alert with the session token.

## Evidence

Payloads (typed in the search bar):
```
<img src=1 onerror=alert(document.domain)>
<img src=1 onerror="alert(localStorage.getItem('token'))">
```
Delivery link:
```
http://172.16.27.1:3000/#/search?q=%3Cimg%20src%3D1%20onerror%3D%22alert(localStorage.getItem('token'))%22%3E
```
Results: an alert showing `172.16.27.1`, then an alert showing the user's session token (redacted in the screenshot). The link reproduces the token alert on page load.

Evidence: `exploitation/evidence/F-05/` (screenshots of the two alerts).

## Impact

The injected script can read the session token from local storage (`localStorage.getItem("token")`). With this token, an attacker can use the victim's account without the password (session hijacking). If the victim is an admin, the attacker gets admin access. The victim only has to open the link.

In theory, the script could also do actions as the victim (place an order, change account details) or show a fake login form. I only tested reading the token. I also did not test sending the token to an attacker's server, because the Kali VM has no internet access (Host-Only network).

## Fix / mitigation

- **Fix (code)**: never insert user input with `innerHTML`. Use safe output encoding. Angular escapes HTML by default unless this is explicitly bypassed, so the app probably disables that protection here.
- **Mitigation (headers)**: a `Content-Security-Policy` limits what an injected script can do (see F-02). Storing the session token in an `HttpOnly` cookie instead of local storage would also prevent JavaScript from reading it.

## Status after hardening

<filled in phase 4>