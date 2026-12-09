# 01 - Architecture ("before" state)

## Goal

This document describes the lab as it is **before any hardening**: what runs, where it runs, and what can reach what. It is the baseline that the later phases (exploitation, hardening, retesting) are measured against.

The "before" design is intentionally flat and permissive.

![Lab architecture before hardening: the Mac browser and the Kali VM reach juice-shop on BIND_IP:3000; juice-shop can reach internal-service inside the flat lab network.](img/01-begin-archi.png)

`BIND_IP` = 172.16.27.1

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

- **Docker network `lab`** (bridge): both containers are on it and resolve each other by name. Compose prefixes the project name (`docker`), so the network appears as `docker_lab` in Docker commands.
- **Port publishing**: `juice-shop` is published as `${BIND_IP:?BIND_IP must be set in .env}:3000:3000`. `BIND_IP` must be set in a local `.env` file (not committed) before starting the lab. On my setup it is set to `172.16.27.1`, the Mac address on the VMware Host-Only network, so the Kali VM can reach the app and the wider network cannot. If the address changes, update `.env`. 
- **No published port** for `internal-service`: it is meant to be reachable only from inside Docker.
- **Why not bind to `0.0.0.0`**: the application is intentionally vulnerable; publishing it on all interfaces would expose it to every device on the network.

## Setup

Prerequisites: Docker Desktop, VMware Fusion, a Kali VM.

1. **Starting the Kali VM** before configuring the `.env`, to confirm the Host-Only network is active.
2. **Finding the Mac address on the VMware Host-Only network.**

   ```bash
   ifconfig bridge100
   ```
   The `inet` line shows `172.16.27.1` : this is my BIND_IP. Inside the Kali VM, the same network appears as `eth0`:
   ```bash
   ip addr show eth0
   ```
3. **Configuring the bind address.** Copying `docker/.env.example` to `docker/.env` and setting `BIND_IP=172.16.27.1`.
4. **Checking the configuration, then starting the lab.**
   ```bash
   cd docker
   docker compose config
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
| 2 | Mac, then Kali VM | `docker compose ps`, `docker compose port internal-service 80`, then `curl --max-time 3 http://172.16.27.1:80` | No host port mapping for `internal-service`; port 80 refused, unlike port 3000 | [+] `80/tcp` only, `:0`, failed to connect |
| 3 | Kali VM | `nmap -n -p 3000 172.16.27.1` | Port 3000 open | [+] Port 3000 open |
| 4 | Docker network | `docker run --rm --network docker_lab curlimages/curl -I http://internal-service` | nginx responds (containers can reach each other freely) | [+] `HTTP/1.1 200 OK` |
| 5 | Mac | `curl --max-time 3 http://127.0.0.1:3000` | Connection refused (Juice Shop is not published on 127.0.0.1) | [+] Failed to connect |
| 6 | Kali VM | `nmap -n -p 22,80,443,3000,8080 172.16.27.1` | Only 3000 open (baseline for retesting) | [+] Only 3000 open, others closed |

- `172.16.27.1` is the Mac's address on the VMware Host-Only network (`bridge100`). 
- The Kali VM is at `172.16.27.128` on the same network.

### Check 1 - Juice Shop reachable from Kali VM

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


### Check 2 - Internal service not published

Confirms that `internal-service` has no published port: it is only reachable from inside the Docker network.

Direct proof, from the Mac (in `docker/`):

```
$ docker compose ps

NAME               IMAGE                           COMMAND                  SERVICE            CREATED          STATUS          PORTS
internal-service   nginx:1.30.6-alpine             "/docker-entrypoint.…"   internal-service   42 minutes ago   Up 2 minutes   80/tcp
juice-shop         bkimminich/juice-shop:v20.4.0   "/nodejs/bin/node /j…"   juice-shop         54 minutes ago       Up 2 minutes   172.16.27.1:3000->3000/tcp
```

`internal-service` shows `80/tcp` with no host address and no arrow: nginx listens on port 80 inside the container, but no port of the Mac is mapped to it. `juice-shop` shows a mapping (`172.16.27.1:3000->3000/tcp`).

```
$ docker compose port internal-service 80

:0
```

`:0` means no host port is mapped to port 80 of `internal-service`.

Negative control from the Kali VM (to compare with Check 1, where port 3000 answers):

```
$ curl --max-time 3 http://172.16.27.1:80

curl: (7) Failed to connect to 172.16.27.1 port 80 after 0 ms: Couldn't connect to server
```

### Check 3 - Port 3000 open on Kali nmap scan

Confirms that port 3000 is visible from the attacker's perspective. This is what a real external attacker would see first.

```
$ nmap -n -p 3000 172.16.27.1

Starting Nmap 7.98 ( https://nmap.org ) at 2026-11-21 23:05 +0100
Nmap scan report for 172.16.27.1
Host is up (0.00017s latency).

PORT     STATE SERVICE
3000/tcp open  ppp

MAC Address: 86:2F:57:B3:3F:64 (Unknown)
Nmap done: 1 IP address (1 host up) scanned in 0.15 seconds
```

### Check 4 - Internal service reachable from inside the Docker network

Launches a container (removes it just after) on the `docker_lab` network and tries to reach `internal-service` by name. 
If the `juice-shop` is compromised by an attacker, the `internal-service` will be directly reachable because of the flat network.

```
$ docker run --rm --network docker_lab curlimages/curl -I http://internal-service/

HTTP/1.1 200 OK
Server: nginx/1.30.6
Date: Sat, 28 Nov 2026 15:12:46 GMT
Content-Type: text/html
Content-Length: 282
Last-Modified: Sat, 28 Nov 2026 15:05:49 GMT
Connection: keep-alive
ETag: "6b0aedcd-11a"
Accept-Ranges: bytes
```

```
$ docker run --rm --network docker_lab curlimages/curl -s http://internal-service/customers.csv

id,name,email,city
1,Alice Test,alice@example.com,Testville
2,Bob Sample,bob@example.com,Sampleton
3,Carol Demo,carol@example.com,Demoburg
```


### Check 5 - Juice Shop not reachable on 127.0.0.1 from the Mac

Confirms that Juice Shop is not published on the loopback interface. Together with `docker compose ps` (Check 2), which shows the only mapping is `172.16.27.1:3000->3000/tcp`, this shows the app is published on the Host-Only address only, not on all interfaces.

```
$ curl --max-time 3 http://127.0.0.1:3000

curl: (7) Failed to connect to 127.0.0.1 port 3000 after 0 ms: Couldn't connect to server
```

### Check 6 - Only port 3000 open

This is the "before" baseline : after hardening, the same scan should show only the reverse proxy port open.

```
$ nmap -n -p 22,80,443,3000,8080 172.16.27.1   

Starting Nmap 7.98 ( https://nmap.org ) at 2026-11-28 16:39 +0100
Nmap scan report for 172.16.27.1
Host is up (0.00018s latency).

PORT     STATE  SERVICE
22/tcp   closed ssh
80/tcp   closed http
443/tcp  closed https
3000/tcp open   ppp
8080/tcp closed http-proxy
MAC Address: 86:2F:57:B3:3F:64 (Unknown)

Nmap done: 1 IP address (1 host up) scanned in 0.13 seconds
```

## Observations

Even though the design is intentionally permissive, the port declaration has to be specific in `docker-compose.yml`. Only using `3000:3000` (equivalent to `0.0.0.0:3000`) allows all of the network traffic (wifi, LAN, VPN) to access the container which is bad. `127.0.0.1` allows the mac but not the kali machine so the only right choice is to bind to the Host-Only interface address (`BIND_IP`), which is reachable from the Kali VM and, by design, not from other networks (not tested from another device).

However, a `BIND_IP` without any safeguard would be risky: if `.env` were missing, the variable would be empty and the host address would disappear from the port mapping (not tested). To avoid this, the compose file uses `${BIND_IP:?BIND_IP must be set in .env}`, which makes Compose stop with an error instead of starting. I tested it by renaming `.env` and running `docker compose config`:

```
$ docker compose config
error while interpolating services.juice-shop.ports.[]: required variable BIND_IP is missing a value: BIND_IP must be set in .env
```

The most critical flaw in this architecture is the absence of segmentation of the Docker Network. `internal-service` represents what a company never wants exposed, but an attacker only needs to compromise Juice Shop to reach it. Nginx returns 403 if `internal-service` is still empty (no `index.html` file), but once created, the output is 200 proving that the attacker would in fact reach it. 

## Design decisions

- **Pinned image versions**: the lab stays reproducible instead of drifting with `latest`.
- **Attacker outside Docker**: a VM sees only published ports, like a real external attacker.

## Known limitations

- Single flat network, no reverse proxy, no WAF, no logging: all intentional for the "before" state.
- The `internal-service` content is fake; no real data is used anywhere in this lab.