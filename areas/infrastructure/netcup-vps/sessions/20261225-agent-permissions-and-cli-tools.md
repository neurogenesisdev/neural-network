---
title: "Session 2026-12-23/25: agent permissions loosened, council 0.1.6, four agent CLIs"
type: session
provenance: measured
device: netcup-vps
created: 2026-12-25
updated: 2026-12-25
tags: [session, claude-code, sudo, council, agents, tooling]
---

# 2026-12-23/25: agent permissions loosened, council 0.1.6, four agent CLIs

Run from the `sys` lane (luis) on Luis's go. Luis ran every step that touches a file under the managed deny list (`~/.claude/settings.json`, council install, `/etc/claude-code/`) himself, from scripts the session wrote. Decision: [[../decisions/20261225-full-sudo-for-agent-principals|ADR-0042: full sudo for agent principals]], accepted by Luis the same day.

## End state (`measured` 2026-12-25)

- `dev` has `NOPASSWD: ALL` (`/etc/sudoers.d/dev-all`). `luis` has had it since 2026-10-23.
- Every `claude-agent` instance runs in `MODE=auto` (`sys`, `vault`, `dev`, `dev-hub`), and both users' settings have `defaultMode: auto`.
- `ask` contains only `Bash(ssh *)` and `Bash(git push *)` for `luis` and `dev`.
- Managed settings: 18 deny rules, unchanged, plus a `PreToolUse` Bash hook, `/usr/local/lib/claude-code/guard.sh` (root:root 0755). dev's own guard hook is gone, and its backup is `~dev/.claude/hooks/guard.sh.bak`.
- Council 0.1.6 is installed for both users. `vault-drift.service` was run by hand at 12:09: `Result=success`, `check: OK (0.1.6)`.
- `/opt/infra-tools` pushed to `origin/main` (`bc8cada..339204b`) after Luis gave `infra-tools-deploy` write access; the first push was refused because the key was read-only. The four commits: `95580be` (from earlier), `5e57d08` (0.1.5, which had never been committed), `2ef2427` (0.1.6) and `339204b` (`netcup-vps/claude-managed/`: managed settings, guard hook and `test-guard.sh`, 19 cases, passing against source and installed copy).
- Agent CLIs for both users: Claude Code (2.1.357 luis / 2.1.358 dev), Perplexity CLI 2026.12.23, Antigravity CLI `agy` 1.6.4 (for Gemini Neon) and Codex 0.180.0 (for Astra; dev's copy was 0.163.0). Sign-in for each is still for Luis to do.
- Snapshot `pre-dev-sudo-2026-12-23` in the netcup SCP was taken before the change. The script backup is under `/root/claude-rollout-backup-<date>/`.

## What was actually causing the prompts

- **`sys` ran in `MODE=default`**, so every tool call prompted. This was the biggest source, bigger than dev's sudo.
- **`MODE=` in the agent env file overrides `defaultMode` in settings.json.** `claude-agent-run` passes it as `--permission-mode`. dev had `defaultMode: auto`, but `dev-hub` ran in `acceptEdits` anyway.
- **`ask` beats `allow`.** An allow rule for sudo can't override `Bash(sudo *)` in `ask`. The rule has to come out.
- dev's old `guard.sh` never prompted. It only blocked, and it wasn't behind any approvals.

## Dead ends and corrections

- **The guard file disappeared from the session scratchpad between messages**, so the first `install` failed with "cannot stat". It was rewritten to `~luis` and installed from there. Files meant for Luis to install go somewhere durable.
- **`sudo -u dev systemctl --user …` fails** without `XDG_RUNTIME_DIR`. Use `systemctl --user --machine=dev@.host …`.
- **`sudo -u dev sh -c '…install.sh'` failed with `claude not found`.** A non-login shell has no `~/.local/bin` on its PATH. Pass `env PATH=/home/dev/.local/bin:…`, the same as `drift-check.sh`.
- **The drift check would have failed both users that night.** `install.sh --check` requires every `ask` rule in the fragment to appear in each user's settings, and the merge only ever adds rules. The fix had to go into the source as council 0.1.6, not into one account. Perplexity CLI found this. Its other claim, that the sysadmin agent was "denied", was wrong: `Agent(sysadmin)` only blocks starting it as a subagent.
- **The guard matches the whole command text, heredocs included.** Writing `test-guard.sh` through a Bash heredoc was refused, because its test strings contain the blocked patterns. Files like that are written with the editor tool. That's working as intended, but worth knowing.
- **The first guard draft blocked too much and too little.** The original regex let `rm -rf /` and `rm -fr` through, but blocked `rm -rf /home/dev/code/…/node_modules`. The managed version was tested against both sets of cases.

## Open

- Done 2026-12-25: Luis accepted the draft as ADR-0042; ADR-0039 has an "Amended 2026-12-25" line covering NOPASSWD for `dev` and `luis`; the allocator's next free number is ADR-0043. `/etc/sudoers.d/dev-n8nctl` was removed (backup in `/root/`); `sudo -l -U dev` shows only `(ALL) NOPASSWD: ALL`, and `sudo n8nctl status` still works as dev.
- Cronometer and WHOOP connectors: claude.ai reported 502 for both at session start; minutes later both public hostnames answered 200 and `cloudflared-mcp` had logged no errors that day. Cause unknown; Luis chose to note it and ignore it unless it recurs (recorded in ADR-0043's amendment).
- Backups checked 2026-12-25 (`measured`): `restic-b2` ran 00:22 with success (111 snapshots in the repo, no `forget` from the host by design — pruning is a laptop step with the separate key, see [[restic-b2-backup]]); `restic-b2-stale`, `hub-backup`, `n8n-db-dump` and `vault-autocommit` all succeeded today; the monthly `restic-b2-check` last ran 2026-12-01 and runs next 2027-01-01.
- Considered, not implemented on Luis's call: merging `luis` and `dev`. Needs its own plan and record (see ADR-0042, Not decided here).
- `perplexity connect` would give Perplexity's cloud agent root through `luis` or `dev` (see the ADR-0042 consequences). It hasn't been run.
