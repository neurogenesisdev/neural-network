---
type: decision
id: ADR-TBD
status: proposed  # built 2026-12-13 on Luis's go in session; number and acceptance are his
impact: medium
provenance: measured
device: netcup-vps
constrains: [cloudflared, claude-ai-connectors, neurogenesis.dev, tailscale-funnel]
stale: false
created: 2026-12-13T21:30:00Z
updated: 2026-12-13T21:30:00Z
last_verified: 2026-12-13
commit: pending
supersedes:
superseded_by:
tags: [decision, mcp, claude-ai, ingress, cloudflare, funnel]
---

# ADR-TBD — One Cloudflare Tunnel for claude.ai connectors beyond the vault

## Summary

Every claude.ai custom connector on netcup-vps other than the vault connector is published
through one Cloudflare Tunnel, as `mcp-<name>.neurogenesis.dev` on port 443; the vault
connector stays on Tailscale Funnel under ADR-0041.

## Context

The first non-vault connector ([[cronometer-mcp]], 2026-12-13) needed a public HTTPS origin.
Three constraints met:

- claude.ai reaches custom connectors only on port 443 (Anthropic's help article; and
  measured: a Funnel URL on `:10000` was publicly reachable and claude.ai got no response).
- The connector's OAuth front end serves its endpoints at the origin root, so it cannot share
  a hostname with the vault connector, whose Funnel path mounts own those root paths.
- Tailscale Funnel gives one public hostname per machine. Luis expects dozens of connectors
  and does not want a Tailscale machine for each (his statement, 2026-12-13).

## Decision

Run one locally managed Cloudflare Tunnel (`netcup-mcp`, `cloudflared-mcp.service`, user
`cloudflared`) and give each connector a single-label subdomain of neurogenesis.dev that maps
to its loopback port. Do not move the vault connector.

## Alternatives Considered

1. **Funnel on port 8443 or 10000** — claude.ai does not connect to them.
2. **A second userspace `tailscaled` per connector** — works, keeps Cloudflare out, but adds a
   tailnet machine, a key expiry and a unit per connector. Drafted and discarded the same day.
3. **Caddy on the public address with a wildcard record** — no third party in the path, but it
   opens 443 on a host whose inbound policy is tailnet-only (ADR-0029, the panel firewall).
4. **One shared OAuth front end with path routing on the Funnel hostname** — no domain and no
   Cloudflare, but custom auth code to write and keep for every upstream server.
5. **A hosted third-party Cronometer connector** — the Cronometer password would sit on a
   stranger's server. Rejected by Luis.

## Consequences

### Positive

- Adding a connector is one command and no new machine, port or certificate.
- No inbound port is opened; the nftables input policy is unchanged.
- The vault connector's exposure and hardening are untouched.

### Negative

- Cloudflare terminates TLS and sees connector traffic in clear, including sign-in passwords
  and tool results. Acceptable for a food diary; weigh it per connector.
- A second public ingress path and a third third-party apt source on the host.
- `/root/.cloudflared/cert.pem` can edit the zone's DNS, on a host without disk encryption
  (ADR-0021).
- The whole origin is published per hostname, not chosen paths as with Funnel.
- This lane does not yet have the vault connector's loopback fence, limiters or alive check;
  the gaps are listed in [[cloudflare-tunnel-mcp]] and [[cronometer-mcp]].

Amended 2026-12-14: the second connector on the tunnel is [[whoop-mcp]]. It carries health
data (sleep, recovery, heart rate, journal answers) and its sign-in password through
Cloudflare in clear. Luis asked for it to be built on this pattern; the per-connector
weighing named above has not been written down for it.

## Revisit when

A connector would carry data that must not pass through Cloudflare in clear, or claude.ai
starts accepting other ports, or Tailscale offers several Funnel hostnames per machine.
