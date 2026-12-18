---
title: "Personal hub: hub.service, Proton Bridge, vault and shift-portal access"
type: runbook
provenance: measured
device: netcup-vps
stale: false
last_verified: 2026-12-18
commit: pending
created: 2026-12-18
updated: 2026-12-18
tags: [runbook, mcp, claude-ai, containment, credentials]
---

# Personal hub: `hub.service` and what it reaches

> [!NOTE] Summary
> Installed 2026-12-17/18 (Luis ran the root scripts). My private hub (chat agent, habits,
> tasks, agenda) runs as `hub.service` and is reachable only inside the tailnet at
> `https://<machine>.<tailnet>.ts.net:8444`. Its agent reaches Cronometer, WHOOP, Google
> Calendar, Gmail, Proton Mail (through Proton Mail Bridge on this machine), the vault
> (through the existing gateway), the web (search and page reading, run at Anthropic) and my
> employer's shift portal. Purpose and decisions: [[personal-hub]].
> **Kill switch:** `sudo systemctl stop hub`. Proton only: `sudo systemctl stop proton-bridge`.
> **Install or update:** `sudo bash /home/dev/code/hub/deploy/setup.sh`.

Provenance: `measured` 2026-12-18 from a `dev` session without sudo: both users and their
uids, that `hub.service`, `proton-bridge.service` and `hub-backup.timer` are enabled and
active, the listeners, the release link, the firewall lines in `/etc/nftables.conf`, and that
the installed unit equals the bundle's apart from the host name. `dev` cannot read
`/var/lib/hub`, `/etc/credstore` or the Bridge's home or journal, so what is inside them is
`inferred` from the scripts. That every connection works in the chat is Luis's statement
(2026-12-17 and 2026-12-18), feature by feature.

## Layout

| Piece | Where | Notes |
|---|---|---|
| Principal | `hub`, uid 982 | System user, `nologin`, not in `vault`, no sudo |
| Code | `/home/dev/code/hub` | TypeScript, SvelteKit with the Node adapter, SQLite. Remote `neurogenesisdev/neurogenesis-hub` (private) since 2026-12-18. `spec.md` there describes the build |
| Bundle | `/home/dev/code/hub/deploy/` | `setup.sh`, `build.sh`, `hub.service`, `backup.mjs`, `hub-backup.*`, `README.md`, and the folders `proton/`, `vault/`, `persoplaner/` |
| Program | `/opt/hub/current` → `/opt/hub/releases/<date-time>` | Root owned, so neither `dev` nor `hub` can change what runs. This release and the two before are kept. Built by `dev` in a staging folder, copied by root; nothing from the repository runs as root |
| Service | `hub.service` | No network port. Listens on the socket `/run/hub/hub.sock` (folder mode 700), which only root and `hub` can open. Sandboxed (`ProtectSystem=strict`, `ProtectHome`, `/srv`, `/etc/credstore` and `/root` inaccessible, no capabilities), `MemoryMax=800M`, `OnFailure=ntfy-alert@%n` |
| Address | `tailscale serve --https=8444` → the socket | Tailnet only. 443 and 8443 were taken. Listener on the Tailscale addresses only (`measured`) |
| Data | `/var/lib/hub/hub.db` | Habits, check-ins, tasks, chat history, action log with undo recipes. Uploaded files in `/var/lib/hub/files`. Nightly copy at 23:45 into `/var/lib/hub/backups` (14 kept) by `hub-backup.timer`; restic takes the folder along |
| Keys | `/etc/credstore/hub-*` (root only) | Handed to the service with `LoadCredential`. See the table below. Not in the backup |
| Logs | `journalctl -u hub` | `dev` cannot read them |

## Keys

Every original is in KeePass (Luis's statement). No key is in the vault or the repository.

| File | What it is | Where it comes from |
|---|---|---|
| `hub-anthropic-key` | Claude API key of the Console workspace `neurogenesis-hub` (expires 2027-06-15, 100 USD a month limit) | Typed into `setup.sh` |
| `hub-cronometer-key`, `hub-whoop-key` | The two connectors' server keys | Read by `setup.sh` from the connectors' own files on every run: [[cronometer-mcp]], [[whoop-mcp]] |
| `hub-calendar-key`, `hub-gmail-key` | Google sign-ins (client, secret, refresh token) for Calendar and Gmail | Made with `sudo -iu dev /home/dev/code/hub/google-login.sh calendar` (or `mail`), then typed into `setup.sh` |
| `hub-proton-key` | Bridge's own login for mail programs and its certificate. Not the Proton password | Written by `proton/setup.sh` |
| `hub-shifts-key` | Shift portal e-mail and password, one per line | Typed into `setup.sh` |
| `hub-push-key` | The key that signs the hub's browser notifications (Web Push). No original elsewhere: if lost, `setup.sh` makes a new one and each browser registers again | Made by `setup.sh` with openssl |
| `hub-ntfy-topic` | A random ntfy topic of the hub's own, apart from the server's alert topic | Made by `setup.sh`, printed once (`sudo cat /etc/credstore/hub-ntfy-topic`) |

Asking for the typed keys again: `sudo bash /home/dev/code/hub/deploy/setup.sh --new-keys`.

## What the agent can reach, and the limits

The chat is a plain tool loop on the Claude API (`claude-opus-5-5`, medium effort, at most 30
rounds a turn, stops at 100 USD a month). It has no shell and cannot run code. Every write is
logged with an undo recipe.

| Source | How | What it may do |
|---|---|---|
| Habits, tasks | The hub's own database | Everything, with undo |
| Cronometer | `127.0.0.1:8432/mcp` | Read; add a food entry |
| WHOOP | `127.0.0.1:8440/mcp` | Read; log journal answers |
| Google Calendar | Google's API with my sign-in | Read; add events; change events I made that have no guests. No deleting, no invitations |
| Gmail | Google's API with my sign-in | Search, read, open attachments, save drafts. Never sends |
| Proton Mail | Bridge, IMAP on `127.0.0.1:1143` | The same as Gmail. Mailboxes are opened read-only. Sending is impossible: see below |
| Vault | The gateway on `127.0.0.1:8420` ([[mcp-endpoint]]) | Read, create, edit. No delete, move or rename. No Templater code, nothing in `_templates/`, not `CLAUDE.md`, `AGENTS.md` or `_index.md`. A write needs an exact copy to undo from |
| Web | Anthropic's search and page-reading tools | Search; open addresses I gave or that a search returned, never ones found in a mail, note or page |
| Shift portal | HTTPS to `persoplaner.com` | Read one month of shifts. Nothing else is ever sent |
| Uploaded files | `/var/lib/hub/files` | Open pictures, PDF, Excel, Word, text |

Text by strangers (a mail, a web page, a note under `_inbox/n8n/` or `_inbox/from-mail-*`):
for the rest of that turn the agent can only read and add (a task, an event, a draft, a
daily-note entry, a note `_inbox/from-mail-<title>.md`), and the text is removed from the
stored chat afterwards. This is enforced in code, not only asked of the model.

## Morning briefing and evening check-in

The hub starts two agent turns a day by itself (settings in `deploy/hub.service`):
`HUB_MORNING_AT=09:00` (placeholder) and `HUB_EVENING_AT=22:30`, local time; empty switches
one off. The same two can be made at any time from the chat header ("Briefing", "Check-in").

- A scheduled run has reading tools only, no web, no files and no mail attachments, at most
  14 steps and 1 USD. It runs at most once a day per kind, also after a failure or restart
  (table `scheduled_runs`), and is skipped if the hub was down for more than two hours past
  its time.
- The result becomes a new chat. The evening run sends nothing when nothing is open.
- Mail: the n8n Gmail classifier keeps labelling ([[automations-stage-2]] §2.9); its ntfy
  step was switched off on 2026-12-18 (Luis). The agent reads the labels `Actions/Pay`,
  `Actions/Reply` and `Topics/Official` and decides what to pass on.

## Notifications

Through Web Push to each browser that registered ("Notes off" in the chat header; a test note
proves it). The note is encrypted for that browser and carries only a fixed line and the
link into the chat. If a browser does not take it, or none is registered, the same line goes
to the hub's own ntfy topic. The server's alert topic is not used by the hub.

- `measured` 2026-12-18 on the Pixel in Firefox (Luis): registration, test note, tap opens
  the chat. Firefox's own Android notification settings decide sound and vibration.
- Registered browsers: table `push_subscriptions` (at most ten; the oldest makes way).

## Proton Mail Bridge

| Piece | Where | Notes |
|---|---|---|
| Principal | `proton-bridge`, uid 981 | System user, `nologin` |
| Service | `proton-bridge.service` | Bridge 3.27.2, headless. IMAP on `127.0.0.1:1143` only (`measured`). Its sending port is blocked by the unit (`SocketBindDeny`), so nothing on this machine can send Proton mail through it |
| Bundle | `/home/dev/code/hub/deploy/proton/` | `setup.sh` (install, sign-in, update), the unit, `check.py` |

- Signing in is interactive: `proton/setup.sh` opens Bridge's own prompt, I type `login`, my
  Proton address, password and second factor there, then `exit`.
- Bridge does not update itself here. A new version is entered in `proton/setup.sh` (version
  and checksum) and the script run again; the sign-in is kept.
- Mail stays end-to-end encrypted at Proton; Bridge decrypts it on this machine. Whoever
  controls this machine as root can read the mailbox.

## Vault access

`hub` is not in the `vault` group and cannot touch `/srv/vault`. It talks to the existing
gateway, and the firewall decides who may. `vault/setup.sh` split the gateway rule in
`/etc/nftables.conf` (`measured` 2026-12-18):

    oif lo tcp dport 8422 meta skuid != { "root", "mcpread" } counter drop
    oif lo tcp dport 8420 meta skuid != { "root", "mcpread", "hub" } counter drop

So `hub` reaches the gateway (8420) but not the sign-in server (8422). Undo:
`sudo bash /home/dev/code/hub/deploy/vault/setup.sh remove`. The script keeps a copy of the
old file under `/root/nftables.conf.bak-*`. [[mcp-endpoint]] still describes the single rule
and needs this amendment.

## Shift portal

The portal (Perso Planer, my employer's planning site) has no interface for programs and no
calendar export. The hub signs in with my e-mail and password, loads the month's page, reads
the shifts out of it and signs out. At most one visit per month every five minutes.

- If the portal refuses the sign-in, the hub writes `/var/lib/hub/shifts-refused` and does not
  try again, so a changed password cannot lock the account. The next run of `setup.sh` sees
  the file, asks for the portal e-mail and password again and removes it.
- If the portal changes its page, the reader fails with "needs an update" instead of guessing.
- `persoplaner/probe.py` saves a signed-in sample page for rebuilding the reader. Run as
  myself: `sudo cat /home/dev/code/hub/deploy/persoplaner/probe.py | python3 -I -`. It writes
  to `/tmp/persoplaner-sample/`, which every account can read: delete it afterwards.

## Checks

    systemctl is-active hub proton-bridge hub-backup.timer
    sudo tailscale serve status            # 8444, tailnet only
    sudo journalctl -u hub -n 50

`setup.sh` ends with its own checks (service answers, address is tailnet only, each
connection). A new version that does not start is replaced by the one before automatically.
Back to the version before by hand: `sudo bash /home/dev/code/hub/deploy/setup.sh rollback`.

Restore the database: `systemctl stop hub`, put the copy at `/var/lib/hub/hub.db` (owner
`hub`, mode 600), delete `hub.db-wal` and `hub.db-shm`, `systemctl start hub`.

## Open

- Morning time is a placeholder; the first scheduled runs (22:30 on 2026-12-18, 09:00 after) are not yet observed.
- No decision record yet for the stack and for leaving the first plan (address, Agent SDK,
  Caddy): to be drafted as ADR-TBD.
- Rotate the Claude API key before 2027-06-15.
- Not tried end to end: an edit refused after reading a note under `_inbox/n8n/` (the parts
  are tested separately).
