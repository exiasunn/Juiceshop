# F-07 - Weak password storage (unsalted MD5)

| | |
|---|---|
| **OWASP Top 10:2025** | A04 Cryptographic Failures |
| **Attacker** | A1 (anonymous) |
| **Severity** | High |
| **Found** | 2026-12-06 |

## Summary

User passwords are stored as unsalted MD5 hashes, and the hash is exposed on the client side inside the session token (JWT). I recovered the admin password by cracking its hash offline.

## How I found it

1. The session token (JWT) has three parts: header, payload, signature. The payload (middle part) is Base64-encoded.
2. I decoded the admin's JWT payload in Burp Decoder. It contains a `password` field:
   ```
   "password":"0192023a7bbd73250516f069df18b500"
   ```
3. The value is 32 hex characters. `hash-identifier` reported it as MD5.
4. I cracked it offline with John the Ripper and the rockyou wordlist:
   ```
   john --pot=f07.pot --format=raw-md5 --wordlist=/usr/share/wordlists/rockyou.txt hash.txt
   ```
   Result: `admin123`, found in under a second. John cracked it as plain MD5 (`raw-md5`), which shows there is no salt.

This solved the Juice Shop "Password Strength" challenge.

## Evidence

Decoded JWT payload (admin), relevant part:
```
"email":"admin@juice-sh.op","password":"0192023a7bbd73250516f069df18b500","role":"admin"
```
Cracked password: `admin123`

Evidence: `exploitation/evidence/F-07/` (decoded payload, hash file, John output)

## Impact

MD5 is a bad choice for passwords, for three reasons:
- it is very fast, so a wordlist attack is quick (here, under one second);
- there is no salt, so two users with the same password have the same hash;
- the hash is inside the JWT, so anyone who has the token can read it (see F-04, F-05).

If an attacker gets a user's token (for example with the XSS in F-05), they can find the password offline. With the admin password, I can log in as admin normally.

## Fix / mitigation

- **Fix (code)**: hash passwords with a slow, salted algorithm designed for passwords (bcrypt, scrypt, or Argon2).
- **Fix (code)**: never include the password hash in the JWT or any client-side data.

## Status after hardening

<filled in phase 4>
