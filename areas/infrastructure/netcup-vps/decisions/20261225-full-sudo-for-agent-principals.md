---
type: decision
id: ADR-0042
status: accepted  # accepted by Luis 2026-12-25 in session
impact: high
provenance: measured
device: netcup-vps
constrains: [sudo, claude-code, council, dev, luis]
stale: false
created: 2026-12-25T12:30:00Z
updated: 2026-12-25
last_verified: 2026-12-25
commit: pending
supersedes:
amends: [ADR-0039]
superseded_by:
tags: [decision, sudo, claude-code, agents, council, security]
---

# ADR-0042 — Full passwordless sudo for the agent principals; auto mode as the main guard

## Summary

`dev` gets `NOPASSWD: ALL` like `luis`. Every Claude Code agent on the host runs in auto mode, and only `ssh` and `git push` still prompt. A root-owned guard hook in the managed settings blocks lock-out and wipe patterns. This amends ADR-0039 §2, which gave `dev` no sudo and `luis` password sudo.

Accepted by Luis on 2026-12-25 (`luis`): the changes of 2026-12-23 and 2026-12-25 stay.

## Context

[[20261018-single-operator-rebuild|ADR-0039]] §2 gives `dev` no sudo beyond the `n8nctl` wrapper, and its threat table answers "Injected `dev` session can `sudo`?" with **No**. `luis` has had `NOPASSWD: ALL` since 2026-10-23, already against ADR-0039 (see the warning in [[areas/infrastructure/netcup-vps/_index|the device index]]).

In practice, dev sessions had to hand every root step back to Luis, for example `sudo bash ~dev/code/hub/deploy/setup.sh`. On top of that, `luis` and `dev` both had `sudo`, `systemctl`, `nft` and `rm` in their `ask` lists, `sys` ran in permission mode `default`, and the dev agents ran in `acceptEdits`. So almost every command waited for Luis.

Luis's position (2026-12-23 and 2026-12-25, `luis`): dev must be able to work across the whole server and run sudo, and he should be asked as little as possible. If auto mode decides a command needs him, that's fine. He accepts the risk because the netcup VNC console is always available and he takes regular snapshots and restic backups.

## Decision

Give `dev` full passwordless sudo (`/etc/sudoers.d/dev-all`), run every Claude Code agent in auto mode, and limit `ask` to `ssh` and `git push`. Keep the managed deny list, the deny rules for secrets and the council write scopes, and block catastrophic shell patterns with one root-owned guard hook for every user.

What is in place (`measured` 2026-12-25):

- `/etc/sudoers.d/dev-all`: `dev ALL=(ALL) NOPASSWD: ALL` (root, 0440, `visudo -c` clean). `/etc/sudoers.d/dev-n8nctl` was removed the same day as redundant (backup in `/root/claude-rollout-backup-2026-12-25-dev-n8nctl`); `/usr/local/sbin/n8nctl` stays as a shortcut, run with `sudo n8nctl …`.
- `luis` keeps `NOPASSWD: ALL` (`/etc/sudoers.d/luis-nopasswd`, since 2026-10-23). This record makes it policy; ADR-0039's password sudo for `luis` no longer applies.
- `MODE=auto` in every `claude-agent` env file (`luis`: `sys`; `dev`: `vault`, `dev`, `dev-hub`), plus `defaultMode: auto` in both users' settings.
- `ask` = `Bash(ssh *)`, `Bash(git push *)` for both users. This comes from council 0.1.6, whose fragment was reduced to match, so the installer doesn't put the old rules back and the nightly drift check passes.
- `/etc/claude-code/managed-settings.json` keeps its 18 deny rules and adds a `PreToolUse` Bash hook, `/usr/local/lib/claude-code/guard.sh` (root:root 0755). It blocks `tailscale down|logout`, stopping, disabling, masking or killing `ssh`/`sshd`/`tailscaled`, `nft flush|delete ruleset|table`, `ufw disable|reset`, recursive `rm` of `/` and top-level directories or a home directory, `userdel`/`deluser`, `passwd` for root/luis/dev, `mkfs`, `wipefs`, `dd of=/dev/…`, redirects to block devices, `git push --force|-f`, recursive `chmod`/`chown` on `/etc`, `/usr`, `/srv` or `/home`, and redirects into `/etc/sudoers`. dev's own per-user guard hook was removed, since the managed one replaces it.

## Alternatives Considered

1. **Narrow rules for root-owned wrappers, like `n8nctl`** — the only option with a real limit, because `dev` can't change what runs as root. Rejected: every new root task needs a new wrapper and a sudoers line from Luis, which is exactly the friction this decision removes.
2. **A narrow rule on a script `dev` owns** (e.g. `NOPASSWD: /usr/bin/bash ~dev/code/hub/deploy/setup.sh`) — rejected as equivalent to full sudo, because `dev` can edit the script first, while adding none of the convenience.
3. **Keeping `sudo` in `ask` with full sudo** — rejected: one prompt per root command, which is the status quo.

## Consequences

### Positive

- dev sessions can install, deploy and administer without handing commands back. Luis is asked for `ssh` and `git push`, and when auto mode judges a command risky.
- One guard for every user, root-owned and loaded from managed settings, instead of a copy in dev's home that dev could edit.

### Negative

- **A prompt-injected or misbehaving `dev` session can become root.** ADR-0039's containment for `dev` is gone. Everything that limits agents is now Claude Code (auto mode, the managed deny rules, guard.sh, the council `scope.py` scopes), and a root session could switch all of it off. These are seatbelts against accidents, not walls against an attacker.
- The root-owned protections in the vault (`.claude/` as `root:vault`, the git hooks in `/var/lib/vault-git`) no longer stop `dev` at the kernel level.
- Recovery depends on the netcup VNC console, snapshots and restic. The guard only catches the obvious lock-out commands. A bad sshd config, PAM change or netplan file can still lock the host.
- Any other tool running as `luis` or `dev` inherits root without Claude Code's checks. For example, `perplexity connect` (installed 2026-12-25) would let Perplexity's cloud agent run commands here.

### Not decided here

Merging `luis` and `dev` into one user is a consideration, not part of this decision. Luis chose on 2026-12-25 not to implement it yet. It would touch the `mcpread` bind mount and ACL on `~dev/code`, the agent units and env files, Claude and Codex logins, deploy keys, the `codex-bwrap` AppArmor profile, the managed-settings paths, `AllowUsers` and the drift check, so it needs its own plan and record. The service users (`n8n`, `mcpread`, `cronomcp`, `whoopmcp`, `hub`, `proton-bridge`, `cloudflared`) keep their separation.

## Revisit when

A dev session takes untrusted input at scale (mail, web pages, public endpoints) without review, after any incident where an agent changed something as root unintentionally, or when ADR-0039 is next amended.
