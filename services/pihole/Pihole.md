# Pi-hole

**What:** Network-wide DNS resolver + ad/tracker blocking for the whole house.
**Why:** Filter ads/trackers at the DNS layer for every client, no per-device config.
**Where:** **CT 101** — an LXC container (not Docker anymore), `10.10.20.53` on vmbr1 (Services zone). Web UI `http://10.10.20.53/admin`.

> **Migration note:** Pi-hole used to be a Docker container on the flat `192.168.100.0/24` network. In Phase 1 it moved to a dedicated **LXC container (CT 101)** at `10.10.20.53` so DNS is always-on and independent of the Docker VM. Any doc or command referencing `docker stop pihole` is pre-migration — the current equivalent is `pct stop 101` / `pct start 101` on the Proxmox host.

---

## Specs (CT 101)

| Setting | Value |
|---------|-------|
| Type | LXC |
| OS | Ubuntu 24.04 |
| CPU / RAM / Disk | 1 core / 512 MB / 8 GB |
| Network | vmbr1 (Services), `10.10.20.53/24`, gateway `10.10.20.1` |
| Web UI | `http://10.10.20.53/admin` |
| Boot order | 2 (after OPNsense, before Docker VM) |

Backed up nightly as part of the PVE `vzdump` job (VMID 101). See `scripts/backups.md`.

---

## DNS chain

```
devices -> ISP router (192.168.100.1) -> OPNsense (192.168.100.2, Unbound) -> Pi-hole (10.10.20.53) -> Cloudflare (1.1.1.1)
```

OPNsense's Unbound is the resolver clients talk to; Unbound forwards to Pi-hole; Pi-hole filters and forwards upstream to Cloudflare. Router DHCP pushes OPNsense (`.2`) as client DNS.

---

## Known issue — ad-blocking leaks (open)

Ads still appear on some clients (notably phone over wifi) despite Pi-hole running. Two separate causes, don't conflate them:

1. **DNS-blocking ceiling (expected).** Pi-hole sinkholes ad *domains*. It cannot block first-party ads or ads served from the same domain/CDN as the content. `canyoublockit.com` passing the *simple* test but failing the *extreme* test is the **normal, healthy** result — the extreme test is built to defeat DNS-only blocking. Killing those needs uBlock Origin at the browser layer, not a Pi-hole change.
2. **IPv6 DNS bypass (confirmed 2027-01-01, not fixed).** The router hands out OPNsense (`192.168.100.2`) as IPv4 DNS, but also itself (`fe80::1`) as IPv6 DNS. Lookups sent there never reach Pi-hole. Proof, from the desktop:

```bash
dig +short ad.doubleclick.net @192.168.100.2       # empty: blocked
dig +short ad.doubleclick.net @fe80::1%enp42s0     # real IP: not blocked
```

**Planned fix, in this order:**

1. Give Unbound a fallback for when Pi-hole is down (`forward-first: yes`), and prove it with `pct stop 101`.
2. Stop the router from handing out its IPv6 DNS.

The order matters. Today the IPv6 DNS is also an accidental backup: removing it first would make Pi-hole a hard dependency for every client.

---

## Single point of failure

Pi-hole is one LXC. If it's down and Unbound has no fallback, every lookup sent to OPNsense fails, for the **whole house** and not just the lab. Clients that use the router's IPv6 DNS may keep working. The `forward-first` fix above is what stops a Pi-hole reboot from taking the house offline. HA (second Pi-hole + keepalived VIP) is a later-phase option, not built yet.

---

## Break/fix drill (2026-06, Docker era)

Ran while Pi-hole was still a Docker container: `docker stop pihole`, watched the two Pi-hole Uptime Kuma monitors go red within ~60s, received the Telegram alert, recovered with `docker start pihole`, monitors back green within ~90s. The other monitors stayed green, correctly isolating the failure scope. Screenshots in `services/uptime-kuma/screenshots/`.

To re-run the drill on the current LXC setup: `pct stop 101` / `pct start 101` on the pve host instead of the docker commands.

---

## Verifying it works

```bash
# from the pve host
pct status 101
# resolve through Pi-hole directly
dig @10.10.20.53 example.com +short
# admin UI
curl -I http://10.10.20.53/admin
```
