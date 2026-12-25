---
title: "Cloudflare Tunnel netcup-mcp: public hostnames for claude.ai connectors"
type: runbook
provenance: measured
device: netcup-vps
stale: false
last_verified: 2026-12-13
commit: pending
created: 2026-12-13
updated: 2026-12-25
tags: [runbook, mcp, claude-ai, cloudflare, ingress, systemd, neurogenesis.dev]
---

# Cloudflare Tunnel `netcup-mcp`: hostnames for claude.ai connectors

> [!NOTE] Summary
> One Cloudflare Tunnel publishes every claude.ai custom connector on this host except the
> vault connector, one subdomain each: `https://mcp-<name>.neurogenesis.dev` → a loopback port.
> Built 2026-12-13 for [[cronometer-mcp]]; [[whoop-mcp]] joined 2026-12-14. Decision:
> [[20261213-cloudflare-tunnel-for-claude-connectors|ADR-0043]] (accepted 2026-12-25). The vault connector stays on Tailscale
> Funnel ([[mcp-endpoint]]). No inbound port was opened; `cloudflared` dials out.
> **Kill switch for all tunnel hostnames:** `sudo systemctl stop cloudflared-mcp`.

Provenance: measured 2026-12-13 from a `dev` session without sudo, unless marked otherwise.
Luis ran the script as root; what only root can read is marked `inferred` from the script.

## Why a tunnel

- claude.ai connects to a custom connector only on **port 443** (Anthropic's help article
  "Get started with custom connectors using remote MCP" gives a `:8443` URL as one that
  fails). Measured the hard way: a Funnel URL on `:10000` answered publicly over IPv4 and
  IPv6, and claude.ai reported "No response from this URL".
- An OAuth front end like rollecode's or obsidian-remote-mcp's serves `/mcp`, `/authorize`,
  `/token`, `/register` and `/.well-known/*` at the origin root, so each connector needs a
  hostname of its own.
- Tailscale Funnel gives a machine one public hostname, and its root paths on 443 belong to
  the vault connector. A second Funnel hostname means a second Tailscale machine.

## Layout

| Piece | Where | Notes |
|---|---|---|
| Package | `cloudflared` 2026.12.0 | From Cloudflare's apt repo: `/etc/apt/sources.list.d/cloudflared.list`, keyring `/usr/share/keyrings/cloudflare-public-v2.gpg`. Not held. A third third-party apt source on this host |
| Principal | `cloudflared`, uid 984 | System user, `nologin`, no home, no groups beyond its own |
| Tunnel | `netcup-mcp` | Locally managed (config file on the host, not the dashboard). Its UUID is in `/etc/cloudflared/config.yml` |
| Config | `/etc/cloudflared/` (`root:cloudflared` 750) | `hosts.map` (one `hostname port` per line, the source), `config.yml` (generated from it), `<UUID>.json` (tunnel credentials, 640). `inferred` from the script: `dev` cannot read the folder |
| Account credential | `/root/.cloudflared/cert.pem` | Written by `cloudflared tunnel login`. It can create tunnels and edit DNS for the zone. Needed only when adding a hostname. `inferred` |
| Service | `cloudflared-mcp.service`, enabled, active | `User=cloudflared`, `cloudflared --no-autoupdate --config /etc/cloudflared/config.yml tunnel run`, `OnFailure=ntfy-alert@%n.service`, `ProtectSystem=strict`, `ProtectHome=yes`, empty `CapabilityBoundingSet`, vault paths and `/etc/credstore` inaccessible. Installed unit is identical to the bundle's |
| DNS | one proxied CNAME per hostname → `<UUID>.cfargotunnel.com` | Created by `cloudflared tunnel route dns`; listed in [[neurogenesis-dev-dns-and-email]] |
| Script | `/home/dev/code/cronometer-mcp-deploy/tunnel.sh` | Not yet in infra-tools (see Open items) |

## Hostnames

| Hostname | Local target | Service | Since |
|---|---|---|---|
| `mcp-cronometer.neurogenesis.dev` | `127.0.0.1:8432` | `cronometer-auth.service` — [[cronometer-mcp]] | 2026-12-13 |
| `mcp-whoop.neurogenesis.dev` | `127.0.0.1:8440` | `whoop-mcp.service` — [[whoop-mcp]] | 2026-12-14 |

Anything else on the tunnel answers `http_status:404` (the catch-all ingress rule, `inferred`).

## Add a connector

```bash
# root. Publishes https://mcp-<name>.neurogenesis.dev -> http://127.0.0.1:<port>
sudo bash /home/dev/code/cronometer-mcp-deploy/tunnel.sh mcp-<name> <port>
```

The script is re-runnable. It adds or replaces the line in `hosts.map`, regenerates
`config.yml`, validates the ingress rules, creates the DNS record and restarts the service.
Then add a row to the table above.

Remove a hostname: delete its line from `/etc/cloudflared/hosts.map`, re-run the script for
any remaining hostname (it regenerates the config), and delete the CNAME in the Cloudflare
dashboard. `inferred`, not yet done once.

## Gotchas

- **Single-label names only** (`mcp-foo`, not `foo.mcp`). Cloudflare's free Universal SSL
  certificate covers `*.neurogenesis.dev` and not a second level. `inferred` from Cloudflare's
  documentation; the two-level form was not tried.
- **In claude.ai, leave OAuth client ID and secret empty** so Claude registers itself (DCR).
  With "Claude's OAuth client" (a client-ID metadata document) rollecode's `/authorize`
  returns 400 and the Connect button does nothing. Measured 2026-12-13.
- Unlike the Funnel name, a tunnel hostname resolves to Cloudflare from this host too, so a
  plain `curl` from here takes the real public route.
- The whole origin is published, not chosen paths: `/` and `/healthz` of the target answer
  200 from outside. Funnel's path mounts on the vault connector are stricter.
- Cloudflare terminates TLS, so it sees connector traffic in clear, including the sign-in
  password and tool results. The vault connector does not go through it.
- Cloudflare's bot protection could block Anthropic's servers. Not seen; if a connector stops
  answering claude.ai while `curl` works, look there first.

## Checks

```bash
systemctl is-active cloudflared-mcp
curl -s -m 10 -o /dev/null -w '%{http_code}\n' -X POST https://mcp-<name>.neurogenesis.dev/mcp   # 401
journalctl -u cloudflared-mcp -n 30      # needs sudo or the adm group
```

## Open items

- [ ] A new hostname answers "no such name" until `tunnel.sh` has created its record, and
  resolvers remember that for up to 30 minutes (the zone's negative-cache time, `measured`
  2026-12-14: the VPS's own resolver still failed `mcp-whoop` after public resolvers had it).
  Do not request `https://mcp-<name>…` before running `tunnel.sh`.

- [ ] No alive check. `mcpread-alive.timer` covers only the vault connector; a tunnel that is
  up but not routing raises no alert.
- [ ] `cloudflared` is not version-held and updates with `unattended-upgrades` only if its
  origin is allowed there (not checked). Tailscale is held for the same kind of exposure.
- [ ] Move `tunnel.sh` and `cloudflared-mcp.service` into infra-tools (ADR-0040 §4).
- [ ] Decide whether `/root/.cloudflared/cert.pem` stays on the host between changes.
- [ ] [[areas/infrastructure/netcup-vps/_index|The device index]] says the only route in is
  the tailnet. Inbound that is still true, but the tunnel is a second public ingress path.
  The index rows were added 2026-12-13; the callout is Luis's to reword.

## Related

- [[20261213-cloudflare-tunnel-for-claude-connectors]] — ADR-0043, accepted 2026-12-25
- [[mcp-endpoint]] — the vault connector on Funnel, and the hardening this lane lacks
- [[cronometer-mcp]] — the first connector on the tunnel
- [[whoop-mcp]] — the second (2026-12-14); its server does its own OAuth, so the hostname
  maps straight to the MCP server's port
- [[projects/coding/_index|projects/coding]] — what the connectors are for
