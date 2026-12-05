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
| Away from home | Over Tailscale (see below): `http://192.168.28.25:8123` works once the subnet route is approved. Never exposed publicly. |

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

- Image: `ghcr.io/home-assistant/home-assistant`, pinned to a version and bumped by Dependabot PRs
- `network_mode: host` — required for local device discovery (mDNS/zeroconf,
  SSDP, DHCP). It also keeps the container off `tunnel_net`, so the
  `cloudflared` containers have no route to it. That is the main safeguard
  against accidentally re-exposing it.
- `privileged: true` + `/run/dbus` — lets HA talk to Bluetooth and USB dongles
  (Zigbee/Z-Wave) plugged into the Pi.
- Config lives in `homeassistant/config/`, bind-mounted to `/config`.

### What is and isn't in git

Only `homeassistant/config/configuration.yaml`, `packages/` and `dashboards/`
are versioned. The "Home Lab" sidebar dashboard is `dashboards/home-lab.yaml`:
edit it here and push, not in the UI. Everything else HA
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
| Home Assistant | 8123 | LAN + Tailscale |
| Uptime Kuma | 3001 | LAN + Tailscale |
| n8n | 5678 | LAN + Tailscale |
| Pi-hole (DNS / admin) | 53 / 8081 | LAN + Tailscale |
| Node-RED | 1880 | LAN + Tailscale |
| nginx-web (my-home-clock) | 8080 | LAN + Cloudflare tunnel (homeclock.infanina.com) |

### First-time setup for the newer services

These are one-off steps on the Pi after the first deploy. Their state lives in
named volumes, so deploys never undo them.

**Pi-hole**: set the admin password, then point the router's DHCP DNS at
`192.168.28.25`. If the Pi is down, DNS for the whole house is down.
```
docker exec -it pihole pihole setpassword
```

**Node-RED**: login is user `admin`. `adminAuth` in `/data/settings.js`
(inside the `node_red_data` volume, not in git) reads the bcrypt hash from
`/data/.admin-password-hash`; without that file Node-RED will not start. To
change the password, rewrite the file and restart. No prompt is shown (it goes
into the file), so type the password and press Enter. Then keep only the hash
line:
```
docker exec -it node-red sh -c "node-red admin hash-pw > /data/.admin-password-hash"
docker exec node-red sh -c 'grep -oE "[$]2[aby][$][^ ]+" /data/.admin-password-hash > /tmp/h && cat /tmp/h > /data/.admin-password-hash && rm /tmp/h'
docker restart node-red
```

**Tailscale**: logs in with the `TS_AUTHKEY` repository secret, an auth key
from the Tailscale admin console (Settings → Keys). The key is only used while
the node is logged out; after that the login lives in the `tailscale_state`
volume, so the key can expire. Once `home-lab` appears in the Machines list,
approve its `192.168.28.0/24` subnet route and turn off key expiry for it.
```
docker exec tailscale tailscale status
```

**Uptime Kuma**: forgot the login? Reset it (interactive):
```
docker exec -it uptime-kuma npm run reset-password
```

- [x] Home Assistant (LAN only)
- [x] Business Page
- [x] UpTime Monitoring
- [x] Nginx React
- [x] Github Workflow
- [x] N8N
- [x] Pi-hole
- [x] Node-RED
- [x] Tailscale
### Todo
- [ ] Blue/Green Deployment
- [ ] SEO
- [ ] Analytics
- [ ] OG Implementation
- [ ] Social Media Handle
- [ ] Hardening
- [ ] CSP Check