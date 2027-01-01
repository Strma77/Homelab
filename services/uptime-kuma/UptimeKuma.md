# Uptime Kuma

**What:** Monitoring + alerting for the homelab.
**Why:** Every compose file has a healthcheck, but nothing acted on them until Kuma. The container daemon just sets a flag and moves on — no human ever sees it unless they run `docker ps`. Kuma polls services, tracks history, and fires Telegram alerts when something fails.
**Where:** Container `uptime-kuma` on the shared `homelab` Docker network, admin UI on `:3001`.
**Status:** Running with 8 monitors. Telegram notifications wired up and verified in June 2026. Break/fix drill documented in `../pihole/Pihole.md`.

---

## Why it exists

Up to this point, healthchecks were the homelab's "second-class signal" — defined in every compose file, recorded by Docker as container state, but never surfaced anywhere a human would notice. The Audiobookshelf container could go unhealthy at 3am and the first time I'd know was when I tried to use it.

Kuma is the consumer for those healthchecks. It polls services on a schedule, tracks uptime history, and pings Telegram when something fails. Closes the "find out from alerts not by noticing" exit checkpoint that Phase 0 listed.

---

## Architecture

Kuma sits on the same `homelab` Docker network as the services it monitors. The monitors use the VM's IP and published ports, so they test the same path a client uses. Kuma also mounts the Docker socket read-only, which the Audiobookshelf monitor uses.

```text
homelab services ──┐
                   │ HTTP / DNS / Ping checks (60s intervals)
                   ▼
              Uptime Kuma
                   │ on failure
                   ▼
              Telegram bot ──▶ phone push notification
```

---

## Deployment

Defined in `docker-compose.yml` next to this doc. Same pattern as everything else by this point — image, container name, single port publish (`3001:3001`), restart policy, the `homelab` network declared as external, one named volume on `/app/data`, plus the Docker socket mounted read-only.

The only new-ish detail: Kuma's image ships with its own healthcheck script (`node /app/extra/healthcheck.js`). No need to write one or hunt for tooling — use the upstream one.

---

## Monitor design

As configured on 2027-01-01:

| Monitor | Type | Target | What a green light means |
|---------|------|--------|--------------------------|
| Proxmox | HTTP(s) | `https://192.168.100.10:8006` | Host is up and its web UI answers |
| Pi-hole DNS Resolution | TCP port | `10.10.20.53` | A port answers. It does not resolve a name |
| Pi-hole Web | HTTP(s) | `http://10.10.20.53/admin` | Pi-hole web UI is alive |
| NPM | HTTP(s) | `http://10.10.20.50:81` | NPM admin UI is alive |
| Homarr | HTTP(s) | `http://10.10.20.50:7575` | Dashboard answers |
| Roadmap | HTTP(s) | `http://10.10.20.50:8080` | Page is served |
| Audiobookshelf | Docker container | `audiobookshelf` | Docker reports the container healthy. It does not test access from outside |
| Uptime Kuma | HTTP(s) | `http://10.10.20.50:3001` | Kuma can reach itself |

If every service on `10.10.20.50` goes red at once, suspect the VM or Docker, not the services.

---

## Notifications (Telegram)

Telegram is the alert channel. Setup outline:

1. Talk to `@BotFather` on Telegram, `/newbot`, get a bot token.
2. Send the bot any message (it can't message you until you've messaged it once — anti-spam thing).
3. Fetch your chat ID from `https://api.telegram.org/bot<TOKEN>/getUpdates`.
4. In Kuma → Settings → Notifications → add a Telegram notification with the token and chat ID.
5. Test before saving — should land on the phone within ~5 seconds.
6. Toggle "Apply on all existing monitors" so new monitors auto-use it.

The bot token is effectively the bot's password. Don't paste it in chat, screenshots, or the repo. If leaked, rotate via `/revoke` in BotFather.

---

## Backups

The `uptime-kuma_data` volume is inside VM 100, which is backed up nightly as a whole. It contains the SQLite DB with monitor configs, history, notification settings, and the admin account. Losing it means rebuilding every monitor and notification by hand.

See `scripts/backups.md` for the jobs + retention details.

---

## Verifying it works

```bash
# Container healthy
docker ps | grep uptime-kuma

# Admin UI reachable
curl -I http://10.10.20.50:3001

# On the homelab network with the services it monitors
docker network inspect homelab --format '{{range .Containers}}{{.Name}} {{end}}'
# expect to include: uptime-kuma + the services being monitored
```

The real validation is the break/fix drill: `pct stop 101` on the pve host, watch the Pi-hole monitors flip red, get the Telegram notification, then `pct start 101`. It was last run in 2026-06, when Pi-hole was still a Docker container, and the timing and alert pattern are documented in `services/pihole/Pihole.md`.

---

## Known limitations

- **Single monitoring point.** If Kuma dies, monitoring dies — nothing watches the watcher. It also runs on the VM it monitors, so if docker-host or the Beelink goes down, no alert is sent.
- **Not monitored:** Taskboard, RepCount, OPNsense, and internet access itself.
- **DNS isn't really tested.** The "Pi-hole DNS Resolution" monitor only checks that a TCP port answers.
- **Audiobookshelf reachability isn't tested.** Its monitor reads the container's own health flag.
- **One notification channel.** Telegram only. If Telegram is down or my phone is dead, alerts are silent. Email or ntfy could be a second channel.
- **No status page exposed.** Could publish a public status page later as portfolio polish, not urgent.
- **Admin UI on raw `:3001`.** Could be proxied behind NPM as `uptime.home` later. Cosmetic.

---

## History

### Since the Proxmox migration — 8 monitors, rebuilt around the new IPs
Targets moved from container names and `192.168.100.50` to `10.10.20.50`, `10.10.20.53` and the Proxmox host. The Portainer monitor was removed when Portainer was retired. The NPM routing check and the `1.1.1.1` upstream check no longer exist.

### 2026-06 — Initial deployment + 7 monitors + first break/fix drill

Deployed Kuma on the `homelab` network with a single named volume and the upstream healthcheck. Created an admin account, set up the Telegram bot, configured 7 monitors covering each service plus DNS, the host, and an external dependency.

Hit one gotcha on the DNS monitor (resolver field needs a raw IP, not a container name — Kuma's DNS monitor doesn't use Docker DNS to find its resolver). Fixed by switching the resolver from `pihole` to `192.168.100.50`.

Ran the break/fix drill the same day — `docker stop pihole`, watched the two Pi-hole monitors go red within ~60s, Telegram delivered alerts to phone, recovered with `docker start pihole`, monitors flipped back green within ~90s. The other 5 monitors stayed green throughout, correctly isolating the failure scope. Details and screenshots in `services/pihole/Pihole.md`.
