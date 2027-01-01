# Taskboard

**What:** Small task board for a wall tablet: daily, weekly, monthly and one-off tasks.
**Why:** Recurring chores stay visible in the room instead of buried in a phone app.
**Where:** Container `taskboard` on VM 100 (`docker-host`), host port `8081`. Built from the `Dockerfile` in this folder (Flask + gunicorn, Python 3.12).

---

## Access

| From | URL |
|------|-----|
| Tablet or phone on the home LAN | `http://192.168.100.2:8080` |
| Client with a route to Services | `http://10.10.20.50:8081` |

The tablet has no route to the Services zone, so OPNsense forwards its own port 8080 to `10.10.20.50:8081`. See `infrastructure/opnsense.md`. Host port 8081 is used because Roadmap already has 8080.

- `/` is the display. Tap a task to toggle it. The page refreshes every 30 seconds (`REFRESH_SECONDS`).
- `/admin` adds, edits, resets and deletes tasks.

---

## Deployment

```bash
cd ~/homelab/services/taskboard
docker compose up -d --build   # --build, or code changes won't reach the container
```

Tasks live in `data/tasks.db` (SQLite), which is gitignored and covered by the nightly backup of VM 100.

---

## History

### 2026-11 — Deployed
Moved from host port 8080 to 8081 the same day, because Roadmap was already on 8080.
