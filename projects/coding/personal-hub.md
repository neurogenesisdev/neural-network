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
> calendar on one screen and a morning briefing. Installed on netcup-vps 2026-12-17/18 and in
> use from the phone's browser: chat, habits, tasks, agenda, Google Calendar, Gmail, Proton
> Mail, the vault, web search, my work shifts, the morning briefing and the evening check-in
> with browser notifications. Not built yet: the mic button and the Android app with its widgets. This card owns purpose and links;
> operations are in [[hub-service]]; the spec is `spec.md` in the repo (behind the build).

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

### Amended 2026-12-17 and 2026-12-18 (luis, in the build sessions)

- Way of working: proof of concept first, then iterate on what I see. Features first; the
  visual polish comes afterwards in one pass.
- Brain: the chat is a plain tool loop on the Claude API (`claude-opus-5-5`), not the Agent
  SDK. It has no shell and cannot run code; I do not need that. 100 USD a month stop.
- Address: `https://<machine>.<tailnet>.ts.net:8444` through `tailscale serve`, not
  `hub.neurogenesis.dev`. No DNS record, no certificate handling, tailnet only.
- Habits: a fixed Monday-to-Sunday week. Marks are done, skipped or failed (tap order done →
  skipped → failed → clear). Past days can be filled in. Order by dragging. A retired habit
  keeps its history. The agent works out the day from what I dictate.
- Tasks: Todoist's essentials (today, upcoming, overdue, tags, priority flag, deadline
  besides due date). Do not reinvent the wheel.
- Widgets: two separate ones (today's habits; chat with mic). No week grid in a widget.
- Mail is in scope after all: Gmail and Proton Mail, both read plus drafts. The agent never
  sends. For Proton I accept that Bridge decrypts the mailbox on the server.
- Files: I can upload files of any kind to the chat; mail attachments can be opened.
- Vault: read, create and edit. No delete, move or rename for now; reorganising the vault
  stays with Claude Code sessions. Limits are kept few and each one explained.
- Undo: every agent write can be taken back as a whole. Good for now; fine-tuning a change I
  ask for in words.
- Web search: wanted and built. Memory system: not for now, the vault serves as memory.
  Creating documents: maybe later, no use case yet.
- Work shifts: read from my employer's portal (Perso Planer), read-only. Shift text is not
  treated like mail (it stays in the chat and does not block edits); I can ask for the
  stricter handling.
- `dev` stays without sudo. I run every root script myself; nothing from the repository runs
  as root.
- Credentials are typed into prompts on the server, never pasted into a chat.

## Success Criteria

- [ ] A meal logged by voice from the widget lands in Cronometer and can be undone.
- [ ] A habit ticked on the widget shows in that day's daily note.
- [ ] The briefing arrives on three consecutive mornings.
- [ ] The hub replaces the daily-note checkboxes for 14 consecutive days.

## Tasks

### Next Actions

- [x] Start the permanent thread `dev-hub`. Done 2026-12-15.
- [ ] Try in the chat: shifts for a month other than the current one (the one path of the shift reader not yet tried against the portal).
- [ ] Morning briefing (ntfy), then the mic button, then the Android app with two widgets and share-to-hub.
- [ ] Design pass in one go: double "Today" headings, the gap between "All day" and the title, faint secondary text, the label "Not saved. Task changed"; a weekly agenda modelled on the leading calendar apps.
- [ ] Go through the apps on my PC and phone for further things to connect.
- [x] Records, done 2026-12-18: first commit in the repo, `spec.md` rewritten to match the build with the catalogue of possibilities as its "Later" section, [[mcp-endpoint]] amended for the firewall rule, proposal [[local-access-exceptions]] filed.
- [x] Private GitHub repository `neurogenesisdev/neurogenesis-hub` with its own deploy key (ADR-0034); first push 2026-12-18. The deploy scripts moved into the repo as `deploy/`.
- [ ] Decide on [[local-access-exceptions]].
- [ ] Records still open: a decision record (ADR-TBD) for the stack and the changes from the first plan; [[fdr-004-business-identity-on-neurogenesis-dev|FDR-004]] point 4 checked against Proton Bridge.
- [x] Morning briefing and evening check-in, built and tried on request 2026-12-18.
- [ ] Watch the first scheduled runs (22:30, then the morning) and tune length and tone.
- [ ] Decide the morning time (09:00 is a placeholder).
- [ ] Next build: the Android app with two widgets and share-to-hub, in a fresh session.
- [ ] Later, when missed: delete button for uploaded files, summaries in `_generated/hub/`, confirmation cards, streaks, the hub's own connector for the Claude app.
- [x] Link a Console organisation to the Max plan and confirm the API credit. Done 2026-12-15: 99.99 USD promotional credit claimed; workspace `neurogenesis-hub` created.
- [x] Create an API key in the `neurogenesis-hub` workspace; store it in the password manager (it goes into `/etc/credstore` at deployment). Done 2026-12-15: key `neurogenesis-hub`, recreated the same day with expiry 2027-06-15; KeePass entry updated.
- [ ] Rotate the `neurogenesis-hub` API key before it expires on 2027-06-15, or at once if the server or the password manager is ever suspected of exposure. Rotation = new key in the same workspace, replace the credstore entry, restart the hub, delete the old key.
- [x] Spend limits set 2026-12-15: 100 USD a month on the organisation and on the `neurogenesis-hub` workspace.
- [ ] Record 20 utterances (German, English, mixed) for the transcription A/B test.
- [ ] Leave Tailscale always-on on the Pixel for a few days and watch the battery.

### Waiting For

- [ ]

## Resources

- Repo: `/home/dev/code/hub` (`spec.md`); deploy bundle `/home/dev/code/hub/deploy/`
- [[hub-service]] — how it is installed, what it reaches, keys, kill switch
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

### 2026-12-16 and 2026-12-17

- Built and tried feature by feature, each confirmed by me in use before the next: habits,
  tasks (with tags, priority and deadline), the chat, Cronometer, WHOOP, Google Calendar and
  the agenda above the tasks. Exact day of each: approx.
- Permanent install as `hub.service`, so the keys are no longer typed at every start.
- Gmail: search, read, drafts, tasks from mails. Google sign-in through my own project
  "Neurogenesis Hub" in testing mode. An early run invented mail contents; since then the
  hub says plainly when mail text was removed from the stored chat and re-reads the mail.
- File uploads and mail attachments (pictures, PDF, Excel, Word, text).

### 2026-12-18

- Proton Mail through Proton Mail Bridge on the server (signed in 00:08). No DNS change was
  needed; Bridge only needs my Proton sign-in.
- Vault access through the existing gateway, with a firewall rule for the `hub` account.
  All my tests passed, the undo included.
- Web search and page reading. All my tests passed.
- Work shifts from Perso Planer: the agent told me today's shift, place and times. The
  portal has no export; the hub signs in, reads one month and signs out. On my December
  page the reader found 22 shifts whose hours add up to the portal's own 123.5.
- Every feature went through an independent review before I installed it; findings were
  fixed first. 129 automated tests.
- Known and unrelated: `vault-drift.service` has been failing since the vault merge.
- Morning briefing and evening check-in (22:30 daily, the same on work days and days off).
  Tried both on request: they address me directly and the length is fine. The check-in
  nudges me to journal, mark habits and log food; it stays silent when nothing is open.
- Notifications now come through the browser (Web Push) instead of ntfy, which I want kept
  for important server notices only. Works in Firefox on the Pixel once vibration was
  switched on in Firefox's Android notification settings.
- Mail: I switched off the ntfy step of the n8n Gmail classifier. n8n keeps labelling; the
  hub's agent reads the labels and reminds me of payments and demands in the briefing.
- Repo pushed to GitHub (`neurogenesisdev/neurogenesis-hub`, private, own deploy key); the
  deploy scripts moved into the repo as `deploy/`.
- Unrelated fixes the same day: the nightly vault drift alert (three files of my agent
  setup had been edited in place; checksums re-recorded, then released as 0.1.5 for `luis`
  and `dev`), and fewer permission prompts for `dev` sessions (`systemctl` asks only for
  verbs that change something; the blanket `rm` rule is gone).
