# 01 - Architecture ("before" state)

## Goal

This document describes the lab as it is **before any hardening**: what runs, where it runs, and what can reach what. It is the baseline that the later phases (exploitation, hardening, retesting) are measured against.

The "before" design is intentionally flat and permissive.

![schema](img/01-begin-archi.png)

- The web shop `juice-shop` is published on one address of the Mac so that the attacker VM can reach it. 

- The `internal-service` container is not published, so nothing outside Docker can reach it directly. 

Both containers share one Docker network, which means they can talk to each other freely. That is the weakness the hardening phase will address.

## Components

| Component | Role in the scenario | Where it runs | Exposure |
|---|---|---|---|
| `juice-shop` (v20.4.0) | The online shop of "Juice Ltd": the main target | Docker, network `lab` | Port 3000 published on a single bind address |
| `internal-service` (nginx, alpine) | A fake internal admin portal holding fake customer data | Docker, network `lab` | No published port |
| Kali VM | The attacker workstation | VMware Fusion | Sees only what the Mac publishes |
| Mac browser / Burp Suite | Manual web testing | macOS host | Uses the same bind address as the VM |

I am choosing the Host-Only network mode on VMware since the attacker is external, it matches the scenario and the Kali VM does not need access to the internet (everything is local). 

## Network design

- **Docker network `lab`** (bridge): both containers are on it and resolve each other by name.
- **Port publishing**: `juice-shop` is published as `${BIND_IP}:3000:3000`. `BIND_IP` must be set in a local `.env` file (not committed) before starting the lab. On my setup it is set to `172.16.27.1`, the Mac address on the VMware Host-Only network, so the Kali VM can reach the app and the wider network cannot. If the address changes, update `.env`. 
- **No published port** for `internal-service`: it is meant to be reachable only from inside Docker.
- **Why not bind to `0.0.0.0`**: the application is intentionally vulnerable; publishing it on all interfaces would expose it to every device on the network.

## Setup

Prerequisites: Docker Desktop, VMware Fusion, a Kali VM.

1. **Start the Kali VM** before configuring the `.env` to confirm the Host-Only network is active 
2. **Find the Mac address on the VMware Host-Only network.**

   ```bash
   ifconfig bridge100
   ```
   The `inet` line shows `172.16.27.1` : this is my BIND_IP. Inside the Kali VM, the same network appears as `eth0`:
   ```bash
   ip addr show eth0
   ```
3. **Configure the bind address.** Copy `.env.example` to `.env` and set `BIND_IP=172.16.27.1`.
4. **Check the configuration, then start the lab.**
   ```bash
   cd docker
   docker compose up -d
   docker compose ps
   ```

Both containers are running : 

![docker-compose-ps](img/01-docker-compose-ps.png)

The full file is in [`docker/docker-compose.yml`](../docker/docker-compose.yml).

## Verification

I ran these checks to confirm the lab behaves as designed. "Expected" is what the design predicts; "Observed" is what I actually saw.

| # | From | Command | Expected | Observed |
|---|---|---|---|---|
| 1 | Kali VM | `curl -I http://172.16.27.1:3000` | `HTTP/1.1 200 OK` | [+] `HTTP/1.1 200 OK` |
| 2 | Kali VM | `curl --max-time 3 http://172.16.27.1:80` | Connection refused (nginx has no published port) | [+]Failed to connect |
| 3 | Kali VM | `nmap -n -p 3000 172.16.27.1` | Port 3000 open | [+] Port 3000 open |
| 4 | Docker network | `docker run --rm --network docker_lab curlimages/curl -I http://internal-service` | nginx responds (containers can reach each other freely) | [+] `HTTP/1.1 403 Forbidden` |
| 5 | Mac | `curl --max-time 3 http://127.0.0.1:3000` | Connection refused (Juice Shop is not bound to 127.0.0.1) | [+] Failed to connect |

- `172.16.27.1` is the Mac's address on the VMware Host-Only network (`bridge100`). 
- The Kali VM is at `172.16.27.128` on the same network.

### Check 1 — Juice Shop reachable from Kali VM

Confirms that the Kali VM can reach Juice Shop over the Host-Only network. 

```
$ curl -I http://172.16.27.1:3000

HTTP/1.1 200 OK
Access-Control-Allow-Origin: *
X-Content-Type-Options: nosniff
X-Frame-Options: SAMEORIGIN
Feature-Policy: payment 'self'
X-Recruiting: /#/jobs
Accept-Ranges: bytes
Cache-Control: public, max-age=0
Last-Modified: Sun, 08 Nov 2026 18:52:55 GMT
ETag: W/"2700-1a1bc81a358"
Content-Type: text/html; charset=UTF-8
Content-Length: 9984
Vary: Accept-Encoding
Date: Sat, 21 Nov 2026 21:25:12 GMT
Connection: keep-alive
Keep-Alive: timeout=5
```

Juice shop page from Kali on http://172.16.27.1:3000 

![Juiceshop page from Kali](img/01-juiceshop-page.png)


### Check 2 — Internal service not reachable from Kali VM

Confirms that `internal-service` has no published port. The Kali VM cannot reach it directly, it is only accessible from inside the Docker network.

```
$ curl --max-time 3 http://172.16.27.1:80

curl: (7) Failed to connect to 172.16.27.1 port 80 after 0 ms: Couldn't connect to server
```

### Check 3 — Port 3000 open on Kali nmap scan

Confirms that port 3000 is visible from the attacker's perspective. This is what a real external attacker would see first.

```
$ nmap -n -p 3000 172.16.27.1

Starting Nmap 7.98 ( https://nmap.org ) at 2026-11-21 23:05 +0100
Nmap scan report for 172.16.27.1
Host is up (0.00017s latency).

PORT     STATE SERVICE
3000/tcp open  ppp

MAC Address: 86:2F:57:B3:3F:46 (Unknown)
Nmap done: 1 IP address (1 host up) scanned in 0.15 seconds
```

### Check 4 — Internal service reachable from inside the Docker network

Launches a container (removes it just after) on the `Docker_lab` network and tries to reach `internal-service` by name. 
If the `juice-shop` is compromised by an attacker, the `internal-service` will be directly reachable because of the the flat network. The 403 response proves nginx is reachable.

```
$ docker run --rm --network docker_lab curlimages/curl -I http://internal-service

HTTP/1.1 403 Forbidden
Server: nginx/1.30.6
Date: Sat, 21 Nov 2026 22:25:21 GMT
Content-Type: text/html
Content-Length: 153
Connection: keep-alive
```

### Check 5 — Juice Shop not reachable on 127.0.0.1 from the Mac

Confirms that Juice Shop is bound only to `172.16.27.1`, not to all interfaces. If this check succeded, the app would be reachable from any process on the Mac.

```
$ curl --max-time 3 http://127.0.0.1:3000

curl: (7) Failed to connect to 127.0.0.1 port 3000 after 0 ms: Couldn't connect to server
```


## Observations

Even though the design is intentionally permissive, the port declaration has to be specific in the `docker-compose.yml.` Only using `:3000` (`0.0.0.0:3000 equivalent`) allows all of the network traffic (wifi, LAN, VPN) to access the container which is bad. `127.0.0.1` allows the mac but not the kali machine so the only right choice is to bind to the Host-Only interface address (`BIND_IP`), which is reachable from the Kali VM but not from the outside.

Howerver `BIND_IP` without any default option is dangerous since if the .env happens to be missing compose replaces the variable with void and publishes the port on all interfaces. 
-> `{BIND_IP:?BIND_IP must be set in .env}` or `{BIND_IP:-127.0.0.1}`

The most critical flaw in this architecture is the absence of segmentation of the Docker Network. `internal-service` represents what a compagny never wants exposed, but for an attacker compromising the Juice shop is enough to be able to reach it. Nginx returned 403 because `internal-service` was still empty (no `index.html` file), but once created, the output is 200 proving that the attacker would in fact reach it. 

## Design decisions

- **Pinned image versions**: the lab stays reproducible instead of drifting with `latest`.
- **Attacker outside Docker**: a VM sees only published ports, like a real external attacker.

## Known limitations

- Single flat network, no reverse proxy, no WAF, no logging: all intentional for the "before" state.
- The `internal-service` content is fake; no real data is used anywhere in this lab.
