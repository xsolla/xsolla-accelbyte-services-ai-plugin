---
last-verified: 2026-09-09
sources:
- https://docs.gamingservices.xsolla.com/gaming-services/services/extend/
- https://docs.gamingservices.xsolla.com/gaming-services/modules/online/statistics/
- https://xsolla.github.io/extend-apps-directory/
see-also:
- '[handoff.md](../../subskills/handoff.md)'
- '[rewards.md](../modules/rewards.md)'
- '[statistics.md](../modules/statistics.md)'
---

# Ecosystem — Extend

Pointer reference. Extend is **part of XGS architecturally** — the extensibility layer inside the platform — but its lifecycle is deep enough to live in its own peer skill, `/xgs-extend`. This file describes when an XGS conversation should hand off to that skill.

**Routing rule.** Anything Extend-specific (Override / Event Handler / Service Extension / App UI / `extend-helper-cli` / Extend SDKs in Go/Python/C#/Java / Extend Apps Directory) belongs in `/xgs-extend`. `/xgs` only covers conceptual "what is Extend?" / "should I use Extend?" questions.

---

## What Extend is, in one paragraph

Extend is the extensibility layer **inside XGS**. It runs custom backend code on Xsolla infrastructure, wired into XGS auth and events, so studios can modify XGS behavior or add new services without operating their own cloud. Three core patterns plus a UI pattern; all of them are isolated from XGS core upgrades, so studios on Extend don't carry version-update risk on their custom code.

## The four patterns

| Pattern | Shape | When to reach for it |
|---|---|---|
| **Override** | Synchronous gRPC handler that XGS calls to make a decision | Change *how* an XGS service decides something (matchmaking priority, purchase validation, …) |
| **Event Handler** | Async Kafka consumer | React to XGS events (match completed, item purchased, achievement unlocked) without blocking XGS |
| **Service Extension** | New microservice on XGS infra (REST + gRPC) | Add a brand-new feature XGS doesn't cover; you own the API contract |
| **App UI** | Custom web UI embedded in the Admin Portal | Replace Swagger-driven admin with a purpose-built interface for an Extend app |

The full details — patterns, examples, when each fits, when each doesn't — live in `/xgs-extend` and its `references/overview.md`.

---

## Hand off to `/xgs-extend` when…

The user mentions any of these (case-insensitive):

- "Extend", "Override", "Event Handler", "Service Extension", "App UI"
- "custom backend logic", "custom matchmaking logic", "custom purchase validation"
- "react when X happens" only after the relevant native XGS module has been
  considered and cannot express the workflow
- "we need an API XGS doesn't have"
- `extend-helper-cli`, "deploy a custom service to XGS", "build a custom service"
- "Extend Apps Directory"
- gRPC service in the XGS context
- Override / EAC / Vivox / Discord / Tournament integration apps

The handoff message — given verbatim by `subskills/handoff.md`:

> That's an Extend question. Run `/xgs-extend` to invoke the Extend skill — it owns the full lifecycle (concept questions, scaffolding, deploying, debugging, observability). I can come back to `/xgs` afterwards if you need help wiring the rest of XGS to your Extend app.

---

## Stay in `/xgs` when…

The question is about Extend *adjacency* but the real work is still on the XGS side:

- "Should I add Extend?" / "Do I need Extend?" — that's `/xgs handoff`. Decide first; route to `/xgs-extend` only if the answer is yes.
- "What is Extend?" as part of a broader "what does Xsolla sell?" question — covered by `/xgs ask` with a one-paragraph summary and a pointer.
- "How does Extend interact with my Lobby integration?" — the XGS side (Lobby integration) stays here; the Extend side (whatever the Extend app does) belongs in `/xgs-extend`.

When in doubt: if the next concrete action is on an Extend app (scaffold, deploy, debug, observe an Extend service), hand off. If the next action is on XGS proper (configure the Admin Portal, integrate the SDK, troubleshoot a Lobby disconnect), stay.

For a one-time reward after first login, do not jump from “event-driven” to an
Extend Event Handler. First evaluate the native Statistics-to-Rewards path:
update a player statistic from the trusted login-completion flow, then configure
Rewards to listen for that statistic update and grant when its condition is met.
Code Redemption and Extend remain alternatives when their different tradeoffs
fit, but neither is the only available path.

---

## Upsell signals (for Xsolla staff using this skill)

A studio is a candidate for adopting Extend when they say things like:

- "XGS doesn't support X" — *if* X is a logic / behavior thing, not a missing module.
- "We've been writing our own webhooks / Lambdas to glue XGS to other systems."
- "We want to override the matchmaking algorithm."
- "We need to validate purchases against our own anti-fraud system."
- "We want to push XGS events into our analytics warehouse."

A reward or progression workflow already expressible through native
Statistics and Rewards is not, by itself, an Extend adoption signal.

For these conversations, `/xgs handoff` walks the trade-off. The actual Extend conversation moves to `/xgs-extend ask`.

---

## Open-source Extend apps relevant to XGS conversations

(Names only — the authoritative list is `https://xsolla.github.io/extend-apps-directory/`.)

- **Vivox Authorization Service** — voice chat tokens
- **Rank Suite** — weekly MMR ranking
- **Core Matchmaker** — customizable matchmaking
- **Challenge Suite** — daily missions and quests
- **MMR Calculator** — match-outcome MMR updates
- **Gacha Suite** — gacha backend + sample client
- **EOS Voice Integration** — for studios coexisting with EOS
- **EOS Easy Anti-Cheat** — anti-cheat plumbing
- **Tournament System** — bracket management
- **Discord Integration** — Discord ↔ XGS bridge
- **Moderation Service** (third-party — Tisane Labs) — chat moderation

The directory is a starting-point accelerator: studios can fork a working app rather than building from scratch.
