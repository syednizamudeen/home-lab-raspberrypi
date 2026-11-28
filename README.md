# home-lab-raspberrypi

Docker services running on a Raspberry Pi 4, deployed automatically by a
self-hosted GitHub Actions runner on every push to `main`.

## Home Assistant

Runs at **http://192.168.28.25:8123** — reachable from the home network only.
There is intentionally no Cloudflare tunnel and no port forward for it, unlike
the earlier setup that exposed it publicly.

### Access

| From | How |
| --- | --- |
| Browser (any device on the LAN) | http://192.168.28.25:8123 |
| Companion app (iOS / Android) | Add server manually → `http://192.168.28.25:8123` |
| Away from home | Not available by design. Use a VPN into the LAN (e.g. WireGuard on the router) if you need it. |

The first time it starts, open the URL and complete onboarding to create the
owner account. That account lives in `homeassistant/config/.storage/`, which is
gitignored and never overwritten by a deploy — so onboarding happens once.

### Credentials

There is nothing to configure before first start — no env var, no `.env` entry,
no GitHub Actions secret. Home Assistant has no default login.

On the first visit to http://192.168.28.25:8123 it shows an onboarding screen
where **you create the owner username and password**. That account is stored in
`homeassistant/config/.storage/auth` on the Pi, which is gitignored and
protected from the deploy rsync, so it survives every redeployment and you only
onboard once.

A **long-lived access token** is only needed if something else calls HA's API —
n8n, Uptime Kuma, a script. Create one at your profile → Security → Long-lived
access tokens. It's shown once. Put it in the calling service's config, never in
this repo.

### How it's wired

- Image: `ghcr.io/home-assistant/home-assistant:stable`
- `network_mode: host` — required for local device discovery (mDNS/zeroconf,
  SSDP, DHCP). It also keeps the container off `tunnel_net`, so the
  `cloudflared` containers have no route to it. That is the main safeguard
  against accidentally re-exposing it.
- `privileged: true` + `/run/dbus` — lets HA talk to Bluetooth and USB dongles
  (Zigbee/Z-Wave) plugged into the Pi.
- Config lives in `homeassistant/config/`, bind-mounted to `/config`.

### What is and isn't in git

Only `homeassistant/config/configuration.yaml` is versioned. Everything else HA
writes — the database, `.storage/` credentials, UI-authored automations, media —
is gitignored **and** excluded from the deploy rsync.

This matters: the deploy runs `rsync --delete`. Without that protection a push
would delete HA's database and log you out of your own instance. Both rules are
allowlists (`--include` configuration.yaml, `--exclude` everything else), so
anything new HA starts writing is protected automatically — you do not need to
maintain a list.

Edit `configuration.yaml` in this repo and push; edit everything else in the HA
UI. A change to `configuration.yaml` needs a restart to apply:

```
docker restart homeassistant
```

### Checking config before restarting

```
docker exec homeassistant python -m homeassistant --config /config --script check_config
```

### Backups

`.storage/` and the database are not in git. Take a backup from
**Settings → System → Backups** in the UI, or copy the directory off the Pi:

```
sudo tar czf ha-backup-$(date +%F).tar.gz -C /home/pi/home-lab homeassistant/config
```

## Commands
### Access Docker Container Shell
```
docker exec -it nginx-web /bin/sh
docker exec -it homeassistant /bin/bash
```
### List Docker Containers
```
docker container ls
```
### Docker Container Log
```
docker compose logs -f nginx-web
docker logs -f uptime-kuma
docker logs -f homeassistant
```
### Docker Start Detached
```
docker compose up -d
```
### Docker Stop
```
docker compose down
```
### Self Hosted GitHub Runner Status
```
cd /home/pi/actions-runner && sudo ./svc.sh status
```
### Services Running
| Service | Port | Reachable from |
| --- | --- | --- |
| Home Assistant | 8123 | LAN only |
| Uptime Kuma | 3001 | LAN only |
| n8n | 5678 | LAN only |
| nginx-web (my-home-clock) | 8080 | LAN + Cloudflare tunnel |

- [x] Home Assistant (LAN only)
- [x] Business Page
- [x] UpTime Monitoring
- [x] Nginx React
- [x] Github Workflow
- [x] N8N
### Todo
- [ ] Blue/Green Deployment
- [ ] SEO
- [ ] Analytics
- [ ] OG Implementation
- [ ] Social Media Handle
- [ ] Hardening
- [ ] CSP Check