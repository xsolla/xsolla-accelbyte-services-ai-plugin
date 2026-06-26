---
name: xsolla
description: "Use before working with Xsolla skills or when a request mentions Xsolla, XGS, AMS, Extend, Matchmaking, ADT, IAM, namespaces, SDKs, Xsolla CLI, or Xsolla MCP servers. Establishes Xsolla skill routing, grounding rules, and host-native progress tracking across harnesses."
---

# Using Xsolla Skills

Use this as the Xsolla skill-family preflight. Keep it small: route to the right product skill, keep claims grounded, and translate ordered workflow tracking to the current harness.

## Skill Routing

- Player-facing XGS game flows, including login -> matchmaking -> session/DS travel, route to `/xgs`.
- General XGS, IAM, namespace, SDK, store, lobby, statistics, leaderboards, achievements, social, analytics, or "what should I use?" questions -> `/xgs`.
- Matchmaking rulesets, pools, MMR, tickets, region routing, backfill, and X-Ray debugging route to `/xgs matchmaking`.
- AMS, dedicated server fleet, server binary upload, watchdog, warmed pool, claim keys, or local DS lifecycle route to `/xgs ams`.
- Extend, Override, Event Handler, Service Extension, Extend App UI, or Extend SDK work -> `/xgs-extend`.

## Grounding

- Read the selected Xsolla skill and its selected subskill before acting.
- Prefer bundled references over memory for product facts, CLI commands, SDK behavior, and setup contracts.
- When a step fetches a git repository (clone, submodule, or a package manager resolving a git URL) and the naive command fails, follow `references/git.md` — try the command, then authenticate via `gh` or SSH, then a user-provided local copy — before falling back to manual steps.
- If a live XGS namespace, CLI, MCP server, or project file is required, inspect it directly or state the blocker.

## Host-Native Progress Tracking

Mirror the ordered steps into the host-native progress tracker when the harness provides one. If the harness has no native tracker, maintain a visible checklist in the response.

Known tracker names:

- Codex: `update_plan`
- Claude Code: `TodoWrite`
- OpenCode: `todowrite`
- Cursor, Kiro, or unknown harness: use the native task/progress UI if present; otherwise use a visible checklist.
