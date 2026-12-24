---
title: "Update software: which tool owns which package"
type: runbook
provenance: measured
device: arch-thinkpad
stale: false
last_verified: 2026-12-24
commit: pending
created: 2026-12-24
tags: [runbook, pacman, packages, claude-desktop, claude-code]
---

# Update software: which tool owns which package

**Not an incident runbook.** Entered when something on the machine is out of
date and the question is *which tool updates it*. Software here arrives through
three channels, and the wrong tool for a channel either does nothing or
partially upgrades the system. The first move is always to find the channel.

All commands run as `luiswg`, never from a root shell (`paru` refuses, and a
root-built AUR package is a known failure mode).

## 1. Find the channel

```sh
pacman -Qi <name>        # installed version, Packager, Install Date
pacman -Qo <path>        # which package owns a file; "not owned" = channel 3
pacman -Qm               # every foreign (AUR / locally built) package
pacman -Qn               # every official-repo package
```

The `Packager` field is the tell (*measured* 2026-12-24, `pacman -Qi
claude-desktop`): **`Unknown Packager`** means built on this machine, so AUR.
An Arch developer's name and `Validated By : Signature` means official repo.

| Channel | How to recognise | Updated by |
|---------|------------------|------------|
| Official repo | `pacman -Qn` lists it; Packager named | `paru -Syu` (full upgrade only, see §4) |
| AUR | `pacman -Qm` lists it; `Unknown Packager` | `paru -S <name>` alone, or as part of `paru -Syu` |
| Outside pacman | `pacman -Qo` says not owned | The tool's own updater, §3 |

*Measured* 2026-12-24: 16 foreign packages, among them `claude-desktop`,
`whisrs-git`, `visual-studio-code-bin`, `spotify`, `mullvad-vpn-bin`,
`paru`, `yay-bin`. Two `-debug` leftovers (`yay-bin-debug`,
`libirecovery-debug`) could be removed with `paru -Rns`.

## 2. See what is outdated, and what the newest version is

```sh
paru -Qu                 # repos + AUR, no sync, nothing changes
paru -Qua                # AUR only
checkupdates             # repo only, safe: uses a copy of the sync db (pacman-contrib)
paru -Si <name>          # AUR: Version, Maintainer, Last Modified, AUR URL
pacman -Si <name>        # official repo version
```

`paru -Qu` output, *measured* 2026-12-24:

```
claude-desktop 19.39161.4-1 -> 19.56994.1-1
whisrs-git 0.3.0.r0.g4f81dc3-1 -> latest-commit
yay-bin 13.1.0-1 -> 13.1.1-1
```

**`-git` packages always show `latest-commit`.** `paru.conf` has `Devel` set
(*measured*, `/etc/paru.conf`), so paru lists VCS packages as outdated whenever
upstream has a new commit, which is nearly always. Rebuild `whisrs-git` when a
feature is wanted, not on every sync; say `n` to it in the `-Syu` prompt
otherwise.

The AUR page itself (`https://aur.archlinux.org/packages/<name>`) has the
comments; that is where "new version broke X" appears first.

## 3. Claude Desktop, specifically

`claude-desktop` is an AUR package by a community maintainer (`diazkev314`,
*measured* `paru -Si` 2026-12-24), not an Anthropic package. Its PKGBUILD
fetches Anthropic's official build and repackages it.

```sh
paru -Qu | grep claude-desktop      # is there one
paru -S claude-desktop              # rebuild and install just this one
```

When paru offers the PKGBUILD diff, the two lines that matter are the source
URL (still Anthropic's own host) and that the checksum changed alongside
`pkgver`. Skipping the review is reasonable once the maintainer is familiar;
read it fully the first time a *new* maintainer name appears. Relaunch the app
afterwards; no service is involved.

Do not confuse it with **Claude Code**, the CLI. That is channel 3:

- Real binary: `~/.local/share/claude/versions/<ver>`, symlinked from
  `~/.local/bin/claude`, which `/usr/local/bin/claude` symlinks to in turn
  (*measured* `ls -l`, 2026-12-24). `pacman -Qo` does not own it.
- Update: `claude update` (self-updater; `claude update --help`).
- Check: `claude --version`.

## 4. Other things outside pacman

*Measured* 2026-12-24, `ls ~/.local/bin /usr/local/bin`:

| Binary | What | Update path |
|--------|------|-------------|
| `~/.local/bin/claude` | Claude Code | `claude update` |
| `~/.local/bin/b2`, `b2v3`, `b2v4` | Backblaze CLI | Re-download; `b2 version` |
| `~/.local/bin/devbox`, `dots`, `h`, `inbox-sync`, `vault-push` | Own scripts | Not updates; edit in place |
| `~/.local/bin/idevicerestore` | Built from source | Rebuild |
| `/usr/local/bin/apparmor-reenforce`, `restic-*` | Own scripts | Edit in place |

`flatpak list --app` was empty (*measured* 2026-12-24).

## 5. Rules

1. **Never partial-upgrade the repos.** `pacman -Sy <pkg>` without `-u` mixes a
   new sync database with old libraries. Either `paru -Syu` everything or touch
   nothing. A lone `paru -S <aur-pkg>` is fine: it rebuilds one package against
   the libraries already installed.
2. **Read `https://archlinux.org/news` before `-Syu`** after more than a couple
   of weeks; manual-intervention notices land there and nowhere else.
3. **A full `-Syu` touches the boot chain** (kernel, systemd, sbctl hook). It
   fires the UKI rebuild and signing hooks; if the next boot fails,
   [[bootloader-reinstall]] and [[tpm2-reenroll]] are the pages. Snapper takes
   a pre/post snapshot on every pacman transaction (*measured* 2026-12-24: `snap-pac` 3.0.1, hooks `05-snap-pac-pre`, `zz-snap-pac-post`, `zz-sbctl` in `/usr/share/libalpm/hooks/`), so the rollback exists
   before you start.
4. One outdated AUR package with an unclear build failure: read the AUR
   comments before retrying.
