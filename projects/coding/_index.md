---
type: index
status: active
created: 2026-12-13
tags: [index, projects, coding]
---

# coding — index

Things I build for myself that run as code: connectors for Claude, automations, small tools.
One project card per build. A card owns purpose and links; a repo's `STATUS.md` owns execution
status, and how a service runs on a machine belongs in
[[areas/infrastructure/_index|infrastructure]]. Client work is in `areas/freelance`.

## Claude connectors

Custom connectors that give claude.ai (web, desktop and phone) access to a service. Each one
is an MCP server on netcup-vps with a hostname of its own on the shared tunnel:
[[cloudflare-tunnel-mcp]] has the list of hostnames and the one command that adds the next.

| Connector | Card | Runs as | Status |
|---|---|---|---|
| Cronometer | [[cronometer-voice-logging]] | [[cronometer-mcp]] | working since 2026-12-13 |
| Vault (`netcup vaults`) | — | [[mcp-endpoint]] | working since 2026-10-29; on Tailscale Funnel, not the tunnel |

## Other

Nothing yet.

## Files in this directory (1)

- [[cronometer-voice-logging]] — dictate meals to the Claude app and have them logged in Cronometer
