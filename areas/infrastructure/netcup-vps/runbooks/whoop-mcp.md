---
title: "WHOOP connector for claude.ai: whoopmcp, thebriangao/totem, Cloudflare Tunnel"
type: runbook
provenance: inferred
device: netcup-vps
stale: false
last_verified:
commit: pending
created: 2026-12-14
updated: 2026-12-14
tags: [runbook, mcp, claude-ai, cloudflare, containment, credentials]
---

# WHOOP connector: `whoopmcp`, thebriangao/totem

> [!NOTE] Summary
> **Not built yet.** Scripted 2026-12-14; Luis has to run the two root scripts. Once built,
> claude.ai reads and writes Luis's WHOOP account through
> `https://mcp-whoop.neurogenesis.dev/mcp`. The server is the unofficial
> [thebriangao/totem](https://github.com/thebriangao/totem), which calls the private API of
> the WHOOP app. Purpose and usage: [[whoop-voice-journal]].
> **Kill switch:** `sudo systemctl stop whoop-mcp`.

Provenance: everything about the installed service is `inferred` from the bundle's scripts
until the first run. What was `measured` on 2026-12-14, from a `dev` session in a scratch
folder: the source at the pinned commit was read; with the bind patch it builds under Node
24.24.0 and starts with `node dist/server.js`; it listened on `127.0.0.1` only; `/health`
answered `ok`; the OAuth metadata named the tunnel hostname as issuer; `/mcp` without a token
answered 401.

## Layout (as scripted)

| Piece | Where | Notes |
|---|---|---|
| Principal | `whoopmcp` | System user, `nologin`, home `/home/whoopmcp` (750), no sudo |
| Code | `/home/whoopmcp/totem` | Upstream at commit `ef9b0502` (2026-11-23, v2.0.0 plus one merge), MIT, with **one local patch**: `src/server-http.ts` binds `127.0.0.1` where upstream binds `0.0.0.0`. `setup.sh` applies it and stops if the line has moved. Built with `npm ci --ignore-scripts`, `npx tsc`, dev dependencies pruned |
| Runtime | `/home/whoopmcp/node` | Node 24.24.0 from nodejs.org, checksum pinned in `setup.sh`. totem needs 24+; the system Node is 22 |
| MCP server | `whoop-mcp.service` | `127.0.0.1:8440`, Streamable HTTP. One process: OAuth 2.1 with DCR and PKCE is built in, so there is no separate auth unit. 41 tools, 17 of which change data. Outbound HTTPS to `api.prod.whoop.com` (read from the source; the CLI, not the server, also calls GitHub and opens a browser) |
| Secrets | `/home/whoopmcp/.config/totem/` (700, files 600) | `env`: `MCP_AUTH_TOKEN` (server key: static bearer, JWT signing secret, and the gate on `POST /admin/tokens`, which replaces the WHOOP login) and `AUTH_PASSWORD` (connector sign-in). `tokens.json` plus its `.lock`: the WHOOP session, rewritten on every refresh. No WHOOP password is stored |
| Public route | [[cloudflare-tunnel-mcp]] | `mcp-whoop.neurogenesis.dev` → `127.0.0.1:8440` |
| Passwords | KeePass | Connector password (32 random characters, shown once by the script). Entry title not recorded yet |
| Bundle | `/home/dev/code/whoop-mcp-deploy/` | `setup.sh`, `whoop-mcp.service`, `README.md`. Uses `tunnel.sh` from the Cronometer bundle |

The unit copies [[cronometer-mcp]]'s hardening: `OnFailure=ntfy-alert@%n.service`,
`UMask=0077`, `ProtectSystem=strict`, `ProtectHome=tmpfs` with only the code, Node and config
folders bound back, an empty `CapabilityBoundingSet`, and `/srv/vault`, `/srv/vaults`,
`/var/lib/vault-git`, `/etc/credstore` and `/root` inaccessible.

Unlike the Cronometer server, `/mcp` and `/admin/tokens` ask for a token on loopback too, and
the sign-in page throttles failed attempts (15 minutes), both read from the source. `/health`
and `/connect` answer without a token.

## Build

```bash
sudo bash /home/dev/code/whoop-mcp-deploy/setup.sh
sudo bash /home/dev/code/cronometer-mcp-deploy/tunnel.sh mcp-whoop 8440
```

Then the WHOOP login, from a computer with a browser:
`npx @thebriangao/totem auth --url https://mcp-whoop.neurogenesis.dev`. It asks for the
server key. The bundle's README has the cookie-paste fallback and the connector steps.

## Acceptance (to run)

| # | Check | Result |
|---|---|---|
| 1 | `systemctl is-active whoop-mcp`, `curl http://127.0.0.1:8440/health` | |
| 2 | `ss -ltn 'sport = :8440'` shows loopback only | |
| 3 | Public metadata names the tunnel hostname as issuer | |
| 4 | Public `/mcp` without a token answers 401 | |
| 5 | Static key: `tools/list`, read today's journal | |
| 6 | Static key: log one behaviour, see it in the WHOOP app, unset it | |
| 7 | claude.ai (Luis): sign in, log a journal entry | |
| 8 | A day later: reads still work, no 401 in the journal (token refresh) | |

## Open items

- [ ] Run the build and fill in Acceptance; then set `provenance: measured` and
  `last_verified`.
- [ ] Whether the uid-keyed egress rules let a new system user reach `api.prod.whoop.com` and
  `nodejs.org`/`github.com` during setup is not checked. `cronomcp` got out, so probably yes.
- [ ] No alive check, no memory slice, no egress fence for `whoopmcp`.
- [ ] Record the KeePass entry title here.
- [ ] Move the unit and `setup.sh` into infra-tools (ADR-0040 §4), with the Cronometer bundle.

## Care

- **Updating:** review `git diff ef9b0502..<new>` in a scratch clone, especially the bind
  line in `src/server-http.ts`, `src/server-admin.ts` and `src/whoop/`; change `COMMIT` in
  `setup.sh`; re-run it. Secrets and the WHOOP login are kept unless run with
  `--reset-secrets`, which replaces the server key and connector password only.
- **When it stops working:** the server depends on WHOOP's private API. WHOOP changed its
  login in October 2026 and every unofficial client failed until totem 2.0.0 (upstream issue
  #38). Look at `journalctl -u whoop-mcp`, then upstream's issues. A lost session needs
  `totem auth --url` again.
- **One holder per login:** WHOOP replaces the refresh token on every refresh. Do not run a
  second totem against a copy of `tokens.json`.
- **Revoke every client:** `setup.sh --reset-secrets` changes the signing key, which signs
  every app out; the connector then signs in again with the new password.
- **Account risk:** using the private API is against WHOOP's terms, which allow action
  against the account. No ban report was found on 2026-12-14. The session is created in a
  home browser and used from a datacentre address, which is the likeliest thing to draw a
  forced logout. Accepted for personal use (Luis, 2026-12-14).

## Related

- [[whoop-voice-journal]] — the project card
- [[cloudflare-tunnel-mcp]] — the public route
- [[cronometer-mcp]] — the sibling connector and the model for the unit
