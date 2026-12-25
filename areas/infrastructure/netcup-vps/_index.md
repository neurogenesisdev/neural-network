---
type: index
device: netcup-vps
updated: 2026-12-25
tags: [index]
---

# netcup-vps

netcup RS 1000 G12, Nuremberg. The phone-first operator host: Claude Code runs here as `dev`, the vault lives at `/srv/vault` through Obsidian Sync, and n8n runs as its own user. Rebuilt 2026-10-18 under [[20261018-single-operator-rebuild|ADR-0039]] (checklist: [[rebuild-2026-10]]); the vault layout, permission tiers and agent council come from [[adr-0040-vault-merge-and-agent-council|ADR-0040]].

**Provenance:** everything below is `measured` on 2026-10-25 from a `luis` session with sudo, unless marked otherwise. This host has no collector, so these are dated observations, not continuous verification (see [[netcup-collector]]).

> [!IMPORTANT] The only route in is the tailnet, plus the netcup VNC console.
> nftables input policy is `drop`; only UDP 41641 and `tailscale0` are accepted. `nftables.service` staying enabled is load-bearing and only re-checked by hand — [[20260831-sshd-binds-wildcard-nftables-is-the-control|ADR-0029]].

## Host

| | |
|---|---|
| OS | Ubuntu 26.04.1 LTS (`resolute`), kernel 7.0.0-38-generic |
| Ubuntu Pro | Attached (free personal). `esm-apps`, `esm-infra` and `livepatch` enabled; Livepatch running. snapd is installed only for `canonical-livepatch` |
| Updates | `unattended-upgrades` with the release, security and both ESM security origins |
| Packages | Third-party apt sources: Tailscale (`tailscale.list`) and, since 2026-11-06, the **xtradeb PPA** for Chromium as a deb, not the snap. Source `/etc/apt/sources.list.d/xtradeb-apps.sources` (`resolute`), keyring `/etc/apt/keyrings/xtradeb-apps.gpg`, fingerprint `5301FA4FD93244FBC6F6149982BB6851C64F6880` (matches Launchpad and keyserver.ubuntu.com). Two pins: `/etc/apt/preferences.d/xtradeb-apps` keeps the whole PPA at 1 and only `chromium*` at 500; `/etc/apt/preferences.d/no-chromium-snap` holds Ubuntu's snap stubs (`chromium-browser` and siblings) at −1. Installed `chromium` 156.0.8078.73 at `/usr/bin/chromium`; only `chromium` and `chromium-common` come from the PPA. It serves the headless DevTools MCP lane only. Claude in Chrome runs in the laptop's Chrome and connects over Anthropic's bridge, so the server needs no display or extension. Fonts for headless rendering (2026-11-06, from Ubuntu): `fonts-dejavu-core`, `fonts-noto-core`, `fonts-noto-mono`, `fonts-crosextra-carlito` and `fonts-crosextra-caladea` (metric stand-ins for Calibri and Cambria); `fc-match sans-serif` gives Noto Sans |
| sudo | sudo-rs 0.2.13 |
| Hardware | 4 vCPU, 7.7 GiB RAM, 256 GB virtio disk, 3.9 GiB zram swap |
| Disk | BIOS/GPT. ext4 `/boot` on `vda2`; btrfs on `vda3` with seven subvolumes: `@`, `@home`, `@srv`, `@containers`, `@log`, `@cache`, `@snapshots`. **No full-disk encryption, by design** — [[20260830-no-luks-on-always-online-vps\|ADR-0021]] |
| Network | systemd-networkd, static dual-stack; `systemd-resolved` with the stub `resolv.conf` |
| Tailscale | 1.104.1, node `netcup-vps` = `<TS_IPV4>`. **Version-held** (`apt-mark hold`, 2026-10-29). `tailscale serve` exposes `https://netcup-vps.<tailnet>.ts.net:8443` → `127.0.0.1:5678` (n8n), tailnet only. **Funnel on 443** (since 2026-10-29): six path mounts only (`/mcp`, `/register`, `/authorize`, `/token`, two `/.well-known/oauth-*`) → `127.0.0.1:8422`, the claude.ai vault connector — [[mcp-endpoint]] |
| Cloudflare Tunnel | Since 2026-12-13 (`measured` from a `dev` session): `cloudflared` 2026.12.0 from Cloudflare's apt repo (`/etc/apt/sources.list.d/cloudflared.list`, a third third-party source; not held), tunnel `netcup-mcp`, `cloudflared-mcp.service`. Publishes `https://mcp-cronometer.neurogenesis.dev` → `127.0.0.1:8432` and, since 2026-12-14, `https://mcp-whoop.neurogenesis.dev` → `127.0.0.1:8440`. **A second public ingress path**, outbound-only from the host, so the nftables input policy is unchanged — [[cloudflare-tunnel-mcp]], decision draft [[adr-tbd-cloudflare-tunnel-for-claude-connectors\|ADR-TBD]] |
| SSH | Port 22 on the wildcard (ADR-0029), keys only, `PermitRootLogin no`, `AllowUsers luis dev`; config in `/etc/ssh/sshd_config.d/10-hardening.conf`. Host key fingerprints: [[ssh-lockout-recovery]] |
| Outer ring | netcup panel firewall policy `tailnet-only` — `inherited-unverified`, not rechecked since the rebuild ([[areas/infrastructure/netcup-vps/runbooks/panel-firewall-outer-ring|panel firewall runbook]]) |

## Principals

| User | uid | Groups | Login | What it is for |
|---|---|---|---|---|
| `luis` | 1000 | `sudo`, `vault` | SSH (password set) | Admin. Owns `/srv/vault`, runs Obsidian Sync and the `sys` Remote Control host, owns `/opt/infra-tools`. Node 22 via mise |
| `dev` | 1001 | `vault` | SSH (password locked) | The coder. Two permanent Remote Control agents (`vault`, `dev`) plus on-demand ones (since 2026-10-28), Codex, repos under `~dev/code`. **Full passwordless sudo since 2026-12-25** (`dev-all`, below; `measured`), before that no general sudo. Node 22 via mise; mise shims on `PATH` for non-interactive shells from `~/.zshenv` (added 2026-10-23) |
| `n8n` | 1002 | — (not in `vault`) | nologin | n8n and its Postgres as rootless podman Quadlets |
| `mcpread` | 1003 | `vault` | nologin | The claude.ai vault connector (since 2026-10-28): read/write `/srv/vault`, read-only `/srv/vaults/code`, both behind an access policy. No sudo, no Claude Code login, own slice (1G), egress fenced by `skuid` — [[mcp-endpoint]] |
| `cronomcp` | 985 | — (not in `vault`) | nologin | The claude.ai Cronometer connector (since 2026-12-13): `cronometer-mcp.service` on `127.0.0.1:8430` and `cronometer-auth.service` on `127.0.0.1:8432`. No sudo, no slice, no egress or loopback fence yet — [[cronometer-mcp]] |
| `whoopmcp` | 983 | — (not in `vault`) | nologin | The claude.ai WHOOP connector (since 2026-12-14): `whoop-mcp.service` on `127.0.0.1:8440`, with its own OAuth sign-in and a private Node 24 in its home. No sudo, no slice, no egress fence yet — [[whoop-mcp]] |
| `hub` | 982 | — (not in `vault`) | nologin | The personal hub (since 2026-12-17): `hub.service`, no network port, reached through `tailscale serve` on 8444 inside the tailnet. May connect to the vault gateway on `127.0.0.1:8420` (firewall rule, since 2026-12-18). No sudo — [[hub-service]] |
| `proton-bridge` | 981 | — | nologin | Proton Mail Bridge for the hub (since 2026-12-18): `proton-bridge.service`, IMAP on `127.0.0.1:1143` only, sending port blocked — [[hub-service]] |
| `cloudflared` | 984 | — | nologin | Runs the tunnel `netcup-mcp` (since 2026-12-13). No home — [[cloudflare-tunnel-mcp]] |
| `root` | 0 | | locked | No SSH. Console access goes through `luis` |

All four users linger. Subuid/subgid ranges: `luis` 100000, `dev` 165536, `n8n` 231072 (65536 each).

### sudo rules (`/etc/sudoers.d/`)

| File | Rule |
|---|---|
| `dev-all` | `dev ALL=(ALL) NOPASSWD: ALL` — added 2026-12-25 (file dated 2026-12-23), root 0440, `visudo -c` clean (`measured` 2026-12-25). Decision: [[20261225-full-sudo-for-agent-principals\|ADR-0042]], accepted 2026-12-25 |
| ~~`dev-n8nctl`~~ | Removed 2026-12-25 as redundant under `dev-all` ([[20261225-full-sudo-for-agent-principals\|ADR-0042]]); backup `/root/claude-rollout-backup-2026-12-25-dev-n8nctl`. The wrapper `/usr/local/sbin/n8nctl` stays (root 755: `status`, `restart`, `stop`, `start`, `logs [n]` on n8n's user `n8n.service`); dev runs it as `sudo n8nctl …` (`measured` 2026-12-25) |
| `luis-nopasswd` | `luis ALL=(ALL:ALL) NOPASSWD: ALL` — added 2026-10-23 |
| `README` | Package default, no rules |

Plus the stock `%sudo ALL=(ALL:ALL) ALL` in `/etc/sudoers`.

> [!WARNING] `luis-nopasswd` contradicts ADR-0039 §2
> ADR-0039 gives `luis` **password** sudo and rules out NOPASSWD, because `luis` runs the long-lived `ob sync` process. Since 2026-10-23 every process running as `luis` — `ob sync`, the `claude-rc-sys` sessions — can become root without a prompt. Either amend ADR-0039 or remove the file.
>
> Amended 2026-12-25: `dev-all` contradicts ADR-0039 §2 too (`dev`: no sudo; "Injected `dev` session can `sudo`? No"). Every dev session, including on-demand agents and Codex, can now become root without a prompt. Both deviations are covered by [[20261225-full-sudo-for-agent-principals|ADR-0042: full sudo for agent principals]].
>
> Amended 2026-12-25: Luis accepted ADR-0042, and ADR-0039 carries an "Amended 2026-12-25" line. NOPASSWD for `luis` and `dev` is now policy, not drift.

## systemd units

### System (custom, all enabled)

| Timer | Schedule | Runs |
|---|---|---|
| `restic-b2.timer` | daily, ±1 h | `/usr/local/bin/restic-b2 backup … / /boot /home /srv /var/log`, credentials via `LoadCredential=` from `/etc/credstore` — [[restic-b2-backup]]. Last success 2026-10-25 00:53 |
| `restic-b2-check.timer` | monthly | `restic check --read-data-subset=5%` |
| `restic-b2-stale.timer` | 09:00 | `/usr/local/bin/restic-b2-stale-check` |
| `vault-drift.timer` | 03:30 | `/usr/local/lib/vault-tools/drift-check.sh` — see [[#Vault]] |
| `vault-autocommit.timer` | hourly, ±5 min | `User=luis`: `vault-snap auto`, then `git push origin main` — see [[#Git history]] |
| `n8n-db-dump.timer` | 03:30 | `User=n8n`, nightly Postgres dump with a healthchecks ping |
| `n8n-alive.timer` | hourly | `User=n8n`, alive check with a healthchecks ping |
| `mcpread-alive.timer` | hourly, ±5 min | `User=mcpread`, `/usr/local/lib/mcpread/alive.sh`: the connector answers locally and over the public Funnel route, and the Funnel serves nothing else — [[mcp-endpoint]] |

Both n8n jobs run `/usr/local/lib/n8n/*.sh` through the healthchecks wrapper `/usr/local/lib/auto/hc-run.sh`. Every unit has `OnFailure=ntfy-alert@%n`, the system template that posts to ntfy (topic from `/etc/credstore`). The connector runs as `mcpread-gateway.service` (supergateway :8420) and `mcpread-auth.service` (OAuth, `127.0.0.1:8422`), with `srv-vaults-code.mount` (read-only bind of `/home/dev/code`). Other enabled services are the distribution's own plus `nftables`, `tailscaled`, `ssh`, `unattended-upgrades` and the Livepatch snap. No failed units.

### User units

| User | Unit | Working directory / does |
|---|---|---|
| `luis` | `obsidian-sync@vault.service` | `mise exec -- ob sync --continuous --path /srv/vault`, `Restart=always` |
| `luis` | `sync-watchdog.timer` (hourly) | `~/.local/bin/sync-watchdog`: unit active, and a heartbeat written to `_generated/sync-heartbeat.md` must show `Upload complete` within 60 s; otherwise restart Sync |
| `luis` | `claude-agent@sys.service` | `/srv/vault`, permission mode `auto` since 2026-12-25 (was `default`) — the admin lane. Installed 2026-10-28; `claude-rc-sys.service` (server mode, capacity 2) stays running until Luis switches over from SSH |
| `dev` | `claude-agent@vault.service` | `/srv/vault`, `auto` since 2026-12-25 (was `acceptEdits`) |
| `dev` | `claude-agent@dev.service` | `~dev/code`, `auto` since 2026-12-25 (was `acceptEdits`) |
| `dev` | `claude-agent@dev-hub.service` | `~dev/code` (the hub, `~dev/code/hub`), `auto` since 2026-12-25 (was `acceptEdits`), `EXTRA_ARGS=--chrome`. Memory drop-in 1536M/2G since 2026-12-17 (`claude-agent@.service.d/memory.conf`) |
| `dev` | `claude-agent@<base>-<topic>.service` | On demand: `cc-new <base> <topic> [dir]`, removed with `cc-rm` (e.g. `cc-new dev site ~/code/neurogenesis-dev`, `cc-new vault case /srv/vault/areas/admin`) |
| `n8n` | `n8n-db`, `n8n`, `n8n-network` | Generated from the Quadlets below |

Since 2026-10-28 (`measured`) the Remote Control hosts are **interactive** `claude --remote-control` sessions in tmux, one conversation per agent, visible live on phone, browser and SSH (`a <inst>` attaches). `claude-agent@.service` is `Type=forking` and runs `tmux -L <inst> new-session -d … ~/.local/bin/claude-agent-run <inst>`, one tmux server per agent, with `Restart=always`, `StartLimitBurst=5` per 600 s, `OnFailure=ntfy-alert@%n` (the per-user ntfy template), `MemoryHigh=800M`, `MemoryMax=1200M`. The runner sources `~/.config/claude-agents/<inst>.env` (`DIR`, `NAME`, `MODE`) and resumes the session in `~/.local/state/claude-agents/<inst>.sid`, which a SessionStart hook (`~/.local/bin/claude-agent-sid-hook`, in `~/.claude/settings.json`) rewrites on every start and `/clear`. tmux 3.6 moves each pane into its own `tmux-spawn-*.scope` outside the unit's cgroup, so the runner copies the unit's memory limits onto that scope. Shell helpers (`a`, `cc-ls`, `cc-new`, `cc-rm`, `cc-rc`) are in `~/.config/zsh/claude-agents.zsh`, sourced from `~/.zshrc`. The seven `claude-rc-*` units under `dev` are disabled; their files stay for rollback (`systemctl --user disable --now claude-agent@X && systemctl --user enable --now claude-rc-X`). Area `.claude/settings.json` agent assignments are unchanged and apply when an on-demand agent starts in that folder. Claude Code is 2.1.312 for `luis`, 2.1.310 for `dev` (2026-10-28). There is no `claude-update.timer`; Claude Code updates itself (`inferred`). No user timers under `dev`.

## n8n

Quadlets in `~n8n/.config/containers/systemd/`, podman 5.7.0, started by their `[Install]` sections:

- `n8n.network` — network `n8n`.
- `n8n-db.container` — `postgres:16-alpine` (tag, not digest), data in `~n8n/pgdata`, health check `pg_isready`, `DropCapability=ALL` with five added back.
- `n8n.container` — `ghcr.io/n8n-io/n8n`, pinned by digest. Data in `~n8n/data`, env from `~n8n/n8n.env`, `PublishPort=127.0.0.1:5678:5678`, `DropCapability=ALL`, `NoNewPrivileges`, `PidsLimit=512`. The only vault mount is `/srv/vault/_inbox/n8n` → `/vault/inbox`.

Secrets are podman secrets `n8n-db-password` and `n8n-encryption-key` (both also in KeePassXC). Rules for agents working on workflows: [[areas/infrastructure/netcup-vps/n8n/CLAUDE|n8n/CLAUDE.md]].

## Vault

`/srv/vault` is the `neural-network` vault on its own subvolume `@srv`, synced by `ob sync` as `luis`. Ownership is `luis:vault` throughout, with no `other` bits, except the top folder and `.claude/` (both `root:vault`, since 2026-10-28; see below).

**Permissions** ([[adr-0040-vault-merge-and-agent-council|ADR-0040]] §5, amended 2026-10-25): one tier. Every folder is `2770` and every file `0660`, with a default ACL `g::rwx`, so `dev` can create, edit, rename and delete anything in the vault — including the root, `.claude/`, `.obsidian/`, `_generated/` and every `CLAUDE.md`. Set by the tier script `/usr/local/lib/vault-tools/apply-tiers.sh`, identical to `vault/apply-tiers.sh` in infra-tools. The skeleton, protected and contract tiers were retired 2026-10-25.

What still stops agents from editing instruction files and protected trees is Claude Code, not the kernel: the deny rules in `/etc/claude-code/managed-settings.json` and the council's `scope.py` hook.

Amended 2026-12-25 (`measured`): with full sudo for `luis` and `dev`, the root-owned exceptions below no longer stop a dev session at the kernel level either. Agent guardrails are now auto mode (every `claude-agent` instance and `defaultMode` in both users' settings), `ask` limited to `ssh` and `git push` (council 0.1.6), the 18 managed deny rules, the council `scope.py` scopes, and a managed `PreToolUse` Bash hook, `/usr/local/lib/claude-code/guard.sh` (root:root 0755). The hook applies to every user and blocks lock-out and wipe patterns: sshd/tailscaled stop, `tailscale down`, `nft flush ruleset`, sudoers writes, recursive `rm` of top-level directories, `mkfs`, `dd of=/dev/…`, force push. Source: `netcup-vps/claude-managed/` in infra-tools (commit `339204b`), with `test-guard.sh` and install steps. Because the hook matches the whole command text, a heredoc that contains a blocked pattern is refused too. Session: [[20261225-agent-permissions-and-cli-tools]]. See [[20261225-full-sudo-for-agent-principals|ADR-0042]].

**Exception since 2026-10-28:** `/srv/vault/.claude` is `root:vault`, folders 2750 and files 0640 (the tier script's `ROOT_TREES`), so a `luis` session's project settings change only with sudo. The vault's top folder is `root:vault` 3770 (sticky), so nobody can rename `.claude` away, and group members can only rename or delete their own top-level entries (all of which belong to `luis`).

`n8n` gets traverse-only ACLs on the root and `_inbox/`, and `rwX` (plus default) on `_inbox/n8n/` only. `vault-drift.service` runs `apply-tiers.sh --check` nightly: every folder `2770`, every file `0660`, every owning-group ACL entry `rw`, and no `CLAUDE.md`/`AGENTS.md` outside its list. Then it runs the infra-tools council installer's `--check` as `luis` and `dev`, and confirms `managed-settings.json` exists. Clean on 2026-10-25 after the change.

### Git history

Since 2026-10-28 (`measured`; [[adr-0040-vault-merge-and-agent-council|ADR-0040]] §3, amended 2026-10-28) the server's git is the vault's source of truth. The repository is `/var/lib/vault-git`, outside the vault, so `/srv/vault` has no `.git`: `core.worktree=/srv/vault`, reftable refs, `core.sharedRepository=0660`, branch `main`, remote `origin` = `neurogenesisdev/neural-network` (private) via `github-vault`. `/etc/gitconfig` lists both paths as `safe.directory`.

- **Snapshot:** `vault-snap "<why>"` (`/usr/local/bin`), for any `vault` member, without sudo. It holds a lock (`state/snap.lock`), runs `git add -A` and commits as the calling user (`<user>@netcup-vps`). With nothing to commit it exits 0. Use `GIT_DIR=/var/lib/vault-git git …` to read history.
- **Push:** `vault-autocommit.timer`, see [[#System (custom, all enabled)]]. A failed push (for example, the remote has diverged) fails the unit, which sends an ntfy alert.
- **Hooks:** `core.hooksPath=/usr/local/lib/vault-git-hooks` (`root:root` 0755). There is one scanner, `secret-scan`, linked as `pre-commit` (staged additions) and `pre-push` (every commit in `origin/main..HEAD`). It blocks only secret shapes: private key blocks, Anthropic, OpenAI, AWS and GitHub tokens. `--no-verify` gets past `pre-commit`, but the push stops it; the timer's push never passes `--no-verify`. To remove a blocked commit: `git update-ref refs/heads/main <good>`, then `git reset`, then `sudo git … reflog expire --expire-unreachable=now --all && sudo git … gc --prune=now`.
- **Protection:** the top folder (2750), `config`, `HEAD` (0644) and `info/` are `root:vault`, so `dev` cannot change hooks or config, which would mean running code as `luis` on the next timer run. Only `objects/`, `reftable/`, `logs/` and `state/` are group-writable; the index is `state/index`, through a symlink. Config changes need `sudo git --git-dir=/var/lib/vault-git config …`.
- **Ignored:** `.obsidian/workspace*.json`, `.trash/`, `_generated/*` except `.keep` (the vault's `.gitignore`).
- **gc** is off (`gc.auto=0`) because it writes to the root-owned top folder. Run `sudo git --git-dir=/var/lib/vault-git gc` now and then; that also prunes the blob of anything the hook blocked.

Pre-merge copies kept until ≥ 2026-11-22 ([[vault-merge-2026-10]]): `/srv/vault.infra-docs-2026-10`, `/srv/neural-network.pre-merge`, `/srv/freelance-practice.pre-merge`.

## /opt/infra-tools

A clone of the private `neurogenesisdev/infra-tools` repository, owned by `luis`, on `main`. Level with `origin/main` again since 2026-12-25 (`measured`, push `bc8cada..339204b`), which carried four commits: `95580be` (apply-tiers single tier), `5e57d08` (council 0.1.5 and the apply-tiers root trees, deployed on 2026-12-18 but never committed), `2ef2427` (council 0.1.6) and `339204b` (`netcup-vps/claude-managed/`: managed settings and guard hook). It is the home of everything executable ([[adr-0040-vault-merge-and-agent-council|ADR-0040]] §4):

- `claude/` — the agent council (agents, skills, hooks, `install.sh`, evals, tests), version 0.1.6 since 2026-12-25. 0.1.6 reduces the fragment's `ask` to `ssh` and `git push`, so the installer no longer adds the old rules back and `--check` passes. Installed and checked clean for `luis` and `dev` (`vault-drift.service` run by hand at 12:09, `Result=success`).
- `vault/apply-tiers.sh` — the tier script above.
- `netcup-vps/claude-managed/` — since 2026-12-25: `managed-settings.json`, `guard.sh`, `test-guard.sh` and install steps for the host-wide Claude Code policy (see [[#Vault]]).
- `netcup-vps/build/` — `ubuntu-2604/` stage scripts and `n8n/` Quadlet sources. `netcup-vps/archive/` keeps the retired builds. `netcup-vps/collect/` holds only `gen-redact-map.sh`; there is still no collector.
- `arch-thinkpad/`, `finance/` — the laptop's collector and devenv, and the bank-statement parsers.
- `.githooks/` — the pre-commit redaction gate.

## Repositories and deploy keys

| Where | Repository | Key |
|---|---|---|
| `~dev/code/neurogenesis-dev` | `neurogenesisdev/neurogenesis-dev`, branch `main` | `site-deploy`, via SSH host alias `github-site` |
| `~dev/code/hub` | `neurogenesisdev/neurogenesis-hub` (private), branch `main` | `github-hub` deploy key with write access, via SSH host alias `github-hub` (since 2026-12-18) |
| `/opt/infra-tools` (as `luis`) | `neurogenesisdev/infra-tools` | `infra-tools-deploy`, via SSH host alias `github-infra-tools` |
| `/var/lib/vault-git` (as `luis`) | `neurogenesisdev/neural-network` (the vault) | `vault-deploy`, write, via SSH host alias `github-vault` (since 2026-10-28) |
| `~luis/src/obsidian-remote-mcp` | `neurogenesisdev/obsidian-remote-mcp` (private): the connector fork, branch `local/netcup` and tag `v1.5.0` | `obsidian-mcp-deploy`, write, via SSH host alias `github-obsidian-mcp` (since 2026-10-30) |

`~dev/code` holds only that one repository. Whether each key has write access on GitHub was not checked from here, with one exception: `infra-tools-deploy` was read-only until 2026-12-25 (`git push` refused with "The key you are authenticating with has been marked as read only"). Luis then gave it write access, and the push succeeded the same day (`measured`). Codex runs as `dev` with the AppArmor profile `/etc/apparmor.d/codex-bwrap`. Whether that profile still fits the newer build was not rechecked (`inherited-unverified`).

**Agent CLIs** (`measured` 2026-12-25), the same set for `luis` and `dev`: Claude Code 2.1.357 / 2.1.358, Perplexity CLI 2026.12.23 (`~/.local/bin/perplexity`, signed installer), Antigravity CLI `agy` 1.6.4 (`~/.local/bin/agy`, for Gemini Neon) and Codex 0.180.0 (npm under mise Node 22; dev's copy was 0.163.0). Perplexity and `agy` update themselves. The `agy` installer added a PATH block to `~luis/.zshrc` and `~luis/.profile`. Sign-in is still pending. `perplexity connect` hasn't been run, and it would give Perplexity's cloud agent root through sudo.

Playwright's Chromium is under `~dev/.cache/ms-playwright`; the system Chromium is in the Host table (Packages).

## Drift from the rebuild record

Things the runbook or ADR-0039 say that the host does not match, as of 2026-10-25:

- **sudo for `luis`** is passwordless (see the warning above).
- **sudo for `dev`** is full and passwordless since 2026-12-25; ADR-0039 said no sudo; resolved 2026-12-25 by [[20261225-full-sudo-for-agent-principals|ADR-0042]], which amends it. No longer drift.
- **No memory slices.** Runbook step 3.4 set `MemoryHigh`/`MemoryMax` for `dev` (6G/8G) and `n8n` (1.5G/2G); no `user-*.slice.d` drop-ins exist and both slices show `infinity`. The runbook also assumes 16 GB RAM; the host has 7.7 GiB.
- **No `claude-update.timer`** (runbook 5.3).
- **systemd-resolved is in use**; stage 2 planned a static `resolv.conf`.
- **Postgres is pinned by tag**, not digest.
- Small: `/etc/systemd/system/chronyd.service` is a dangling symlink (chrony removed, config files left); `claude-rc-site.service` has `Description=… (dev)`.

## Contents

| Folder | Contents |
|---|---|
| [[areas/infrastructure/netcup-vps/decisions/_index\|decisions/]] | Device ADRs, ADR-0021 through ADR-0042, plus drafts. The global allocator is [[_meta/decisions/_index\|_meta/decisions]] |
| [[areas/infrastructure/netcup-vps/runbooks/_index\|runbooks/]] | Procedures — the 2026-10 rebuild, rescue entry, SSH lockout, restic → B2, panel firewall |
| [[areas/infrastructure/netcup-vps/backlog/_index\|backlog/]] | Open and resolved items |
| [[areas/infrastructure/netcup-vps/sessions/_index\|sessions/]] | Working narrative, including the [[20261018-rebuild\|2026-10-18 rebuild]] |
| [[areas/infrastructure/netcup-vps/build/_index\|build/]] | Points at the scripts in infra-tools |
| `n8n/` | The `CLAUDE.md` contract for n8n work |
| state/ | **Does not exist.** No collector for this device |

## Redaction

Identifiers use the vault's placeholder convention; the mapping lives in a gitignored `redact.map`, generated by `infra-tools/netcup-vps/collect/gen-redact-map.sh` (where the map itself is kept was not rechecked: `inherited-unverified`).

| Token | Covers |
|---|---|
| `<SERVER_ID>` | netcup's `v2202…` server identifier and its `ultrasrv.de` hostname |
| `<NETCUP_IPV4>` / `<NETCUP_GW4>` | Public IPv4 and its gateway |
| `<NETCUP_IPV6>` / `<NETCUP_PREFIX6>` | Public IPv6 address and the routed /64 |
| `<PERMADDR_eth0>` | virtio NIC MAC |
| `<FSUUID_vda2>` / `<FSUUID_vda3>` | `/boot` and root filesystem UUIDs |
| `<MACHINE_ID>` | `/etc/machine-id` |
| `<TS_IPV4>` / `<TS_IPV6>` | This host's Tailscale addresses — enforced by the pre-commit hook |
| `<TS_IPV4_arch-thinkpad>` | Another device's Tailscale address, referenced from this folder |

The pre-commit hook does not catch the public IPv4 or hostname; tokenising them is discipline, not enforcement. SSH host key fingerprints are public by construction and stay unredacted in [[ssh-lockout-recovery]].
