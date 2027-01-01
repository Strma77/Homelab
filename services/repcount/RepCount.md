# RepCount

**What:** Static file server for the RepCount Android app: the APK and a version file.
**Why:** The app isn't on the Play Store, so the phone needs somewhere to download it from.
**Where:** Container `repcount` (`nginx:alpine`) on VM 100 (`docker-host`), host port `8090`. Reached over Tailscale.

---

## Files

| File | In Git | Purpose |
|------|--------|---------|
| `html/version.json` | Yes | Version code, version name and APK URL |
| `html/repcount.apk` | **No** | The app. About 112 MiB, over GitHub's 100 MiB file limit, so it is gitignored |

A fresh clone has no APK. Copy a build into `html/` by hand, or the download link in `version.json` returns a 404.

---

## Publishing a new version

1. Copy the new APK to `services/repcount/html/repcount.apk` on docker-host.
2. Update `versionCode` and `versionName` in `html/version.json`, then commit.

The folder is mounted read-only and served live, so no restart is needed.

---

## Notes

- Port 8090 is not in the OPNsense `Services_Ports` alias, so the home LAN can't reach it directly. Tailscale is the way in.
- The APK is covered by the nightly backup of VM 100.
