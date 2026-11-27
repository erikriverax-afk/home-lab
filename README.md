# Home Lab

I'm building a secure home network from scratch, with ad blocking, private DNS, a firewall and remote VPN access, so I can learn networking hands-on and protect every device in my home.

This repo documents each phase: what I built, how it works, the problems I ran into, and how I fixed them.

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

### Problems I hit and how I fixed them

**Port 53 was already taken.** `systemd-resolved` already listens on port 53 (on `127.0.0.53` and Docker's bridge `172.17.0.1`), so Pi-hole couldn't bind to all addresses. **Fix:** bind Pi-hole's DNS only to the PC's LAN address (`192.168.1.174:53`).

**Pi-hole was "healthy" but not working.** After a reboot the dashboard was unreachable, even though `docker ps` said the container was running and healthy. `docker inspect` showed the container had **no network IP and no published ports**, and the Docker log showed that only Unbound had joined the network at boot. `docker restart` kept the broken state. **Fix:** recreate the container:

```bash
docker compose up -d --force-recreate pihole
```

**Lesson:** "healthy" only means the container passed its own internal check. Always test from outside too (open the page, run a DNS query against the LAN IP).

**Safari couldn't open the dashboard.** On my iPad, Safari auto-upgraded the address to `https://`, but the dashboard on port 8080 only serves plain HTTP, so I got *"couldn't establish a secure connection."* **Fix:** type the full `http://` address and don't tap the autocomplete suggestion.

---

## Phase 2: Remote access (WireGuard VPN)

**Goal:** connect to my home network securely from anywhere, and get Pi-hole ad blocking on my phone even on cellular or public Wi-Fi.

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

### Security notes

- Only **one** port is open to the internet (UDP 51820). The Pi-hole admin page is **not** exposed. I reach it through the VPN.
- Private keys, passwords and tokens are kept out of this repo (see [`.gitignore`](.gitignore)).

---

## Phase 3: Self-hosted AI server (Ollama + Open WebUI)

**Goal:** run my own private ChatGPT-style AI on my graphics card, with no subscription and no data leaving my house, and use it from my phone anywhere through the VPN.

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
