---
title: "Personal hub: hub.service, Proton Bridge, vault, shift portal and outside services"
type: runbook
provenance: measured
device: netcup-vps
stale: false
last_verified: 2026-12-25
commit: 8868abf (+45 uncommitted files)
created: 2026-12-18
updated: 2026-12-25
tags: [runbook, mcp, claude-ai, containment, credentials]
---

# Personal hub: `hub.service` and what it reaches

> [!NOTE] Summary
> My private hub (chat agent, habits, tasks, agenda, weather, news, local events, dictation)
> runs as `hub.service` and is reachable only inside the tailnet at
> `https://netcup-vps.<tailnet>.ts.net:8444`. Its agent reaches Cronometer, WHOOP, Google
> Calendar, Gmail, Proton Mail (through Bridge on this machine), the vault (through the
> gateway), the web, my employer's shift portal, Open-Meteo, 28 RSS feeds, Bright Data and
> ElevenLabs. Purpose and decisions: [[personal-hub]]. Current feature state: `spec.md`.
> **Kill switch:** `sudo systemctl stop hub`. Proton only: `sudo systemctl stop proton-bridge`.
> **Install or update:** `sudo bash /home/dev/code/hub/deploy/setup.sh`.

> [!WARNING] Containment changed on 2026-12-23
> `dev` has passwordless sudo (`(ALL) NOPASSWD: ALL`), and the coding agent in `dev` runs
> `setup.sh` itself. The separation below (`hub` cannot read keys or the vault; root-owned
> releases) still holds **between the hub and the rest**, but it no longer protects anything
> from the `dev` account: that account, and any agent in it, is root-equivalent and can read
> every key, the hub database and the decrypted Proton mailbox. The guardrail there is Claude
> Code's auto mode with its ask, allow and deny rules. Decided as permanent 2026-12-25; see
> [[personal-hub]] → Decisions.

Provenance: `measured` 2026-12-25 from a `dev` session with sudo: users and uids, sudo rights,
the installed unit, the credstore listing (names, not contents), releases and link, `tailscale
serve status`, listeners, the nftables rules, the backup folder, and the `scheduled_runs` table
(read again from the live database the same day). Not re-measured: the Bridge's home and
version, the shift-portal behaviour. Those are `inferred` from the scripts or Luis's statements
and marked so. Written by two agents on 2026-12-25: a draft from a Perplexity session, then
checked against the server and corrected by the hub's coding agent on Luis's word.

## Layout

| Piece | Where | Notes |
|---|---|---|
| Principal | `hub`, uid 982 | System user, `nologin`, only in group `hub`, no sudo |
| Developer | `dev`, uid 1001 | In `vault`. **Passwordless sudo since 2026-12-23** |
| Code | `/home/dev/code/hub` | TypeScript, SvelteKit (Node adapter), SQLite. Remote `neurogenesisdev/neurogenesis-hub` (private). Android app in `android/`, laptop script in `laptop/` |
| Bundle | `/home/dev/code/hub/deploy/` | `setup.sh`, `build.sh`, `hub.service`, `backup.mjs`, `hub-backup.*`, `README.md`, folders `proton/`, `vault/`, `persoplaner/` |
| Program | `/opt/hub/current` → `/opt/hub/releases/<date-time>` | Root owned. Three releases kept (measured 2026-12-25: `20261224-163229`, `20261225-121155`, `20261225-121310`, current) |
| Service | `hub.service` | No network port. Socket `/run/hub/hub.sock` (folder mode 700). Sandboxed: `ProtectSystem=strict`, `ProtectHome`, `/srv`, `/var/lib/vault-git`, `/etc/credstore`, `/root` inaccessible, no capabilities, `NoNewPrivileges`, address families inet/inet6/unix only, `MemoryMax=800M`, upload limit 22 MB, `OnFailure=ntfy-alert@%n` |
| Address | `tailscale serve --https=8444` → the socket | Tailnet only (measured). Listener on the Tailscale addresses only. 443 (Funnel, vault connector) and 8443 (n8n) are other services |
| Data | `/var/lib/hub/hub.db` (+ WAL) | Habits, check-ins, tasks, chat, action log with undo recipes, news archive (120 days), push subscriptions, scheduled runs. Uploads in `/var/lib/hub/files` |
| Backups | `/var/lib/hub/backups`, 14 kept | Nightly at 23:45 (`hub-backup.timer`) and one before each deploy; restic takes the folder along. Note: deploy copies are mode 644, nightly ones 600 (folder is 700, so not exposed; to tidy) |
| Keys | `/etc/credstore/hub-*` (root, 600) | Handed in with `LoadCredential`. Not in the backup |
| Logs | `sudo journalctl -u hub` | |

## Settings in the unit

| Variable | Value | Meaning |
|---|---|---|
| `HUB_MORNING_AT` / `HUB_EVENING_AT` | `09:00` / `22:30` | Briefing and check-in; empty switches one off. 09:00 is a placeholder |
| `HUB_NEWS_AT` | `08:30` | Daily news read and picks |
| `HUB_EVENTS_AT`, `HUB_EVENTS_LANG`, `HUB_EVENTS_COUNTRY` | `08:40`, `de`, `de` | Daily local-events look-up |
| `HUB_BRIGHTDATA_SERP_ZONE` / `_PAGE_ZONE` | `hub_serp` / empty | Bright Data zones; empty page zone = pages read through Anthropic's fetch |
| `HUB_URL`, `HUB_HOSTS` | the tailnet name | Links in notifications; allowed host names |
| `HUB_CRONOMETER_URL`, `HUB_WHOOP_URL`, `HUB_VAULT_URL` | `127.0.0.1:8432`, `:8440`, `:8420` | Local connectors |

## Keys

Every original is in KeePass (Luis's statement), except the generated ones. No key is in the
vault or the repository. Measured: eleven files.

| File | What it is | Where it comes from |
|---|---|---|
| `hub-anthropic-key` | Claude API key, workspace `neurogenesis-hub`; **expires 2027-06-15**; 100 USD/month limit | Typed into `setup.sh` |
| `hub-cronometer-key`, `hub-whoop-key` | The connectors' server keys | Read by `setup.sh` from [[cronometer-mcp]], [[whoop-mcp]] on every run |
| `hub-calendar-key`, `hub-gmail-key` | Google sign-ins (client, secret, refresh token) | `sudo -iu dev /home/dev/code/hub/google-login.sh calendar` (or `mail`), then typed into `setup.sh` |
| `hub-proton-key` | Bridge's login for mail programs and its certificate (not the Proton password) | Written by `proton/setup.sh` |
| `hub-shifts-key` | Shift portal e-mail and password | Typed into `setup.sh` |
| `hub-brightdata-key` | Bright Data API key (since 2026-12-22) | Typed into `setup.sh` |
| `hub-elevenlabs-key` | ElevenLabs API key for transcription (since 2026-12-24) | Typed into `setup.sh` |
| `hub-push-key` | Web Push signing key. No original: if lost, `setup.sh` makes a new one and each browser registers again | Generated |
| `hub-ntfy-topic` | The hub's own ntfy topic | Generated, `sudo cat /etc/credstore/hub-ntfy-topic` |

Asking for the typed keys again: `sudo bash /home/dev/code/hub/deploy/setup.sh --new-keys`.

## What leaves this machine

| Service | Sent | Why |
|---|---|---|
| Anthropic | Chat, tool results, uploaded files, briefings, headlines for picking, event pages, dictated text with the word list | The model; web search and page reading run there |
| Google | API calls with my sign-in | Calendar, Gmail |
| Proton | Bridge's sync | Proton Mail |
| Perso Planer | My login, one month's page request | Shifts |
| Open-Meteo | Coordinates rounded to about 1 km | Weather |
| 28 RSS feeds | Plain GET requests | News |
| Bright Data | Search queries about the weather's place | Local events |
| ElevenLabs | My voice recordings and up to 100 terms of the word list | Transcription |

## What the agent can do, and the limits

The chat is a plain tool loop on the Claude API (`claude-opus-5-5`, medium effort, at most 30
rounds a turn, stops at 100 USD a month). No shell, no running code. Every write is logged with
an undo recipe.

| Source | How | What it may do |
|---|---|---|
| Habits, tasks | The hub's database | Everything, with undo |
| Cronometer | `127.0.0.1:8432/mcp` | Read; add a food entry |
| WHOOP | `127.0.0.1:8440/mcp` | Read; log journal answers |
| Google Calendar | Google's API | Read; add events; change own events without guests. No deleting, no invitations |
| Gmail | Google's API | Search, read, attachments, drafts. Never sends |
| Proton Mail | Bridge, IMAP `127.0.0.1:1143` | As Gmail; mailboxes opened read-only; sending impossible (below) |
| Vault | Gateway `127.0.0.1:8420` ([[mcp-endpoint]]) | Read, create, edit. No delete, move, rename; nothing in `_templates/`, not `CLAUDE.md`, `AGENTS.md`, the index of decisions. A write needs an exact copy to undo from |
| Web | Anthropic's search and fetch | Search; open addresses I gave or a search returned, never ones from a mail, note or page |
| Shift portal | HTTPS to `persoplaner.com` | Read one month. Nothing else is sent |
| Weather, news, events | Hub's own tables (`events_read` etc.) | Read |
| Uploaded files | `/var/lib/hub/files` | Open pictures, PDF, Excel, Word, text |

Text by strangers (a mail, a web page, a headline, an event page, a note under `_inbox/n8n/` or
`_inbox/from-mail-*`): for the rest of that turn the agent can only read and add, and the text
is removed from the stored chat afterwards. Enforced in code. Not tried end to end: an edit
refused after reading a note under `_inbox/n8n/`.

## Scheduled work

| Kind | Time | Limits |
|---|---|---|
| News | 08:30 | Haiku 5.5, no tools; picks about ten items |
| Events | 08:40 | Search + page reading + small model; 14 days ahead. Daily since 2026-12-25 (skipped when the list was made by hand in the six hours before) |
| Morning briefing | 09:00 (placeholder) | Reading tools only, no web, files or attachments; 14 steps, 1 USD |
| Evening check-in | 22:30 | As the briefing; sends nothing when nothing is open |

- Each kind runs at most once a day, also after a failure or restart (table `scheduled_runs`),
  and is skipped if the hub was down more than two hours past its time.
- Measured 2026-12-25 from the live database: morning `sent` every day 2026-12-19 to 25,
  evening 2026-12-18 to 24, news 2026-12-20 to 25. Arrival on the phone confirmed by Luis
  2026-12-25.
- Events had never run by the clock up to 2026-12-25: until then the look-up ran only when the
  list was three days old. A look-up by hand that day failed ("could not be looked up"): the
  model's list was cut off at its output limit. Limit raised from 12,000 to 20,000 tokens and
  the look-up made daily; run by hand afterwards: 36 events (20 on the 25th, 5, 4, 6 on New
  Year's Eve, 1 on 6 January). First run by the clock expected 2026-12-26.
- Briefing and check-in can be started from the chat header at any time.
- Mail feed: the n8n Gmail classifier labels ([[automations-stage-2]] §2.9); the agent reads
  `Actions/Pay`, `Actions/Reply`, `Topics/Official`.

## Notifications

Web Push to each registered browser or the app (at most ten, table `push_subscriptions`). The
note carries only a fixed line and the link into the chat. If no browser takes it, the same line
goes to the hub's own ntfy topic. The server's alert topic is not used by the hub.

## Speech and dictation

| Entry | Used by | Notes |
|---|---|---|
| Mic button in the chat | App and browser | ElevenLabs, with my word list; corrections are proposed for the list |
| `/api/speech` | `laptop/hub-dictate` (hotkey → clipboard), whisrs (backend `asr-sidecar`) | Measured by Luis on the ThinkPad 2026-12-24 |
| `/v1/audio/transcriptions` | Phone voice keyboards (OpenAI's form) | Checked with curl and Ogg/Opus only |

Cross-site check: `src/crossSite.ts` (SvelteKit's built-in check is switched off in
`vite.config.ts`, because it knows no exception for one address). One exception: a program
posting a form to `/api/speech` or `/v1/audio/transcriptions` with an Authorization header and
no Origin. A web page cannot produce that combination. There is no token to issue or revoke: any
`Bearer` value is accepted, the header only tells a program from a page, and the tailnet is the
gate. Measured 2026-12-24 with curl on the live hub: the program's request answered; the same
without the header, with another site's Origin, or to another address refused (403).

Each recording goes to ElevenLabs (with up to 100 terms of the word list), then the text and the
word list go to Claude Haiku for the respelling step. About 1.1 s per clip through the hub
against 0.5–0.7 s to ElevenLabs directly (measured from this machine 2026-12-24).

Set up on a device:

- whisrs (`~/.config/whisrs/config.toml`): `backend = "asr-sidecar"`; under `[asr-sidecar]`
  `url = "https://<hub>:8444/api/speech"`, `model = "hub"`, `api_key = "hub"`; under `[input]`
  `paste = true`. Used by Luis on the ThinkPad 2026-12-24.
- `laptop/hub-dictate`: `url=https://<hub>:8444` in `~/.config/hub-dictate/config`, bound to a
  key. It hands the recording to curl through a pipe, because the laptop's AppArmor profile for
  curl refuses reading the file (measured in the laptop's kernel log 2026-12-24).
- Phone voice keyboard: server `https://<hub>:8444/v1`, any non-empty key. Not yet tried with
  an app.

## Android app

Built on this machine from `android/` (no emulator), installed by hand on the Pixel. Wraps the
hub's screens, share-to-hub, its own notifications, the microphone for the chat's mic button,
three Niagara widgets (habits, tasks, chat field).

- Build: `bash /home/dev/code/hub/android/build.sh`, as `dev`, no root. Toolchain and build
  output stay under `~/.cache/android` and `~/.cache/hub-android`. It makes a debug-signed APK
  and puts it at `static/app/hub.apk`.
- Hand-over: after the next `setup.sh` the hub serves it at `/api/apk`; opened on the phone, it
  installs over the old one.
- Versions: 0.10 (2026-12-24, microphone) used by Luis; 0.11 (2026-12-25, a tap on the habits
  or tasks widget's title opens that screen) built and served, not yet tried on the phone.

## Proton Mail Bridge

| Piece | Where | Notes |
|---|---|---|
| Principal | `proton-bridge`, uid 981 | System user, `nologin` |
| Service | `proton-bridge.service` | Bridge 3.27.2 (`inferred`, not re-measured), headless. IMAP on `127.0.0.1:1143` only (measured). Sending port blocked by `SocketBindDeny` |
| Bundle | `deploy/proton/` | `setup.sh` (install, sign-in, update), the unit, `check.py` |

- Signing in: `proton/setup.sh` opens Bridge's prompt; `login`, address, password, second
  factor, then `exit`.
- No self-update. New version: enter version and checksum in `proton/setup.sh`, run again.
- Bridge decrypts on this machine: root (and therefore `dev`) can read the mailbox.

## Vault access

`hub` is not in `vault` and cannot touch `/srv/vault`. It talks to the gateway; the firewall
decides who may (measured 2026-12-25, uids shown as numbers by `nft`):

    oif "lo" tcp dport 8422 meta skuid != { 0, 1003 } drop        # root, mcpread
    oif "lo" tcp dport 8420 meta skuid != { 0, 982, 1003 } drop   # root, hub, mcpread
    tcp dport { 8420, 8422 } drop                                  # not from outside

The gateway listens on `*:8420`; the last rule is what keeps it off other interfaces. Undo:
`sudo bash deploy/vault/setup.sh remove` (backup of the old file under
`/root/nftables.conf.bak-*`). [[mcp-endpoint]] still describes the single rule.

## Shift portal

No API, no calendar export. The hub signs in, loads the month's page, reads the shifts, signs
out; at most one visit per month every five minutes.

- Refused sign-in → `/var/lib/hub/shifts-refused`, no retry. The next `setup.sh` asks for the
  credentials again and removes the file.
- Changed page → "needs an update" instead of guessing.
- `persoplaner/probe.py` saves a signed-in sample page:
  `sudo cat deploy/persoplaner/probe.py | python3 -I -`. Writes to the world-readable
  `/tmp/persoplaner-sample/`: delete it afterwards.

## Operating

### Health

    systemctl is-active hub proton-bridge hub-backup.timer
    sudo tailscale serve status            # 8444 tailnet only
    sudo journalctl -u hub -n 50
    ls -l /opt/hub/current

### Update

1. `setup.sh` builds from the working tree of `/home/dev/code/hub`, committed or not: the
   releases of 2026-12-24 and 25 contain uncommitted work. The agent in `dev` runs it:
   `sudo -n bash deploy/setup.sh < /dev/null`.
2. `sudo bash deploy/setup.sh`: builds and runs the tests as `dev` (a failing test stops the
   install before anything is copied), copies as root, backs up the
   database, switches the link, checks service, address and each connection.
3. A version that does not start is replaced by the one before automatically. By hand:
   `sudo bash deploy/setup.sh rollback`.

### Restore the database

`systemctl stop hub`, put the copy at `/var/lib/hub/hub.db` (owner `hub`, mode 600), delete
`hub.db-wal` and `hub.db-shm`, `systemctl start hub`. Last restore drill: never (to do once).

### When something breaks

| Symptom | Likely cause | Fix |
|---|---|---|
| Proton mail empty or errors | Bridge signed out | `proton/setup.sh`, sign in again |
| "Shifts: sign-in refused", file `shifts-refused` | Portal password changed | `setup.sh --new-keys` |
| "Shifts: needs an update" | Portal page changed | `probe.py`, rebuild the reader |
| Calendar or Gmail "invalid_grant" | Google refresh token expired or revoked | `google-login.sh calendar`/`mail`, then `setup.sh --new-keys` |
| No notification | Browser subscription gone, or Firefox settings | "Notes off/on" and test note in the chat header; ntfy fallback |
| Agent refuses all turns | Monthly 100 USD limit reached | Console; wait or raise |
| Everything 401 from Anthropic | Key expired (2027-06-15) or revoked | Rotate, see [[personal-hub]] |
| "Events could not be looked up" | Read the reason first: `sudo journalctl -u hub \| grep "events failed"`. Seen so far: the model's list cut off at its output limit | By the reason; for the key or zone check `hub-brightdata-key`, zone `hub_serp` |

## Open

- Morning time is a placeholder.
- ADR-TBD for the stack, the departures from the first plan, and the sudo change.
- Rotate the Claude API key before 2027-06-15.
- Check Google's AI-agent requirement (from 2027-02-01) and the testing-mode token lifetime.
- Bridge version to re-measure.
- First events look-up by the clock (2026-12-26) to observe; a voice keyboard app to try
  against `/v1/audio/transcriptions`; app 0.11 to try on the phone.
- Restore drill once; tidy backup file modes.
- Unrelated but on this machine: `vault-drift.service` fails because the `dev` check finds
  `~dev/.claude/settings.json` invalid or missing the sysadmin ask rules: the 13 `ask` rules of
  `/opt/infra-tools/claude/settings.fragment.json` are not in it (Luis to fix: add them or
  exempt `dev` from that check).
