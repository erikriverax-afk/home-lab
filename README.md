# Home Lab

I'm building a secure home network from scratch, with ad blocking, private DNS, a firewall and remote VPN access, so I can learn networking hands-on and protect every device in my home.

This repo documents each phase: what I built, how it works, the problems I ran into, and how I fixed them. Each phase starts with a plain-English explanation, then the technical details. New terms are explained in the [glossary](#glossary) at the bottom.

## The big picture, in plain English

My PC now does three jobs for my whole home, all running on hardware I already own:

1. **It's a bouncer for the internet (Phase 1).** Every time a phone, tablet or computer wants to visit a website, it first asks "what's the address for this name?" My PC answers those questions. If the name belongs to an ad, a tracker, or a known scam or malware site, it refuses to answer, so that content never loads. The questions that do get answered are sent out encrypted, so my internet provider can't read them.
2. **It's a secret tunnel back home (Phase 2).** When I'm away, on cellular or at a coffee shop, my phone connects back to my PC through an encrypted tunnel. That means I keep the ad blocking, I'm protected on public Wi-Fi, and I can reach things on my home network, from anywhere.
3. **It's my own private AI (Phase 3).** I run a ChatGPT-style assistant on my own graphics card. My chats never leave my house, there's no subscription, and I can use it from my phone through the tunnel.

Only **one** door is open to the internet: the tunnel. Everything else (the ad blocker's dashboard, the AI) can only be reached from inside my home or through the tunnel.

| Phase | What | Status |
|---|---|---|
| 1 | [Ad blocking + private DNS](#phase-1-ad-blocking--private-dns-pi-hole--unbound) (Pi-hole + Unbound) | ✅ Done |
| 2 | [Remote access from anywhere](#phase-2-remote-access-wireguard-vpn) (WireGuard VPN + DuckDNS) | ✅ Done |
| 3 | [Self-hosted AI server](#phase-3-self-hosted-ai-server-ollama--open-webui) (Ollama + Open WebUI on my GPU) | ✅ Done |
| 4 | Dedicated router + firewall (OPNsense) | Planned |
| 5 | My own Wi-Fi access point + VLANs (main / guest / IoT) | Planned |
| 6 | Intrusion detection + monitoring (CrowdSec / Suricata) | Planned |

## Hardware & software

- **PC:** AMD Ryzen 7 7800X3D, Radeon RX 9070 XT, 16 GB RAM, wired Ethernet
- **OS:** Omarchy (Arch Linux + Hyprland)
- **Containers:** Docker + Docker Compose
- **Router:** ISP-provided router
- **Firewall:** UFW with `ufw-docker`

## Network diagram

```
                         Internet
                            │
                    ISP router (NAT)    
               UDP 51820 forwarded to PC
                            │
        ┌───────────────────┴────────────────────┐
        │            PC  192.168.1.174           │
        │                                        │
        │  WireGuard wg0 (10.8.0.1) ◄── phone (10.8.0.2), from anywhere
        │        │                               │
        │        ▼ DNS                           │
        │  Pi-hole (blocks ads/trackers)         │
        │        │                               │
        │        ▼                               │
        │  Unbound ──── DNS-over-TLS ──► Quad9 / Cloudflare
        │                                        │
        │  Open WebUI :3000 ──► Ollama (localhost only) ──► RX 9070 XT
        └────────────────────────────────────────┘
```

---

## Phase 1: Ad blocking + private DNS (Pi-hole + Unbound)

**Goal:** block ads and trackers for every device on my network, and stop my ISP from seeing my DNS lookups.

### In plain English

Computers find websites by number (an IP address), not by name. Before loading `news-site.com`, a device asks a **DNS server**, "what's the number for this name?" It's like looking up a name in a phone book.

**Pi-hole** is my own phone book. It has a list of about 683,000 names that belong to ads, trackers, malware and scams. When a device asks for one of those, Pi-hole pretends it doesn't exist, so the ad or the scam page never loads. This works for every device that uses it, including phones and smart TVs, with nothing to install on them.

**Unbound** handles the lookups Pi-hole allows. It sends them out **encrypted**, so my internet provider can't see which websites I look up.

### How it works

1. A device asks Pi-hole for a domain name.
2. If it's on a blocklist (ads, trackers, malware), Pi-hole answers with nothing, so the ad never loads.
3. Otherwise Pi-hole forwards it to **Unbound**, which sends it to Quad9 or Cloudflare **encrypted with DNS-over-TLS** (port 853). My ISP can't read or change my lookups.
4. Unbound is on a private Docker network with no published ports. Only Pi-hole can talk to it.

### Files

- [`pihole/compose.yaml`](pihole/compose.yaml): Pi-hole + Unbound containers
- [`pihole/unbound/forward-records.conf`](pihole/unbound/forward-records.conf): encrypted upstream DNS servers
- [`pihole/.env.example`](pihole/.env.example): the admin password goes in a `.env` file that is **not** committed
- [`pihole/theme-sync`](pihole/theme-sync): a script that repaints the Pi-hole dashboard in my desktop theme's colors

### Setup

```bash
cd pihole
cp .env.example .env        # then set a real password in .env
docker compose up -d
```

Admin page: `http://<pc-ip>:8080/admin`

### Blocklists

The default list blocked about 80,000 domains. I added two lists from HaGeZi, chosen because they're well maintained and rarely break websites:

| List | What it blocks | Domains |
|---|---|---|
| StevenBlack (default) | Ads and trackers | ~82,000 |
| [HaGeZi Pro](https://raw.githubusercontent.com/hagezi/dns-blocklists/main/adblock/pro.txt) | Ads, trackers, telemetry | ~239,000 |
| [HaGeZi Threat Intelligence](https://raw.githubusercontent.com/hagezi/dns-blocklists/main/adblock/tif.medium.txt) | Malware, phishing, scam sites | ~428,000 |
| **Total (duplicates removed)** | | **~683,000** |

The threat-intelligence list turns Pi-hole from just an ad blocker into a security layer: if anything on my network tries to reach a known malware or phishing site, the lookup fails.

**Managing lists in the dashboard:**
- **Add a list:** Lists → paste the address → Add blocklist → Tools → Update Gravity
- **Unblock a site that broke:** Query Log → find the red (blocked) domain → Domains → Add to allowed domains
- **Pause a list:** Lists → Enabled toggle → Update Gravity

### Problems I hit and how I fixed them

**Port 53 was already taken.** `systemd-resolved` already listens on port 53 (on `127.0.0.53` and Docker's bridge `172.17.0.1`), so Pi-hole couldn't bind to all addresses. **Fix:** bind Pi-hole's DNS only to the PC's LAN address (`192.168.1.174:53`).

**Pi-hole was "healthy" but not working.** After a reboot the dashboard was unreachable, even though `docker ps` said the container was running and healthy. `docker inspect` showed the container had **no network IP and no published ports**, and the Docker log showed that only Unbound had joined the network at boot. `docker restart` kept the broken state. **Fix:** recreate the container:

```bash
docker compose up -d --force-recreate pihole
```

**Lesson:** "healthy" only means the container passed its own internal check. Always test from outside too (open the page, run a DNS query against the LAN IP).

**Safari couldn't open the dashboard.** On my iPad, Safari auto-upgraded the address to `https://`, but the dashboard on port 8080 only serves plain HTTP, so I got *"couldn't establish a secure connection."* **Fix:** type the full `http://` address and don't tap the autocomplete suggestion.

**My iPhone stopped using Pi-hole at home.** Pi-hole's query log showed no lookups at all from my phone on home Wi-Fi, so ads weren't being blocked. The phone's manual DNS setting had been reset. **Fix:** Settings → Wi-Fi → (i) → Configure DNS → Manual, remove every other server, add the Pi-hole address. The router keeps handing out an IPv6 DNS server that iOS adds back, but the query log confirmed the phone was using Pi-hole again anyway.

---

## Phase 2: Remote access (WireGuard VPN)

**Goal:** connect to my home network securely from anywhere, and get Pi-hole ad blocking on my phone even on cellular or public Wi-Fi.

### In plain English

A **VPN** is an encrypted tunnel. When my phone is away from home, it wraps everything it sends in encryption and sends it to my PC, which passes it on to the internet. Anyone watching the coffee-shop Wi-Fi only sees scrambled data going to my house.

- **WireGuard** is the VPN software. My phone and my PC each have a pair of **keys**, like a lock and a key that only fit each other. My PC ignores anyone without the right key, so to strangers it looks like nothing is there.
- **Port forwarding** tells my home router, "if a tunnel connection arrives, send it to my PC." That's the only door I opened.
- **DuckDNS** gives my home a permanent name. My internet provider can change my home's address at any time, and DuckDNS keeps the name pointing at the current one, so my phone can always find home.
- **On-Demand** in the phone app turns the tunnel on automatically when I leave home and off when I get back.

### How it works

- **WireGuard** runs on the PC and listens on UDP port 51820. The router forwards only that one port.
- Each device has a **key pair**. The PC only answers devices whose public key it knows. To anyone else, the port looks closed.
- The phone sends **all** traffic through the tunnel (`AllowedIPs = 0.0.0.0/0, ::/0`) and uses Pi-hole for DNS, so I get encryption on public Wi-Fi plus ad blocking everywhere.
- The PC **NATs** VPN traffic out of its network card (`MASQUERADE`) so the phone can reach the internet through my home connection.
- **DuckDNS** gives my home a permanent hostname. A systemd timer updates it every 5 minutes in case my ISP changes my IP.

### Files

- [`wireguard/wg0.conf.example`](wireguard/wg0.conf.example): server config (keys removed)
- [`wireguard/phone.conf.example`](wireguard/phone.conf.example): phone config (keys and hostname removed)
- [`wireguard/duckdns.service`](wireguard/duckdns.service) + [`duckdns.timer`](wireguard/duckdns.timer): the dynamic DNS updater
- [`wireguard/duckdns.env.example`](wireguard/duckdns.env.example): DuckDNS domain + token (real file not committed)

### Steps

1. **Check for CGNAT.** I compared my router's WAN IP with the public IP that websites see. They matched, so I have a real public IP and port forwarding works. (If they don't match, the ISP is using CGNAT, and Tailscale is the easier option.)
2. **Install:** `sudo pacman -S wireguard-tools qrencode`
3. **Generate keys** for the server and the phone:
   ```bash
   umask 077
   wg genkey | tee server.key | wg pubkey > server.pub
   wg genkey | tee phone.key  | wg pubkey > phone.pub
   ```
4. **Server config:** fill in `wg0.conf.example` and install it as `/etc/wireguard/wg0.conf`.
5. **Firewall:**
   ```bash
   sudo ufw allow 51820/udp comment 'WireGuard VPN'
   sudo ufw route allow in on wg0 out on enp10s0 comment 'WireGuard to LAN/internet'
   ```
6. **Start it on boot:** `sudo systemctl enable --now wg-quick@wg0`
7. **Router:** forward **UDP** 51820 to the PC (on my router this was done in the ISP's mobile app).
8. **DuckDNS:** create a subdomain, put the token in `duckdns.env`, and enable the timer:
   ```bash
   systemctl --user enable --now duckdns.timer
   loginctl enable-linger $USER   # keep it running even when logged out
   ```
9. **Phone:** turn the phone config into a QR code and scan it **from inside the WireGuard app**:
   ```bash
   qrencode -o phone-qr.png < phone.conf
   ```

### Testing

With Wi-Fi off (cellular only), I turned on the VPN and opened the Pi-hole dashboard at its LAN address. It loaded, and the PC's `wg0` interface showed traffic in both directions. Pi-hole's query log shows requests coming from `10.8.0.2` (the phone).

### Problems I hit and how I fixed them

**Phone scanned the QR code but opened a browser error.** I scanned it with the phone's normal camera, which treated it as a web link. **Fix:** scan from inside the WireGuard app (**+ → Create from QR code**).

**DuckDNS returned `KO`.** The token was one character short from copying. A full token is 36 characters. **Fix:** recopied the whole token; the update returned `OK`.

**"Connected" doesn't mean connected.** The WireGuard app shows the tunnel as on even if it can't reach the server. **Fix:** verify with real traffic. Check `Latest handshake` in the app, or the byte counters on the server (`ip -s link show wg0`).

**Nothing loaded on home Wi-Fi with the VPN on.** At home, the phone tried to reach my house through the internet, and the router wouldn't loop that traffic back inside. **Fix:** On-Demand rules in the WireGuard app: on for cellular and any Wi-Fi *except* my home network.

**Couldn't connect at work.** My workplace Wi-Fi blocks VPNs, so with the tunnel on, nothing loaded. **Fix:** added the work network to the same "except" list. At work I use cellular when I want the tunnel.

### Security notes

- Only **one** port is open to the internet (UDP 51820). The Pi-hole admin page is **not** exposed. I reach it through the VPN.
- Private keys, passwords and tokens are kept out of this repo (see [`.gitignore`](.gitignore)).

---

## Phase 3: Self-hosted AI server (Ollama + Open WebUI)

**Goal:** run my own private ChatGPT-style AI on my graphics card, with no subscription and no data leaving my house, and use it from my phone anywhere through the VPN.

### In plain English

An AI **model** is the AI's "brain": one big file with everything it learned. **Ollama** is like a game console for models: it downloads them and runs them on my graphics card, which is built for exactly the kind of math AI needs. **Open WebUI** is the chat website on top, which looks and works like ChatGPT.

The model I use is **Qwen 2.5 14B**. The "14B" means 14 billion learned settings. Bigger models are smarter but need more graphics memory; my card has 16 GB, so about 14B is the sweet spot. On my iPhone I use the **Conduit** app, which connects to my Open WebUI like a native app.

The AI engine itself only listens inside my PC. The chat website can be reached from my home network or through the VPN, and nowhere else.

### How it works

- **Ollama** downloads AI models and runs them on the GPU through **ROCm** (AMD's GPU compute platform, like NVIDIA's CUDA). It only listens on `127.0.0.1`, so nothing on the network can talk to it directly.
- **Open WebUI** is a ChatGPT-style website in Docker. It uses host networking so it can reach Ollama on localhost, and serves on port **3000** (Pi-hole already has 8080).
- The firewall only lets my **home network** and my **VPN** reach port 3000. It is **not** forwarded on the router, so from outside the only way in is the WireGuard tunnel.

```
phone (anywhere) ──WireGuard──► PC ──► Open WebUI :3000 ──► Ollama 127.0.0.1:11434 ──► RX 9070 XT
```

### Model choice

My RX 9070 XT has 16 GB of VRAM, which decides what fits:

| Size | Examples | On my card |
|---|---|---|
| 3–8B | Llama 3.1 8B, Qwen 2.5 7B | Very fast |
| 12–14B | **Qwen 2.5 14B**, Phi-4 | Sweet spot (what I use) |
| 20–32B | Qwen 2.5 32B | Only heavily compressed, slower |
| 70B+ | Llama 3.3 70B | Doesn't fit |

### Files

- [`open-webui/compose.yaml`](open-webui/compose.yaml): the Open WebUI container
- [`open-webui/.env.example`](open-webui/.env.example): secret key for login sessions (real `.env` not committed)

### Setup

```bash
# 1. Ollama with AMD GPU support, started on boot
sudo pacman -S ollama-rocm
sudo systemctl enable --now ollama

# 2. Download a model
ollama pull qwen2.5:14b

# 3. Open WebUI
cd open-webui
echo "WEBUI_SECRET_KEY=$(head -c 32 /dev/urandom | base64)" > .env
docker compose up -d

# 4. Firewall: home network + VPN only
sudo ufw allow from 192.168.1.0/24 to any port 3000 proto tcp comment 'Open WebUI - home'
sudo ufw allow from 10.8.0.0/24   to any port 3000 proto tcp comment 'Open WebUI - VPN'
```

Then open `http://<pc-ip>:3000` and create the admin account **right away** (the first account becomes admin). I did this before opening the firewall, so no other device could claim it first.

### Testing

Ollama's log confirmed it found the GPU:

```
library=ROCm compute=gfx1201 description="AMD Radeon RX 9070 XT" total="15.9 GiB"
```

`ollama ps` showed the model running **100% on GPU**, generating about **59 tokens per second** (roughly 8× faster than running on the CPU alone). Finally, with my phone on cellular and the VPN on, I opened Open WebUI at the PC's LAN address and chatted with the model.

### Problems I hit and how I fixed them

**Ollama installed but wasn't running.** I ran the install and the service start in one line (`pacman -S ... && systemctl enable --now ollama`), but only the install happened. `systemctl status ollama` showed `inactive (dead)` and `disabled`. **Fix:** ran `sudo systemctl enable --now ollama` on its own, then checked the log for the GPU line.

**Port conflict.** Open WebUI defaults to port 8080, which Pi-hole's dashboard already uses. **Fix:** set `PORT: 3000`.

**Reaching Ollama from a container.** Ollama only listens on `127.0.0.1`, which inside a normal Docker container means the container itself, not the PC. Instead of exposing Ollama to the network, I gave Open WebUI host networking so `127.0.0.1` means the PC.

**The iPhone app said "server not supported."** Conduit supported Open WebUI up to 0.13.4, and I was running 0.13.5. I pinned the image to `v0.13.4`, but the older version crashed with `Can't locate revision identified by '5e7a2c9d4b13'`: 0.13.5 had already upgraded the database format, and 0.13.4 couldn't read it. **Fix:** backed up the data folder, started 0.13.4 with a fresh database, and recreated my account. **Lesson:** downgrading software is often harder than upgrading, because data formats only move forward. Back up before changing versions, and pin versions on purpose.

---

## What I learned

- How DNS resolution works, and how DNS-level ad blocking works
- Docker networking: bridge networks, published ports, and how a container can look healthy while broken
- Public vs. private IPs, NAT, port forwarding and CGNAT
- Public-key cryptography in practice (WireGuard key pairs)
- Linux firewalling with UFW, including how it interacts with Docker
- systemd services and timers
- Running AI models locally: what model size means, VRAM limits, and GPU compute with ROCm
- Docker host networking vs. bridge networking, and keeping a backend service on localhost only

## Next steps

- [ ] Auto-recover Pi-hole at boot if its network fails to attach
- [ ] Point the router's DNS at Pi-hole so every device uses it automatically
- [ ] Use the local AI to read Pi-hole and firewall logs and explain threats (ties into Phase 6)
- [ ] Get dedicated always-on hardware for the router/firewall phases

## Glossary

| Term | What it means |
|---|---|
| **IP address** | A device's number on a network, like a street address. `192.168.1.x` addresses are private (inside my home); my router has one public address for the internet. |
| **DNS** | The internet's phone book: turns names like `google.com` into IP addresses. |
| **Pi-hole** | A DNS server that refuses to look up ads, trackers and malicious sites. |
| **Unbound** | A DNS resolver; in my setup it encrypts the lookups Pi-hole allows. |
| **DNS-over-TLS** | Sending DNS lookups encrypted, so the internet provider can't read them. |
| **Blocklist** | A list of domain names Pi-hole should block. |
| **Docker / container** | A way to run a program in its own sealed box with everything it needs, so it doesn't interfere with the rest of the computer. |
| **Port** | A numbered door on a computer. Each service listens on its own port (DNS = 53, Pi-hole dashboard = 8080, AI chat = 3000, VPN = 51820). |
| **Firewall (UFW)** | Decides which doors are open, and to whom. |
| **Router / NAT** | The box that connects my home to the internet. NAT lets all my devices share one public address. |
| **Port forwarding** | A router rule that sends incoming traffic on one port to a specific device inside. |
| **CGNAT** | When an internet provider makes many customers share one public address; it breaks port forwarding. I checked: I don't have it. |
| **VPN** | An encrypted tunnel between two devices over the internet. |
| **WireGuard** | The VPN software I use: fast, simple, and built on modern encryption. |
| **Public / private key** | A matched pair: the private key stays secret on the device, the public key is shared so others can recognize it. |
| **Dynamic DNS (DuckDNS)** | A permanent name that follows my home's public address when it changes. |
| **systemd service / timer** | Linux's way of running programs at boot or on a schedule. |
| **AI model** | The file containing an AI's learned knowledge. |
| **Parameters (e.g. 14B)** | The number of learned settings in a model. More = smarter but bigger. |
| **VRAM** | Memory on the graphics card. The model has to fit in it to run fast. |
| **ROCm** | AMD's software that lets programs use the graphics card for AI and math, not just games. |
| **Ollama** | Downloads and runs AI models. |
| **Open WebUI** | A ChatGPT-style website for the models Ollama runs. |
