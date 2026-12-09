# 02 - Methodology

## References

- **PTES** (Penetration Testing Execution Standard): the order of the phases.
- **OWASP WSTG** (Web Security Testing Guide): the checklist of what to test.
- **OWASP Top 10:2025**: the classification of findings.

| PTES phase | In this project |
|---|---|
| Pre-engagement, threat modeling | [00-scoping.md](00-scoping.md) |
| Intelligence gathering | [exploitation/00-recon.md](../exploitation/00-recon.md) |
| Vulnerability analysis, exploitation | [write-ups/](../write-ups/README.md) |
| Post-exploitation | Assume-breach phase (attacker already inside `juice-shop`) |
| Reporting | Final report (phase 5, not written yet) |

## Tools

Kali VM (VMware Fusion, Host-Only network), Burp Suite Community, Firefox with FoxyProxy, nmap, curl, John the Ripper.

## Workflow for each finding

1. **Hypothesis**
2. **Test** (usually in Burp Repeater)
3. **Exploit**
4. **Evidence** in `exploitation/evidence/F-XX/` (raw request/response, screenshot)
5. **Write it up** in `write-ups/F-XX-<name>.md` and add a line to the [register](../write-ups/README.md).

## Severity

| Severity | Criteria |
|---|---|
| **Critical** | An anonymous attacker takes control of the application or reads all its data. |
| **High** | Access to other users' data or accounts, or to admin functions. |
| **Medium** | Limited data exposure, or an attack that needs the victim's interaction. |
| **Low** | Information disclosure or missing hardening that only helps other attacks. |

## Retest status (phase 4)

- **Fixed**: the cause is removed.
- **Mitigated**: the cause remains, but a control around the app (reverse proxy, WAF, segmentation) blocks or limits the attack.
- **Still exploitable**: the attack still works.