---
type: project
status: active
created: 2026-12-15T00:00:00Z
updated: 2026-12-15T00:00:00Z
area: "[[areas/self/habits-list|self]]"
due:
tags: [project, coding, mcp, claude-ai]
---

# Personal hub

> [!NOTE] Summary
> A private, phone-first hub: an agent chat by dictation or text, with my habits, tasks and
> calendar on one screen and a morning briefing. Proof of concept planned 2026-12-14; nothing
> is built yet. This card owns purpose and links; the spec is `spec.md` in the repo.

## Goal

One place on the phone where I talk to an agent that reads and writes the vault, Cronometer,
WHOOP and my calendar, and where I tick habits and tasks. The core only: chat, habits, tasks,
calendar, briefing. Other features are added when I miss them in use.

## Decisions (luis, 2026-12-14 and 2026-12-15)

- Brain: Claude, through an agent of the hub's own on an API key; all tools stay behind MCP
  so the model can be replaced.
- Data: a database on netcup-vps is the home of habit definitions, check-ins, tasks and the
  agent's action log. The vault keeps prose and receives generated summaries. The registry in
  [[habits-list]] moves into the database.
- Address: `hub.neurogenesis.dev`, resolving to the VPS's Tailscale address, so only my
  devices reach it. The connector endpoint is the only public part.
- Android: a thin app around the web screens with a widget for Niagara. The mic button
  records in one tap; the text field stays usable with Wispr Flow.
- Authority: Cronometer, WHOOP, habits, tasks and my own calendar events are done and
  reported. Deleting, and events with other people, need my tap. Mail is out of scope.
- The habit and task blocks on [[home]] retire once the hub is in daily use.
- Budget: Claude Max 5x; its API credit (99.99 USD claimed 2026-12-15 on the existing Console
  organisation; whether it renews monthly is not yet seen) plus 50–100 USD of my own to start.

## Success Criteria

- [ ] A meal logged by voice from the widget lands in Cronometer and can be undone.
- [ ] A habit ticked on the widget shows in that day's daily note.
- [ ] The briefing arrives on three consecutive mornings.
- [ ] The hub replaces the daily-note checkboxes for 14 consecutive days.

## Tasks

### Next Actions

- [ ] Start the permanent thread: exit the planning chat, then `cc-new dev hub`.
- [x] Link a Console organisation to the Max plan and confirm the API credit. Done 2026-12-15: 99.99 USD promotional credit claimed; workspace `neurogenesis-hub` created.
- [x] Create an API key in the `neurogenesis-hub` workspace; store it in the password manager (it goes into `/etc/credstore` at deployment). Done 2026-12-15: key `neurogenesis-hub`, recreated the same day with expiry 2027-06-15; KeePass entry updated.
- [ ] Rotate the `neurogenesis-hub` API key before it expires on 2027-06-15, or at once if the server or the password manager is ever suspected of exposure. Rotation = new key in the same workspace, replace the credstore entry, restart the hub, delete the old key.
- [x] Spend limits set 2026-12-15: 100 USD a month on the organisation and on the `neurogenesis-hub` workspace.
- [ ] Record 20 utterances (German, English, mixed) for the transcription A/B test.
- [ ] Leave Tailscale always-on on the Pixel for a few days and watch the battery.

### Waiting For

- [ ]

## Resources

- Repo: `/home/dev/code/hub` (`spec.md`)
- [[cronometer-voice-logging]], [[whoop-voice-journal]] — the connectors the hub's agent uses
- [[cloudflare-tunnel-mcp]] — how the hub's connector will be published
- [[mcp-endpoint]] — the vault connector
- [[20260913-contained-secretary-hermes|ADR-0036]] — why OpenClaw and Hermes stay out

## Log

### 2026-12-14

- Research across five threads (brain, precedents, app form and voice, data sources, safety).
  Findings that shaped the decisions: builders report that a pushed briefing plus chat gets
  used and dashboards shrink; Gemini's custom-connector features are reported unavailable in
  the EEA; prompt injection is unsolved at model level, so untrusted content is kept away
  from write tools; web push on GrapheneOS appears to need Google Play services, so
  notifications go through ntfy. Many prices came from secondary sources and are checked
  when the step that depends on them starts.
- Checked: the three public connector endpoints answer 401 without credentials.
- Wispr Flow's API is gated behind enterprise approval and there is no Linux client, so the
  hub needs transcription of its own for one-tap recording and the laptop.

### 2026-12-15

- Spec written. Google requires AI agents to use its own Workspace connectors rather than
  the older interface from 2027-02-01, so the hub reaches the calendar that way from the start.
- The Android app is built on the VPS and tested on the phone (no emulator there).
