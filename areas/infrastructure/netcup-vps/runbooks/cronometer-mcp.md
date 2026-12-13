---
title: "Cronometer connector for claude.ai: cronomcp, rollecode/cronometer-mcp, Cloudflare Tunnel"
type: runbook
provenance: measured
device: netcup-vps
stale: false
last_verified: 2026-12-13
commit: pending
created: 2026-12-13
updated: 2026-12-13
tags: [runbook, mcp, claude-ai, cloudflare, containment, credentials, nutrition]
---

# Cronometer connector: `cronomcp`, rollecode/cronometer-mcp

> [!NOTE] Summary
> claude.ai reads and writes Luis's Cronometer diary through
> `https://mcp-cronometer.neurogenesis.dev/mcp`. The server is the unofficial
> [rollecode/cronometer-mcp](https://github.com/rollecode/cronometer-mcp), which calls the
> private JSON API of Cronometer's Android app. Built 2026-12-13; Luis logged a recipe serving
> from claude.ai the same day. Purpose and usage: [[cronometer-voice-logging]].
> **Kill switch:** `sudo systemctl stop cronometer-auth cronometer-mcp`.

Provenance: measured 2026-12-13 from a `dev` session without sudo, unless marked otherwise.

## Layout

| Piece | Where | Notes |
|---|---|---|
| Principal | `cronomcp`, uid 985 | System user, `nologin`, home `/home/cronomcp` (750), not in `vault`, no sudo |
| Code | `/home/cronomcp/cronometer-mcp` | Upstream at commit `c2cd6369` (2026-11-22), detached, no local commits. MIT. Python venv in `.venv` (system Python 3.14, extra `totp`), Node deps from `npm ci --omit=dev`. Needs the `python3.14-venv` package |
| MCP server | `cronometer-mcp.service` | `127.0.0.1:8430`, Streamable HTTP, **no login of its own**; the code refuses any non-loopback bind. 41 tools. Outbound HTTPS to `mobile.cronometer.com` only (read from the source) |
| Auth | `cronometer-auth.service` | `127.0.0.1:8432`, OAuth 2.1 with DCR and PKCE, `UPSTREAM=http://127.0.0.1:8430`, `ISSUER=https://mcp-cronometer.neurogenesis.dev`. `Requires=` the MCP unit. `IPAddressDeny=any`, `IPAddressAllow=localhost` |
| Secrets | `/home/cronomcp/.config/cronometer-mcp/` (700, files 600) | `env` (Cronometer email, password, `CRONOMETER_ACCOUNT_TZ`, optional TOTP secret), `password-hash` (`salt:scrypt-64`), `token` (static bearer token), `oauth.db`. `inferred` from the script |
| Session cache | `/home/cronomcp/.cache/cronometer-mcp/session.json` | Reused so the server does not log in to Cronometer on every start. `inferred` |
| Public route | [[cloudflare-tunnel-mcp]] | `mcp-cronometer.neurogenesis.dev` → `127.0.0.1:8432` |
| Passwords | KeePass | The connector sign-in password (32 random characters, shown once by the script) is in KeePass by Luis's statement; entry title not recorded here yet. The Cronometer login is Luis's own |
| Bundle | `/home/dev/code/cronometer-mcp-deploy/` | `setup.sh`, `tunnel.sh`, the three unit files, `README.md`. Installed units are identical to the bundle's |

Both units run `User=cronomcp`, `OnFailure=ntfy-alert@%n.service`, `UMask=0077`,
`ProtectSystem=strict`, `ProtectHome=tmpfs` with only their own paths bound back, an empty
`CapabilityBoundingSet`, and `/srv/vault`, `/srv/vaults`, `/var/lib/vault-git`,
`/etc/credstore` and `/root` inaccessible.

## Connector

claude.ai → Settings → Connectors → Add custom connector, URL
`https://mcp-cronometer.neurogenesis.dev/mcp`. Leave OAuth client ID and secret empty (DCR);
"Claude's OAuth client" does not work with this server. The sign-in page asks for the
connector password. The connector belongs to the account, so the phone app has it too.

Claude Code can use the static token instead:
`claude mcp add --transport http cronometer https://mcp-cronometer.neurogenesis.dev/mcp --header "Authorization: Bearer <token>"`.

## Acceptance (2026-12-13)

| # | Check | Result |
|---|---|---|
| 1 | Units | all three `active` and `enabled` |
| 2 | Public route, `/mcp` without a token | 401 with `WWW-Authenticate: Bearer resource_metadata=…`, answered by Cloudflare |
| 3 | Public metadata | issuer and resource are the tunnel hostname; `S256` only |
| 4 | `/register` (DCR) with claude.ai's callback | client issued |
| 5 | `/authorize` with a URL as `client_id` (CIMD) | 400 |
| 6 | Static token: `tools/list`, `search_foods` | 41 tools; "Bananas, Raw" (NCCDB), 1 medium = 118 g |
| 7 | Static token: `add_food_entry`, `remove_food_entry`, `get_food_log` | entry added to snacks, removed, absent from the day's log. Run over the earlier Funnel `:10000` route, same server |
| 8 | claude.ai (Luis) | signed in with the password; a serving of a custom meal-prep recipe was added to the day's diary |

## Open items

- [ ] **No loopback fence.** As `dev`, `POST http://127.0.0.1:8430/mcp` answers 200 without
  any token: every local principal can read and write the diary, and reach the auth server on
  8432. The vault connector closes the same hole with an nftables rule
  ([[mcp-endpoint]] → Two fences). Proposed, `inferred`, needs Luis:
  `oif lo tcp dport 8430 meta skuid != { root, cronomcp } drop` and
  `oif lo tcp dport 8432 meta skuid != { root, cronomcp, cloudflared } drop`, placed before
  the loopback accept.
- [ ] **The static token was pasted into a Claude Code session on 2026-12-13.** Rotate it:
  `sudo -u cronomcp sh -c 'umask 077; openssl rand -hex 32 > /home/cronomcp/.config/cronometer-mcp/token'`,
  then restart `cronometer-auth` if the old one still works.
- [ ] The sign-in page has no rate limit and no redirect-host allowlist (the vault connector's
  fork carries both). The mitigation today is the 32-character random password.
- [ ] One unused OAuth client named `probe` is in `oauth.db` from acceptance item 4.
- [ ] No alive check, no memory slice, no egress fence for `cronomcp`.
- [ ] Record the KeePass entry title here.
- [ ] Move the units and `setup.sh` into infra-tools (ADR-0040 §4).

## Care

- **Updating:** review `git diff c2cd6369..<new>` in a scratch clone, especially
  `auth-server.js` and `client.py`; change `COMMIT` in `setup.sh`; re-run it. It keeps the
  existing secrets unless run with `--reset-secrets`.
- **When logging stops working:** the server depends on Cronometer's private app API and
  breaks when that changes. Look at `journalctl -u cronometer-mcp`, then upstream's issues.
  HTTP 429 from Cronometer means wait a few minutes.
- **Revoke every client:** stop `cronometer-auth`, move `oauth.db` away, start it again.
  The connector then signs in again.
- Automating a Cronometer account may be against its terms of service. Accepted for personal
  use (Luis, 2026-12-13).

## Related

- [[cronometer-voice-logging]] — the project card
- [[cloudflare-tunnel-mcp]] — the public route
- [[mcp-endpoint]] — the vault connector, the model for the units
