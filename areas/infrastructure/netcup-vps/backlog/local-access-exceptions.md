---
type: backlog-item
status: active
priority: medium
device: netcup-vps
projects: [personal-hub]
tags: [backlog, security, containment, trust-model, mcp]
created: 2026-12-18
updated: 2026-12-18
commit: pending
---

# local-access-exceptions

> [!NOTE] Summary
> Proposal, not a decision. On 2026-12-18 the personal hub's account was let through the
> loopback fence to the vault gateway: the first exception to "only root and `mcpread`".
> I (Luis) said in that session that some of the fences cost more productivity and
> function than they buy, and asked for a way to grant more such exceptions on purpose
> rather than one by one in the middle of a build. This note proposes the test an exception
> has to pass and lists the candidates. Accepting it means a decision record (ADR-TBD).

## What happened

The hub's agent needed the vault. Three ways were on the table: put `hub` in the `vault`
group (direct file access, no tool policy in between), give the hub its own vault server,
or let `hub` talk to the existing gateway. The third was chosen: one firewall rule, the
gateway's policy stays in force, and the hub narrows the tool list further. Details:
[[mcp-endpoint]] (amended 2026-12-18) and [[hub-service]].

## Proposed test for an exception

An account may be let through a fence when all of these hold:

1. **One account, one target.** The rule names a single service account and a single port or
   path, never a group and never "loopback".
2. **The account is not a shell.** It is a `nologin` service whose code is root-owned in
   place, so the exception cannot be used by whatever runs as `dev`.
3. **What passes is still limited somewhere.** Either the target has its own policy, or the
   calling service offers its agent a fixed tool list. Not both absent.
4. **Writes can be taken back.** An undo copy, a trash folder or a snapshot exists for
   whatever the exception lets the account change.
5. **Strangers' text cannot steer it.** If the account's agent reads mail, web pages or
   automation input, the exception is unusable in that turn, by code.
6. **One line to remove it,** written down next to the rule, and the rule has a counter.
7. **Reviewed before install,** by an independent pass, as every hub feature was.

## Candidates

| Exception | What it would give | What it risks | Suggested by the build session (not yet my view) |
|---|---|---|---|
| Hub agent may delete, move and rename vault notes | Tidying by dictation; today that needs a Claude Code session | A wrong or steered instruction loses notes. `delete-note` moves to `.trash`, so test 4 holds for delete; move and rename need an undo of their own | Delete first, when I miss it. Move and rename after their undo exists |
| `dev` may read the journals of the services it builds (`hub`, `proton-bridge`) | The coding agent sees why a deploy failed instead of asking me for screenshots | Logs can contain mail subjects or addresses. Fails test 2: `dev` is a shell account | Narrow form only: a root-owned script that prints the last lines of named units with addresses masked, runnable by `dev` |
| `dev` may trigger the hub's own install | No more "run this command" round trips for every feature | The largest step: it lets code written by an agent become the running service without me. Fails test 2 | Not as sudo. Possible form: `dev` files a request, I approve it from the phone, a root unit runs the fixed script. Needs its own decision |
| `dev` may clean up its own scratch folders under `/home` and `/tmp` | Test data no longer piles up until I delete it | The guard hook refuses recursive deletes there on purpose | Narrow the hook to allow paths under `~dev/.cache` and the session scratch folder |
| GitHub CLI for `dev`, limited to creating private repositories and deploy keys | New repositories get a remote without me | A token on the only machine with a public address (ADR-0027's concern) | Keep per-repository deploy keys (ADR-0034); I create the repository and the key |
| Hub may reach further local services (n8n, a future bank or contacts connector) | More sources for the agent | Each is a new target; n8n input is untrusted by definition | Case by case under the test above |

## Next action

Decide whether the test above is the rule. If yes: draft the decision record, then take the
candidates one at a time, each with its own review.
