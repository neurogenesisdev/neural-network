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
| WHOOP | [[whoop-voice-journal]] | [[whoop-mcp]] | working since 2026-12-14 |
| Vault (`netcup vaults`) | — | [[mcp-endpoint]] | working since 2026-10-29; on Tailscale Funnel, not the tunnel |

## Other

| Build | Card | Status |
|---|---|---|
| Personal hub | [[personal-hub]] | installed 2026-12-17/18 and in use: chat, habits, tasks, agenda, Calendar, Gmail, Proton, vault, web search, work shifts, morning briefing and evening check-in with notifications, Android app with three widgets, home screen "Today" with weather, news and local events, dictation (mic button, laptop, an address for phone voice keyboards). Current state: `spec.md` in the repo. Open: 45 uncommitted files, voice keyboard on the phone, design pass. Operations: [[hub-service]] |

## Files in this directory (3)

- [[cronometer-voice-logging]] — dictate meals to the Claude app and have them logged in Cronometer
- [[personal-hub]] — phone-first hub: agent chat, habits, tasks, calendar, morning briefing
- [[hub-agent-guide]] — what the hub's agent is told with every message: how to use its tools for me; the agent adds to it
- [[whoop-voice-journal]] — dictate the daily WHOOP journal to the Claude app; agent read and write access to WHOOP
