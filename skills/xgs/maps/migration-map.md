---
last-verified: 2026-05-26
---

# AGS Skill Migration Map

This map records the public skill consolidation.

| Old entry point | New canonical entry point | Notes |
| --- | --- | --- |
| `/xgs` | `/xgs` | Unchanged and now owns deep AGS workflows. |
| `/xgs-matchmaking ask` | `/xgs matchmaking ask` | Canonical router: `../capabilities/matchmaking/router.md`. |
| `/xgs-matchmaking plan` | `/xgs matchmaking plan` | Plan-first gate remains required for build, tune, and change requests. |
| `/xgs-matchmaking ruleset` | `/xgs matchmaking ruleset` | Native rules stay under `/xgs`; Extend override deployment remains `/xgs-extend`. |
| `/xgs-matchmaking pool` | `/xgs matchmaking pool` | Pool configuration remains a Matchmaking capability. |
| `/xgs-matchmaking region` | `/xgs matchmaking region` | Region routing remains a Matchmaking capability. |
| `/xgs-matchmaking backfill` | `/xgs matchmaking backfill` | Backfill remains a Matchmaking capability. |
| `/xgs-matchmaking integrate` | `/xgs matchmaking integrate` | Game-code wiring remains plan-driven. |
| `/xgs-matchmaking debug` | `/xgs matchmaking debug` | X-Ray and ticket diagnosis remain Matchmaking-owned. |
| `/xgs-matchmaking doctor` | `/xgs matchmaking doctor` | Diagnosis remains Matchmaking-owned. |
| `/xgs-ams account` | `/xgs ams account` | Account activation and namespace linking stay AMS-owned. |
| `/xgs-ams ask` | `/xgs ams ask` | AMS concept questions stay under the AMS capability. |
| `/xgs-ams init` | `/xgs ams init` | End-to-end AMS setup stays a capability flow. |
| `/xgs-ams sdk` | `/xgs ams sdk` | Watchdog integration remains AMS-owned. |
| `/xgs-ams upload` | `/xgs ams upload` | Uploads and IAM packaging remain AMS-owned. |
| `/xgs-ams fleet` | `/xgs ams fleet` | Fleet sizing, warmed pool, regions, and claim keys remain AMS-owned. |
| `/xgs-ams session` | `/xgs ams session` | Session-template DS claims remain AMS-owned. |
| `/xgs-ams debug` | `/xgs ams debug` | AMS Simulator and claimability diagnosis remain AMS-owned. |
| `/xgs-ams observe` | `/xgs ams observe` | Fleet logs and metrics remain AMS-owned. |
| `/xgs-ams doctor` | `/xgs ams doctor` | Diagnosis remains AMS-owned. |
| `/xgs-ams rollout` | `/xgs ams rollout` | DS version rollout remains AMS-owned. |
| `/xgs-extend` | `/xgs-extend` | Stays separate. |
| `/adt` | `/adt` | Stays separate. |
