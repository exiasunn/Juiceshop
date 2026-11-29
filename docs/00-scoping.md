# Project scoping

## Scenario

“Juice Ltd” is a small online shop. Its web shop (OWASP Juice Shop) runs in a container hosted by a small IT team with no dedicated security staff.

## Assets

- Customer accounts (emails, password hashes, addresses)
- Orders and payment data (including credit card numbers, stored in cleartext in some cases)
- Admin back-office access
- Availability of the shop

## Threat model

- A1 - Anonymous external attacker, financially motivated: wants to take over accounts, steal customer data or reach the admin area.
- A2 - Authenticated customer acting maliciously: tries to access other users' data or abuse business logic.
- B -  Assume-breach scenario: the attacker has already compromised `juice-shop` and has code execution inside the container. From there, they can reach `internal-service` directly over the Docker network, since both containers share the same flat network with no segmentation.

## Scope / rules of engagement

- In scope: only my own containers, reachable on the VMware Host-Only network (`172.16.27.1`) or on the internal Docker network.
- Out of scope: any system I do not own, my local network, any real person's data.

## Success criteria (measurable)

1. At least 10 vulnerabilities exploited, covering at least 5 OWASP Top 10
categories, each with evidence (screenshot or request/response).
2. Everysted af finding is reteter hardening and classified:
fixed / mitigated / still exploitable.
3. After hardening, a port scan from the attacker shows only the reverse proxy exposed (to be added during hardening).
4. At least 5 of the attacks leave a visible trace in the logs.