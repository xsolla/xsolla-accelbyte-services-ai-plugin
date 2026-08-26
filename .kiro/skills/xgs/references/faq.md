---
last-verified: 2026-08-25
sources:
- https://docs.gamingservices.xsolla.com/
- https://gamingservices.xsolla.com/gaming-services
- https://gamingservices.xsolla.com/xgs-eos
- https://gamingservices.xsolla.com/pricing
- https://docs.gamingservices.xsolla.com/gaming-services/modules/foundations/legal/manage-user-data-portability-and-erasure/
see-also:
- '[overview.md](overview.md)'
- '[glossary.md](glossary.md)'
- '[extend.md](ecosystem/extend.md)'
- '[pccu-bands.md](pricing/pccu-bands.md)'
- '[legal.md](modules/legal.md)'
---

# XGS — FAQ

The questions developers and technical evaluators ask most. Short answers grounded in documented XGS behavior; pointers to docs.gamingservices.xsolla.com for anything that goes stale (pricing, exact module limits, SDK versions).

---

## What is XGS, in one paragraph?

Xsolla Gaming Services is a managed cloud-hosted game backend platform — modular services for identity, matchmaking, parties and presence, sessions, leaderboards, achievements, store/economy, analytics, social, and more (Cloud Save, Inventory, Challenges, Season Pass, Chat, UGC, and others), plus dedicated game-server hosting (AMS) and an extensibility layer (Extend) all under the XGS umbrella. Studios integrate XGS instead of building these systems themselves. Pricing scales with Peak Concurrent Users (PCCU); deployment options span public cloud, private cloud, BYOC, and hybrid.

ADT (build distribution + crash reporting + playtest tooling) is a *separate* AccelByte product — not part of XGS — and lives in its own peer skill `/adt`.

## Which modules do I actually need?

Depends on the game shape. Roughly:

| Game shape | Minimum modules |
|---|---|
| Single-player with cloud saves and entitlements | IAM + Store/Entitlements + Cloud Save |
| Online co-op or competitive multiplayer | IAM + Lobby + Matchmaking + Sessions |
| Live-service with seasons and progression | IAM + Lobby + Matchmaking + Sessions + Leaderboards + Achievements + Store |
| Crossplay across PC/console/mobile | All of the above + Social + careful IAM platform-binding setup |

`/xgs wizard` helps narrow this for a specific project. `references/init/modules-checklist.md` is the decision aid.

## How does XGS pricing work?

PCCU-based — billed per peak concurrent user per day, with tier discounts at higher volumes. Starter / free tiers cover early development. Private Cloud starts at $2,500/month per environment. Enterprise tier (source code access, BYOC, co-development) is custom pricing.

The illustrative bands are in `references/pricing/pccu-bands.md`. **For current numbers, point users at `https://gamingservices.xsolla.com/xgs-pricing`** — the in-repo bands may go stale.

## What's a namespace and how many do I need?

A namespace is the tenant boundary inside XGS. Players, items, leaderboards, IAM clients, and stats are all scoped to a namespace. Most studios run at minimum:

- A **development** namespace for engineering work
- A **staging** or **QA** namespace for pre-release testing
- A **production** namespace for the live game

Some studios add a **publisher** parent namespace if they have multiple titles sharing entitlements. Namespaces are cheap; create as many as your environment / team / region story requires.

## Is XGS the right tool if we're already on EOS / PlayFab?

**On EOS:** Xsolla has a documented coexistence story (`gamingservices.xsolla.com/xgs-eos`). Players keep authenticating via EOS; XGS overlays on top via headless account linking. Use Extend for custom backend logic, AMS for dedicated servers, and XGS Matchmaking for advanced skill-based matching. No EOS data migration required.

**On PlayFab:** Migration is bigger because PlayFab covers more of the same ground as XGS. Studios usually move to XGS when PlayFab's extensibility, support quality, or enterprise pricing becomes a problem. There's no equivalent of headless-account-linking for PlayFab; identity has to be migrated (as of last check — verify with Xsolla if migrating from PlayFab).

**Building in-house:** TCO argument. XGS replaces backend engineers operating their own identity, lobby, matchmaking, etc. The 3–5-year cost comparison usually favors XGS for studios that aren't trying to differentiate on backend.

## Can I run XGS on-prem or in my own AWS account?

Yes. Three flavors:

- **Private Cloud** — dedicated, single-tenant infrastructure; Xsolla still runs it. Most enterprise customers pick this for data residency or SLA reasons.
- **Bring Your Own Cloud (BYOC)** — XGS deployed into the customer's own AWS account. Useful when the customer already has cloud commitments or specific cost-allocation needs.
- **Bare Metal / Hybrid** — usually for AMS (game servers); XGS itself stays managed.

See `references/deployment/` for details. All three look the same from the SDK's perspective; the differences show up in onboarding and operations.

## Where does Extend fit?

Extend is the extensibility layer **inside XGS**. Three core patterns:

- **Override** — replace a specific decision inside an XGS service (e.g., custom matchmaking scoring) with your gRPC handler. Synchronous; XGS waits for your response.
- **Event Handler** — react to XGS events (match completed, item purchased, etc.) asynchronously via Kafka. XGS doesn't wait.
- **Service Extension** — host an entirely new microservice on Xsolla infrastructure with its own REST API.

Plus a UI pattern (**App UI**) for embedding custom Admin Portal pages.

When XGS's defaults don't fit, Extend is the answer rather than forking XGS core. Extend is part of XGS architecturally; it gets a peer skill (`/xgs-extend`) because the lifecycle (scaffold, deploy, debug, observe custom services) is deep enough to warrant one.

## Where does AMS fit?

AMS (Xsolla Multiplayer Servers) is dedicated game-server hosting **inside XGS** — natively integrated with XGS Matchmaking and Sessions, with warmed server pools, watchdog lifecycle, multi-cloud regions. Studios running their own dedicated servers are typical AMS candidates. AMS is part of XGS architecturally; it routes through `/xgs ams` because the operational lifecycle (fleet sizing, regional rollout, server binary upload, watchdog tuning) is deep enough to warrant a dedicated capability.

## Where does Matchmaking fit?

Matchmaking is one of the XGS modules, but rule design / MMR tuning / ticket lifecycle / region routing is a domain of its own. So matchmaking lives inside XGS architecturally and routes through `/xgs matchmaking` for the deep work. `/xgs` covers matchmaking conceptually; `/xgs matchmaking` covers operations.

## Where does ADT fit?

ADT (AccelByte Development Toolkit) is build distribution + crash reporting + playtest tooling. Originally **BlackBox**, rebranded under Xsolla in March 2023. **A separate AccelByte product** — does not require XGS — with its own peer skill `/adt`. XGS customers can route ADT crash data into XGS analytics, but ADT works fully without XGS. Sweet spot is studios with a build-distribution headache (zip-and-share, slow delivery) or a crash-triage backlog.

## Where does Access fit?

Access is the **standalone packaging of XGS IAM** — same identity engine, sold without the rest of XGS. For studios that need cross-platform identity (Steam + PSN + Xbox + Epic + …) without committing to the full XGS platform. A strict subset of full XGS — adopting full XGS later doesn't require migration, just turning on more modules.

## Is AIS (Xsolla Intelligence Service) still a thing?

No. **AIS is deprecated** and no longer actively sold. Do not recommend AIS or include it in module lists. Studios with analytics needs use XGS Analytics plus their own BI stack (BigQuery, Snowflake, Redshift, etc.).

## How long does an XGS integration take?

Depends entirely on game shape and the studio's experience with backend SDKs. Rough orders of magnitude:

- IAM only (login + accounts): days to a week per platform target.
- IAM + Lobby + simple matchmaking: weeks.
- Full live-service stack (above + Sessions + Store + Leaderboards + Achievements + Social): one to several months for a well-staffed team.

The biggest variable is platform certification — adding PSN or Xbox brings cert work that's mostly independent of XGS but interleaved with IAM platform binding.

## What SDKs are supported?

XGS has three SDK families. Don't conflate them:

**Game Engine SDKs** — for game clients and dedicated game servers:

- **Unreal Engine** (4.27 – 5.x)
- **Unity** (current LTS lines)
- **Godot**
- **Roblox**

**TypeScript SDK for Web Apps** — standalone library for web apps that talk to XGS (admin tools, live-ops dashboards, web companion apps). Sibling of the Game Engine SDKs, not a subset.

**Extend SDKs** — *not* for game clients; these are the libraries Extend apps use to talk back to XGS:

- **Go**, **Python**, **C#**, **Java**

Custom game engines (anything outside Unreal / Unity / Godot / Roblox) integrate via REST + OpenAPI directly. Native C++ projects on a custom engine go via REST too.

For specifics on Game Engine SDKs and the TypeScript Web SDK, see `references/sdks/`. For Extend SDKs, that conversation belongs in `/xgs-extend`. SDK versions move; treat the in-repo notes as a starting point, not a version-pinned source.

## Does XGS support crossplay?

Yes — it's a core design point. A single XGS player can have multiple platform identities bound (Steam, PSN, Xbox, Epic, mobile). Logging in via any of them resolves to the same XGS player. Crossplay session and matchmaking are supported, modulo per-platform certification rules.

## Can I customize matchmaking rules?

Yes, two ways:

1. **Native rule configuration** in the Admin Portal — attribute-based matchmaking with custom rule expressions. Covers most needs.
2. **Extend Override** — replace the matchmaking decision (e.g., custom MMR formula, VIP priority boost) with your own gRPC service when native rules aren't expressive enough.

Start native. If you hit the rule-expression ceiling, escalate to Extend Override via `/xgs-extend`.

## Can I export XGS data to my own warehouse?

XGS Analytics emits events that can be exported to external warehouses (BigQuery, Snowflake, Redshift, etc.). The exact export mechanism depends on tier and deployment model — for the current options, point users at `https://docs.gamingservices.xsolla.com/` Analytics docs or contact Xsolla support. Studios with serious data needs usually pair XGS Analytics with an external BI stack rather than relying on XGS dashboards alone.

## Can players request their data or ask for account deletion (GDPR/CCPA)?

Yes, via the Legal & Privacy module — right of access (data export) and right to erasure (account deletion), covering GDPR and CCPA. **This module is not supported on XGS Public Cloud at all** — Private Cloud / BYOC only, independent of any data-residency reasoning. There are distinct initiation paths (user self-service via Player Portal/Launcher, Admin Portal manual action, Admin SDK/S2S) with different namespace and user-ID requirements — see `references/modules/legal.md` and the official docs: `https://docs.gamingservices.xsolla.com/gaming-services/modules/foundations/legal/manage-user-data-portability-and-erasure/`. Xsolla doesn't provide legal advice on compliance itself — that's a question for the studio's own counsel.

## What's the SLA?

Standard tiers come with the published Xsolla SLA. Enterprise (private cloud) customers can negotiate dedicated SLAs as part of their contract. Specific uptime numbers and credits are contract-bound; refer customers to their contract or Xsolla sales.

## What about anti-cheat?

XGS doesn't ship its own anti-cheat. Common patterns:

- **Easy Anti-Cheat** via Epic — Xsolla publishes an Extend app (`EOS Easy Anti-Cheat`) that maps EAC signals to XGS enforcement.
- Studios with custom anti-cheat plug into XGS bans/enforcement via the IAM API.

Anti-cheat is a Extend-shaped problem in practice; the XGS-native surface is mostly ban management and incident reporting.

## Can I write a custom Admin Portal page?

Yes — via Extend's **App UI** pattern. That belongs in `/xgs-extend ask` and the Extend lifecycle.

## What happens during XGS upgrades?

Public-cloud customers upgrade with Xsolla's release cadence — managed maintenance windows. Private-cloud and BYOC customers schedule upgrades with their Delivery Manager. Extend apps are isolated from core XGS upgrades — by design, Extend's contract is stable across XGS versions, so studios on Extend don't carry version-update risk on their custom code.

## Where do I get help?

- **Docs:** `https://docs.gamingservices.xsolla.com/`
- **Pricing:** `https://gamingservices.xsolla.com/pricing`
- **EOS coexistence:** `https://gamingservices.xsolla.com/xgs-eos`
- **Extend Apps Directory:** `https://xsolla.github.io/extend-apps-directory/`
- **Support:** Xsolla support portal (link is in the Admin Portal). Enterprise customers also have a Delivery Manager.
