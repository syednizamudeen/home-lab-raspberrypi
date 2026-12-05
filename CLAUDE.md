# home-lab

Docker Compose stack on a Raspberry Pi 4. There is no staging: a push to `main`
triggers the self-hosted runner in `.github/workflows/deploy-rpi.yml`, which
rsyncs the repo to `/home/pi/home-lab` and runs `docker compose up -d`. Treat
every change to `docker-compose.yml` or the workflow as a production change.

## The rsync --delete hazard

The deploy step is `rsync -av --delete <repo>/ /home/pi/home-lab/`. Any runtime
state a container writes into a bind-mounted directory is deleted on the next
push unless it is listed in the rsync `--exclude` list. Gitignoring a file is
*not* enough — it makes the file absent from the source, which is exactly what
makes `--delete` remove it on the Pi.

So: when adding a service with a bind mount that the container writes to, either
use a named volume (preferred — `n8n_data`, `uptime-kuma-data` do this) or
protect the directory in **both** `.gitignore` and the workflow's rsync rules.

Home Assistant is the one bind-mounted stateful service. Both protections are
allowlists, deliberately — enumerate what is versioned, exclude the rest:

```
--include 'homeassistant/config/configuration.yaml'   # rsync, include first
--exclude 'homeassistant/config/**'
```

Do not convert these back to a list of individual excludes. That was the first
attempt and it leaked: `media/`, `image/`, `.cache/`, and `known_devices.yaml`
are written by a mature instance, matched nothing, and were deleted. A denylist
has to predict every file HA will ever write; the allowlist does not.

## Exposure model

`tunnel_net` is the bridge network, and the `cloudflared-*` containers on it are
what put a service on the public internet. Being on `tunnel_net` is not by
itself public — a service is public only if a `cloudflared` container is
configured to route to it.

Home Assistant is deliberately outside this: `network_mode: host` means it is
not on `tunnel_net` at all, so no tunnel can reach it. That is intentional and
load-bearing. It was publicly exposed via Cloudflare in an earlier iteration
(`e5b35a5`, `002affd` removed that); do not reintroduce a
`cloudflared-homeassistant` service or a `trusted_proxies` block without the
owner asking for it.

Remote access is through Tailscale instead: the `tailscale` container is a
subnet router for `192.168.28.0/24`, so devices on the owner's private tailnet
reach LAN services (HA included). That is not public exposure. Pi-hole and
Node-RED are on the default network, never `tunnel_net`; Node-RED runs code, so
never route a tunnel to it.

## Image versions

Every image is pinned to an exact tag, and Dependabot opens PRs to bump them.
Don't go back to `:latest`/`:stable`: `docker compose up -d` never re-pulls a
tag it already has, which left every service ~10 months stale in 2026.

## Secrets

`.env` is not committed. The workflow regenerates it on the Pi from GitHub
Actions secrets on every deploy — so a variable that isn't written there does
not exist at runtime, no matter what `.env.example` says. Adding a new env var
means editing the `echo ... >> .env` block in the workflow *and* adding the
repository secret. Home Assistant needs no secrets; its credentials live in
`homeassistant/config/.storage/` on the Pi only.

## Home Assistant config

Three things are versioned: `homeassistant/config/configuration.yaml`,
`homeassistant/config/packages/` (hand-authored config, merged via
`packages: !include_dir_named packages`), and `homeassistant/config/dashboards/`
(YAML-mode dashboards declared under `lovelace: dashboards:`). All are allowlisted in the rsync, so
`--delete` *does* apply inside `packages/` — removing a file from the repo
removes it from the Pi, which is the intent. Adding another versioned path means
editing the negation in `.gitignore` **and** the `--include` rules together;
a directory needs two rules (`packages/` and `packages/**`), or rsync never
descends into it.

Everything else is runtime state. `automations.yaml`,
`scenes.yaml`, `scripts.yaml`, and `themes/` are authored in the HA UI and are
bootstrapped by a workflow step if missing (`configuration.yaml` `!include`s
them, so HA refuses to start when they're absent). Validate config changes with:

```
docker exec homeassistant python -m homeassistant --config /config --script check_config
```

Note `check_config` **exits 0 even when a script or automation fails to
validate** — it only logs `ERROR ... could not be validated and has been
disabled`. Grep the output; do not trust the exit code.

## IR/RF remotes

The Broadlink RM4 Pro (`192.168.28.7`, `remote.universal_remote`) is the only
IR/RF blaster. Learning scripts live in
`homeassistant/config/packages/ir_remotes.yaml`; run them from the HA UI.

Learned codes are written by HA to
`.storage/broadlink_remote_e816561c7d39_codes` — never into YAML. That file is
gitignored and rsync-protected, so learning commands neither dirties the repo
nor survives a Pi rebuild. It is the only copy; back it up.

There is no Tapo integration, and Tapo hardware cannot learn or send IR from
Home Assistant — there is no core or maintained custom integration that exposes
IR learn/send for it. Bedroom appliances need the RM4 Pro in range, or a second
Broadlink.
