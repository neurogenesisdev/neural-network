---
type: project
status: active
created: 2026-12-13T21:30:00Z
updated: 2026-12-25T11:28:00Z
area: "[[areas/health/_status|health]]"
due:
tags: [ project, coding, mcp, claude-ai, nutrition ]
---

# Cronometer voice logging

> [!NOTE] Summary
> Say what I ate to the Claude app on the phone and have it logged in Cronometer. Works since
> 2026-12-13 through a self-hosted custom connector. This card owns purpose and links; how the
> server is run is in [[cronometer-mcp]].

## Goal

Logging a meal takes one dictated sentence in the Claude app on the Pixel, with no typing and
no searching in the Cronometer app.

## How it works

- Cronometer has no public API, and an agent cannot reliably drive the app on the phone.
- An unofficial MCP server (rollecode/cronometer-mcp) on netcup-vps talks to the private API
  the Cronometer Android app uses. It is added to claude.ai as the custom connector
  `https://mcp-cronometer.neurogenesis.dev/mcp`, so the phone app has it too.
- Claude searches the food, works out grams, and adds the entry. It can also edit and remove
  entries, read the day's totals, and manage custom foods and recipes.

## Success Criteria

- [x] claude.ai can add a food to today's diary (2026-12-13: a meal-prep recipe serving).
- [ ] The same by voice from the Pixel.
- [ ] A usual meal is logged in one step, without a search.

## Tasks

### Next Actions

- [ ] Create the Claude project "Food log" with the instructions from
  `/home/dev/code/cronometer-mcp-deploy/README.md`.
- [ ] Test dictation on the Pixel: log an item, check it in Cronometer, say "remove that".
- [ ] Fill the staples list in the project instructions (foods and recipes with their
  Cronometer IDs) so regular meals skip the search. An agent can pull it through the server.
- [ ] Try live voice mode; if it does not call connector tools, stay with dictation.
- [ ] Close the server's open items in [[cronometer-mcp]] (loopback fence, token rotation).

### Waiting For

- [ ]

## Logging conventions

Rules for any agent that logs my food (learned the hard way, 2026-12-25). The hub's own agent
gets its copy with every message from [[hub-agent-guide]]; new rules go there first.

- **Recipes with a "Serving" measure** (e.g. "Keto 3.2 kg Ground Meat / 32 M Eggs / 7 x Meal
  Prep", food_id 89394227, measure "Serving" 341475248): pass the **number of servings** in
  the `grams` field, not grams. 1 container = `grams: 1` with the Serving measure_id. Passing
  real grams (728) or batch units (14.29) logs that many servings.
- The tool's per-entry kcal for such a recipe is wrong (shows ~105 kcal for 1 serving). Check
  the day's `consumed_kcal` instead: 1 meal-prep serving = about 1,497 kcal, 107.5 g protein.
- The meal-prep recipe includes the 50 g salt per batch (about 3,350 mg sodium per serving).
- **C8 Keto MCT Oil** (75438488): the "tbsp" measure counts 100 units per tbsp; 1 unit = 1 kcal.
  20 g oil = 143 units.
- After every log, read the day back and check the total is plausible; undo and re-log if not.

## Resources

- [[cronometer-mcp]] — server runbook, kill switch, open items
- [[cloudflare-tunnel-mcp]] — how the connector is published
- [[phone-dictation-shortcut]] — the related idea for one-press dictation
- Bundle: `/home/dev/code/cronometer-mcp-deploy/`

## Log

### 2026-12-25

- Recipe "Serving" measures take the number of servings in the `grams` field. A wrong guess
  logged 76,000 kcal once; rule now under Logging conventions.


### 2026-12-13

- Researched: no public API; the official ChatGPT plugin is read-only and needs Gold.
- Chose self-hosting over a hosted third-party connector, to keep the Cronometer password on
  my own server.
- Built on netcup-vps. First published on Funnel `:10000`, which claude.ai cannot reach;
  moved to a Cloudflare Tunnel hostname.
- First real entry logged from claude.ai. Lookups are slow until the staples list exists.
