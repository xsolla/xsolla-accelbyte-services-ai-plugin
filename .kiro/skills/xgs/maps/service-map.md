---
last-verified: 2026-05-26
---

# AGS Service Map

This map connects product language, AGS CLI groups, and backend service names. It is a lookup layer, not the skill architecture.

| Product concept | AGS CLI surface | Backend/service label seen in specs or logs | Canonical skill owner |
| --- | --- | --- | --- |
| IAM and namespaces | `iam`, `basic` | IAM, Basic | `/xgs` |
| Lobby and party | `lobby` | Lobby | `/xgs` |
| Session | `session` | Session | `/xgs` |
| Matchmaking | `matchmaking`, `match2` | Match v2, Justice Match Service v2 | `/xgs` via `../capabilities/matchmaking/router.md` |
| Statistics | `social stat-definitions`, stats APIs | Statistic, Social | `/xgs` |
| Leaderboards | `leaderboard` | Leaderboard | `/xgs` |
| Achievements | `achievement` | Achievement | `/xgs` |
| Store and entitlements | `platform`, commerce APIs | Platform, Entitlement, Store | `/xgs` |
| Analytics | analytics APIs and event sinks | Analytics | `/xgs` |
| AccelByte Multiplayer Servers | AMS CLI and `amssim` | fleet-commander, AMS | `/xgs` via `../capabilities/ams/router.md` |
| Extend | `extend` | Extend | `/xgs-extend` |
| AGS Crash Reporter | `crash-reporting` | `adt-core-service` | `/xgs` via `../capabilities/crash-reporting/router.md` |
| ADT | ADT tooling | ADT | `/adt` |
