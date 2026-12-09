# Juice Shop pentest and hardening lab

A personal lab project where I attack a deliberately vulnerable web shop ([OWASP Juice Shop](https://owasp.org/www-project-juice-shop/)), then harden its environment, then attack it again to check what the hardening really changed.

The scenario: "Juice Ltd" is a small online shop run by a small IT team with no security staff. I play the external attacker, write up each finding like in a pentest report, and later act as the admin who has to fix things.

> Everything runs locally on my own machine. No real system and no real data are involved.

## Status

| Phase | Status |
|---|---|
| 1. Scoping and lab setup | Done |
| 2. Exploitation | In progress (7 findings so far, goal: 10) |
| 3. Hardening (reverse proxy, network segmentation, logging) | To do |
| 4. Retesting every finding | To do |
| 5. Final report | To do |

## Lab architecture

- `juice-shop` (v20.4.0) and a fake `internal-service` (nginx) run in Docker on my Mac, on one flat Docker network.
- Juice Shop is published only on the Mac's VMware Host-Only address (`BIND_IP`), not on all interfaces.
- The attacker is a Kali VM (VMware Fusion, Host-Only network), so it only sees what the Mac publishes.

![Lab architecture before hardening](docs/img/01-begin-archi.png)

Details, setup steps and verification checks: [docs/01-architecture.md](docs/01-architecture.md)

## Findings so far

| ID | Finding | OWASP Top 10:2025 | Severity |
|---|---|---|---|
| F-01 | CORS wildcard | A02 Security Misconfiguration | Low |
| F-02 | Weak or missing security headers | A02 Security Misconfiguration | Low |
| F-03 | Verbose error page | A10 Mishandling of Exceptional Conditions | Low |
| F-04 | Login bypass via SQL injection | A05 Injection | Critical |
| F-05 | DOM-based XSS in product search | A05 Injection | Medium |
| F-06 | IDOR on another user's basket | A01 Broken Access Control | Medium |
| F-07 | Weak password storage (unsalted MD5) | A04 Cryptographic Failures | High |

Full register with attacker profile and links to each write-up: [write-ups/README.md](write-ups/README.md)

## Documentation

- [00 - Scoping](docs/00-scoping.md): scenario, assets, threat model, rules of engagement, success criteria
- [01 - Architecture](docs/01-architecture.md): the "before" lab and how I checked it
- [02 - Methodology](docs/02-methodology.md): references (PTES, OWASP WSTG), workflow, severity scale
- [Write-ups](write-ups/README.md): one file per finding
- Evidence (raw requests/responses, screenshots): [exploitation/evidence/](exploitation/evidence/)

## Repository layout

```
docker/          docker-compose.yml, .env.example, internal-service files
docs/            scoping, architecture, methodology
exploitation/    recon notes and evidence for each finding
write-ups/       findings register and one write-up per finding
hardening/       (phase 3)
retesting/       (phase 4)
```

## Tools

Kali Linux, Burp Suite Community, Firefox + FoxyProxy, nmap, curl, John the Ripper.

## License

MIT, see [LICENSE](LICENSE). OWASP Juice Shop itself is a separate project with its own license.
