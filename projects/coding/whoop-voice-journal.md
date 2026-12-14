---
type: project
status: active
created: 2026-12-14T00:00:00Z
updated: 2026-12-14T00:00:00Z
area: "[[areas/health/_status|health]]"
due:
tags: [project, coding, mcp, claude-ai]
---

# WHOOP voice journal

> [!NOTE] Summary
> Dictate the day's journal to the Claude app on the phone and have it filled in in WHOOP, and
> let an agent read and write the rest of my WHOOP data. Works since 2026-12-14 through a
> self-hosted custom connector. This card owns purpose and links; how the
> server is run is in [[whoop-mcp]].

## Goal

The daily WHOOP journal takes one dictated sentence in the Claude app on the Pixel. The same
connector lets an agent read recovery, sleep, strain and workouts, and log activities, lifts
and weight when asked.

## How it works

- WHOOP's official API is read-only and has no Journal endpoint.
- An unofficial MCP server (thebriangao/totem) on netcup-vps talks to the private API the
  WHOOP app uses. It becomes the claude.ai custom connector
  `https://mcp-whoop.neurogenesis.dev/mcp`, so the phone app has it too.
- Journal entries are merged into the day: only the behaviours named change. Custom
  behaviours, amounts and times are supported.
- All write tools are enabled (Luis, 2026-12-14). The project instructions let journal
  entries through directly and make every other write show a preview first.

## Success Criteria

- [x] claude.ai can read WHOOP data and add a behaviour to the journal (2026-12-14: sleep
  summary read, Nicotine logged and seen in the WHOOP app).
- [ ] The same by voice from the Pixel.
- [ ] A usual day is logged in one message, without a catalog lookup.

## Tasks

### Next Actions

- [ ] Test dictation on the Pixel.
- [ ] Fill the staples list in the project instructions with behaviour ids.

### Waiting For

- [ ]

## Resources

- [[whoop-mcp]] — server runbook, kill switch, open items
- [[cloudflare-tunnel-mcp]] — how the connector is published
- [[cronometer-voice-logging]] — the sibling connector this one copies
- Bundle: `/home/dev/code/whoop-mcp-deploy/`

## Log

### 2026-12-14

- Researched: official API has no Journal and no writes; journal writes exist only in
  community servers on the private app API. WHOOP's own app has had voice journal logging
  since spring 2026, which is the no-build alternative.
- Looked for accounts banned over unofficial API use: none found (general web search, a
  Reddit-targeted search, totem's five issues and its docs). WHOOP's terms allow action
  against such accounts, and WHOOP tightened its login in October 2026, which broke every
  unofficial client until totem 2.0.0. Accepted for personal use (Luis, 2026-12-14).
- Chose totem over the teslashibe fork: its journal write merges where the fork's replaces
  the whole day, it logs in through WHOOP's own page, and it has OAuth for claude.ai built in.
- Wrote the deploy bundle. Built and started the patched server in a scratch folder under
  Node 24.24.0: health, OAuth metadata and the 401 on `/mcp` all answer; it binds loopback.
- Deployed: Luis ran `setup.sh` and `tunnel.sh`, pushed the WHOOP login from arch-thinkpad
  and added the connector. First attempt used the URL without `/mcp` and failed.
- First use in claude.ai: last night's sleep read correctly; Nicotine logged. Claude filed a
  04:45 entry under Dec 13 and chose the time itself from the 04:50 sleep start. The project
  instructions now say a journal day runs up to that night's sleep, and that times and
  amounts are only passed when stated.
- Confirmed in the WHOOP app: Nicotine is in the Dec 13 journal. The app's time slider for
  that journal runs past midnight to bedtime, which matches the date rule. Rules 4 and 6 are
  in the Claude project (Luis).
