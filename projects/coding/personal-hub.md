---
type: project
status: active
created: 2026-12-15T00:00:00Z
updated: 2026-12-25T00:00:00Z
area: "[[areas/self/habits-list|self]]"
due:
tags: [project, coding, mcp, claude-ai]
---

# Personal hub

> [!NOTE] Summary
> A private, phone-first hub: an agent chat by voice or text, with my habits, tasks, calendar,
> weather, news and local events on one "Today" screen, a morning briefing and an evening
> check-in. Installed on netcup-vps since 2026-12-17/18. In daily use in the Android app with
> three Niagara widgets, in the phone's browser, and for dictation on the ThinkPad.
> This note holds the purpose, the decisions with their reasons, and the log. **What is built
> and in what state is in `spec.md` → "State" in the repo; this note does not copy it.**
> How it runs is in [[hub-service]].

## Goal

One place on the phone where I talk to an agent that reads and writes the vault, Cronometer,
WHOOP and my calendar, and where I tick habits and tasks. The core only: chat, habits, tasks,
calendar, briefing. Other features are added when I miss them in use.

## Decisions

### 2026-12-14 and 2026-12-15 (first plan)

- Brain: Claude, through an agent of the hub's own on an API key; all tools stay behind MCP
  so the model can be replaced.
- Data: a database on netcup-vps is the home of habit definitions, check-ins, tasks and the
  agent's action log. The vault keeps prose and receives generated summaries. The registry in
  [[habits-list]] moves into the database.
- Android: a thin app around the web screens with a widget for Niagara. The text field stays
  usable with Wispr Flow.
- Authority: Cronometer, WHOOP, habits, tasks and my own calendar events are done and
  reported. Deleting, and events with other people, need my tap.
- The habit and task blocks on [[home]] retire once the hub is in daily use.
- Budget: Claude Max 5x; its API credit (99.99 USD claimed 2026-12-15) plus 50–100 USD of my
  own to start.

### 2026-12-17 and 2026-12-18 (build sessions)

- Way of working: proof of concept first, then iterate on what I see. Features first; the
  visual polish comes afterwards in one pass.
- Brain: a plain tool loop on the Claude API (`claude-opus-5-5`), not the Agent SDK. No shell,
  no running code. 100 USD a month stop.
- Address: `https://netcup-vps.<tailnet>.ts.net:8444` through `tailscale serve`, not
  `hub.neurogenesis.dev`. No DNS record, no certificate handling, tailnet only.
- Habits: fixed Monday-to-Sunday week; done → skipped → failed → clear; backfilling; drag
  order; a retired habit keeps its history; the agent works out the day from what I dictate.
- Tasks: Todoist's essentials (today, upcoming, overdue, tags, priority, deadline besides due
  date). Do not reinvent the wheel.
- Widgets: separate ones, no week grid in a widget.
- Mail is in scope after all: Gmail and Proton Mail, read plus drafts. The agent never sends.
  For Proton I accept that Bridge decrypts the mailbox on the server.
- Files: uploads of any kind to the chat; mail attachments can be opened.
- Vault: read, create, edit. No delete, move or rename; reorganising stays with Claude Code
  sessions. Limits are few and each one explained.
- Undo: every agent write can be taken back as a whole.
- Web search: built. Memory system: not for now, the vault serves as memory. Creating
  documents: maybe later.
- Work shifts: read from Perso Planer, read-only. Shift text is not treated like mail.
- Credentials are typed into prompts on the server, never pasted into a chat.
- Notifications through Web Push in the browser/app; ntfy only as fallback and for server
  notices.

### 2026-12-19 to 2026-12-24 (after first use)

- Home screen first: "Today" shows chat field, weather, agenda, open habits and tasks; the
  full screens are reached from a panel's heading or the bottom bar.
- Weather from Open-Meteo (no key). One place, rounded to about a kilometre; only those
  coordinates leave the hub.
- News: a fixed list of 28 public RSS feeds, read daily at 08:30. A small model (Claude
  Haiku 5.5) with no tools picks about ten items; headlines are strangers' text and can trigger
  nothing. Every article is kept 120 days on a News screen with filters and read marks.
- Local events: search and page reading behind one interface. Bright Data instead of Serper
  (2026-12-22, my choice): Serper's prepaid credits had expired unused; Bright Data is pay as
  you go, failed requests free. Looked up daily at 08:40 since 2026-12-25 (before: only when
  the list was three days old, which left it nearly empty in between).
- Transcription: ElevenLabs, with my word list and corrections proposed for it. This settles
  Q2; the planned blind A/B test was replaced by 26 real recordings.
- Dictation on the laptop goes through the hub too (`laptop/hub-dictate`, and the endpoints
  `/api/speech` and `/v1/audio/transcriptions` for programs such as whisrs and phone voice
  keyboards).
- **Containment changed (2026-12-23, widened 2026-12-24):** `dev` has passwordless sudo
  (`(ALL) NOPASSWD: ALL`, measured 2026-12-25), and the agent working there runs
  `deploy/setup.sh` itself. The earlier rule "`dev` stays without sudo; I run every root
  script myself" no longer holds. Plainly: **the coding agent's account is root-equivalent on
  this server**, so it can read every key in `/etc/credstore`, the hub's database and the
  Proton mailbox. Reason: working without it created too much friction. The guardrails are
  Claude Code's auto mode with the remaining ask, allow and deny rules; I judge them enough.
  **It stays** (decided 2026-12-25).
- Notes and spec: the notes link to `spec.md` for the current state rather than copy it; the
  copy is what drifted in the first week. One writer per note at a time: the hub's coding
  agent writes this note and [[hub-service]] only on my word (given 2026-12-25 for this
  revision, drafted in a Perplexity session and checked by the coding agent).

## Success Criteria

- [ ] A meal logged by voice from the widget lands in Cronometer and can be undone.
      (The widget mic waits; voice in the app's chat works since 2026-12-24.)
- [ ] A habit ticked on the widget shows in that day's daily note. (Needs the vault summaries,
      Q3.)
- [x] The briefing arrives on three consecutive mornings. Sent every morning 2026-12-19 to 25,
      the check-in every evening 2026-12-18 to 24 (`scheduled_runs`); arrival on the phone
      confirmed by me 2026-12-25.
- [ ] The hub replaces the daily-note checkboxes for 14 consecutive days: 2027-01-01 to
      2027-01-14, with a habit marked in the hub every day. Until then I log daily to get the
      habit going. (I logged little in December, so the past weeks do not count.)

## Tasks

### Observe and confirm

- [ ] Tune length and tone of the briefing and check-in (both arrive, confirmed 2026-12-25).
- [ ] Decide the morning time (09:00 is still a placeholder).
- [ ] Try shifts for a month other than the current one (the one path of the reader not yet
      tried against the portal).
- [ ] Try a phone voice keyboard against `/v1/audio/transcriptions` (checked only with curl).
      First candidate: Voice Keyboard (rustemar, F-Droid); then Polished Recognition.
- [ ] Install app 0.11 and try: a tap on the habits or tasks widget's title opens that screen.
- [ ] Watch the first events look-up by the clock (2026-12-26, 08:40).
- [ ] Leave Tailscale always-on on the Pixel for a few days and watch the battery.
- [ ] Try end to end: an edit refused after reading a note under `_inbox/n8n/`.

### Decide

- [ ] [[local-access-exceptions]].
- [ ] Q3 (vault summaries in `_generated/hub/`, the hub's own connector for the Claude app):
      left open on purpose until the voice keyboard and the design pass are done.

### Build

- [ ] Rework the habit list today (2026-12-25): add, remove, restructure into my ideal list in
      the hub's database; retire old habits rather than delete them, so their history stays.

- [ ] Microphone in the chat widget.
- [ ] Design pass in one go: double "Today" headings, the gap between "All day" and the title,
      faint secondary text, the label "Not saved. Task changed"; a weekly agenda modelled on
      the leading calendar apps.
- [ ] Go through the apps on my PC and phone for further things to connect.
- [ ] Later, when missed: delete button for uploaded files, confirmation cards, streaks, news
      in the briefing, editable feed list.

### Records and housekeeping

- [ ] Commit the work since 2026-12-19, open in the repo on top of `8868abf`. The live releases
      contain this uncommitted work.
- [ ] Decision record (ADR-TBD) for the stack and the changes from the first plan, the sudo
      change included.
- [ ] [[fdr-004-business-identity-on-neurogenesis-dev|FDR-004]] point 4 checked against Proton
      Bridge.
- [ ] Fix `vault-drift.service` (failing since the vault merge): the check for `dev` reports
      "settings.json invalid or missing the sysadmin ask rules", i.e. `~dev/.claude/settings.json`.
      The check for `luis` passes. Cause: the check requires every `ask` rule of
      `/opt/infra-tools/claude/settings.fragment.json`; dev's file has only `ssh` and
      `git push`. Either add the 13 missing rules (the `systemctl` verbs, `nft *`, `sudo *`),
      which brings back prompts for every sudo, or exempt `dev` from that one check in
      `install.sh --check`. Mine to fix; the coding agent is blocked from that file.
- [ ] Amend [[mcp-endpoint]] for the split firewall rule (8420 vs 8422).

### Maintenance and risks

- [ ] Rotate the `neurogenesis-hub` API key before 2027-06-15 (or at once on suspected
      exposure). New key in the same workspace → replace the credstore entry → restart the hub
      → delete the old key.
- [ ] Check before 2027-02-01 that the calendar and mail access meet Google's requirement for
      AI agents (not yet checked).
- [ ] Check whether the Google sign-in project "Neurogenesis Hub" in testing mode lets refresh
      tokens expire, and if so publish it or note the re-login routine (not yet checked).

### Done

- [x] Permanent thread `dev-hub` (2026-12-15).
- [x] Console organisation linked to Max; 99.99 USD credit; workspace `neurogenesis-hub`;
      API key with expiry 2027-06-15 in KeePass; 100 USD monthly limits (2026-12-15).
- [x] Records: first commit, `spec.md` rewritten, [[local-access-exceptions]] filed
      (2026-12-18).
- [x] Private repo `neurogenesisdev/neurogenesis-hub` with its own deploy key (ADR-0034);
      `deploy/` in the repo (2026-12-18).
- [x] Morning briefing and evening check-in (2026-12-18); running daily since.
- [x] Android app with share-to-hub and its own notifications (2026-12-18/19).
- [x] Widgets: habits, tasks (tick, add), chat field (2026-12-19); working, confirmed 2026-12-25.
- [x] Home screen "Today", weather, news (2026-12-19); local events live (2026-12-23).
- [x] Mic button with ElevenLabs; laptop dictation (2026-12-24). Replaces "record 20
      utterances for the A/B test".

## Costs

December 2026 up to the 25th, from the hub's own records (its count, not the providers' bills):

| Item | Basis | This month |
|---|---|---|
| Claude API: chat, briefing, check-in | 100 USD/month stop on org and workspace | 11.94 USD |
| Claude API: news picks, event extraction, dictation's respelling step | same limit | news 0.02, events 0.05 USD |
| Bright Data | 1.50 USD per 1,000 answered requests (not checked against their bill) | TBD |
| ElevenLabs | 0.20 USD per hour of audio plus the word list, counted by the hub as 0.25; free plan so far | 0.07 USD by the hub's count (about 55 recordings) |
| Open-Meteo, RSS | free | 0 |

## Resources

- Repo: `/home/dev/code/hub`; **current state: `spec.md` → "State"**; kill conditions:
  `spec.md` → "Kill conditions"; deploy bundle `deploy/`
- [[hub-service]]: how it is installed, what it reaches, keys, kill switch, incidents
- [[cronometer-voice-logging]], [[whoop-voice-journal]]: the connectors the agent uses
- [[cloudflare-tunnel-mcp]]: how a hub connector would be published (Q3)
- [[mcp-endpoint]]: the vault connector
- [[20260913-contained-secretary-hermes|ADR-0036]]: why OpenClaw and Hermes stay out

## Log

### 2026-12-14

- Research across five threads (brain, precedents, app form and voice, data sources, safety).
  Builders report that a pushed briefing plus chat gets used and dashboards shrink; Gemini's
  custom-connector features are reported unavailable in the EEA; prompt injection is unsolved
  at model level, so untrusted content is kept away from write tools; web push on GrapheneOS
  appeared to need Google Play services. Many prices came from secondary sources.
- The three public connector endpoints answer 401 without credentials.
- Wispr Flow's API is gated behind enterprise approval, no Linux client: the hub needs its own
  transcription.

### 2026-12-15

- Spec written. Google requires AI agents to use its Workspace connectors from 2027-02-01.
- The Android app is built on the VPS and tested on the phone (no emulator).

### 2026-12-16 and 2026-12-17

- Built and tried feature by feature: habits, tasks, chat, Cronometer, WHOOP, Google Calendar,
  agenda. Permanent install as `hub.service`.
- Gmail with my own Google project in testing mode. An early run invented mail contents; since
  then the hub says plainly when mail text was removed and re-reads the mail.
- File uploads and mail attachments.

### 2026-12-18

- Proton Mail through Bridge; vault access through the gateway with a firewall rule for `hub`;
  web search; shifts from Perso Planer (22 shifts, 123.5 h, matching the portal). 129 tests;
  every feature reviewed independently before install.
- Briefing and check-in built; Web Push instead of ntfy (works in Firefox on the Pixel once
  vibration was on). n8n Gmail classifier keeps labelling, its ntfy step off.
- Repo pushed to GitHub. Unrelated: vault drift alert fixed and released as 0.1.5; fewer
  permission prompts for `dev`.

### 2026-12-19

- Android app with habits, tasks and chat widgets in Niagara; home screen "Today"; weather;
  news picks and News screen; local events written.

### 2026-12-22

- Bright Data chosen for events in place of Serper; zone `hub_serp`.
- Briefing, check-in and news each ran on schedule (also 2026-12-23 and 2026-12-24).

### 2026-12-23

- `dev` given sudo; the coding agent runs `setup.sh` itself from now on.
- News and events live with the redeploys; the events search found 24 events ("good now").

### 2026-12-24

- Mic button with ElevenLabs (26 recordings checked; app 0.10, "seems good").
- Laptop dictation: `hub-dictate` on the ThinkPad, whisrs through `/api/speech`, and an
  OpenAI-style `/v1/audio/transcriptions` for phone keyboards (curl only). Cross-site check
  moved into `src/crossSite.ts`.
- sudo for `dev` widened. Three releases installed that afternoon (16:09, 16:12, 16:32).

### 2026-12-25

- Notes brought up to date against the repo and the server (this revision).
- Events: "could not be looked up" in the app. Cause: the model's list was cut off at its
  output limit. Limit raised, look-up made daily; 36 events found afterwards, reaching to
  6 January.
- App 0.11: the habits and tasks widgets open their own screen on a tap on the title; confirmed
  on the phone.
- Briefing, check-in and widgets confirmed working on the phone. Sudo for `dev` stays.
- Meal prep logged at 21,000 kcal by the agent: the Cronometer server counts this recipe's amount
  in servings, not grams. The hub now tells the agent what each entry added to the day and takes
  out an entry above 2,500 kcal. The agent gets [[hub-agent-guide]] with every message.
- The morning briefing waits up to three hours for WHOOP to score the night (app 0.12).
- Device readings built: the phone app (0.13, "Sensors") can hand in Health Connect data and
  screen time, the laptop its time per program from ActivityWatch (`laptop/hub-screentime`).
  Not yet tried on either device.
- Laptop screen time works (ActivityWatch with awatcher, `hub-screentime` every half hour);
  `hub-mediawatch` counts time in which a video or music plays as active.
- Bank movements, read only: AqBanking on the server under its own user `aqbank` without sudo,
  bank login set up by Luis with pushTAN. The hub stores movements and balances and gives the
  agent `bank_read`; it holds no login and cannot move money. Fetch job installed, not yet
  switched on.
- Dictation keyboard in the app (0.14, 2026-12-25): "Hub dictation" is a voice keyboard other keyboards can hand over to;
  it sends the recording to the hub and types the text. Works from Unexpected Keyboard's voice key (Luis, 2026-12-25).
  Tabled: a floating mic button over any keyboard, Gboard included (needs the accessibility permission).
- Phone readings confirmed 2026-12-25: screen time and Health Connect arrive from GrapheneOS (usage access needs
  "Allow restricted settings" for the sideloaded app).
- Parked for a security and maintenance pass after the features: alert on reads of the key
  folder, deny rules for `dev`, an allow-list of trusted vault folders.
- Planned, not yet done: rework the habit list; daily logging starts with it; the 14-day
  replacement count starts 2027-01-01.
