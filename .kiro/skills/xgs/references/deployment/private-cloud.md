---
last-verified: 2026-08-25
sources:
- https://docs.gamingservices.xsolla.com/
- https://docs.gamingservices.xsolla.com/gaming-services/modules/foundations/legal/manage-user-data-portability-and-erasure/
see-also:
- '[public-cloud.md](public-cloud.md)'
- '[byoc.md](byoc.md)'
- '[tiers.md](../pricing/tiers.md)'
- '[legal.md](../modules/legal.md)'
---

# Deployment — Private Cloud

Dedicated infrastructure, single-tenant, **Xsolla-managed**. The Enterprise tier deployment.

---

## What it is

XGS deployed on dedicated infra for a single customer. Xsolla still runs ops, upgrades, and platform-level security — but the underlying infrastructure isn't shared with other studios.

## When it's the right answer

- **Data residency requirements** — GDPR, certain APAC jurisdictions, or contractual obligations that mandate data stays in a specific region.
- **The Legal & Privacy (GDPR/CCPA) module specifically** — this XGS module (account deletion / data-access requests) is only available here or on BYOC; it's not offered on Public Cloud at all, even without a residency requirement. See `../modules/legal.md`.
- **Enterprise SLA** — stricter uptime and incident-response guarantees than standard.
- **Compliance** — regulated markets (financial-tied gaming, age-gated jurisdictions, certain government contracts).
- **Scale** — at high PCCU, dedicated infra becomes economically attractive vs. shared.
- **Strategic partnership** — large publishers signing multi-year platform deals typically want this tier.

## What's included (typically)

- Dedicated infrastructure, single-tenant.
- Xsolla-managed (operations, upgrades, security).
- **Delivery Manager** — a named Xsolla contact for escalations, upgrade scheduling, and relationship management.
- **Professional Support** tier with stricter response SLAs.
- Custom contract terms negotiated for SLA, data handling, region selection.

## Operational shape

- **Upgrades** — coordinated with the Delivery Manager rather than on Xsolla's general release cadence. Confirm upgrade scheduling and maintenance window options with Xsolla sales.
- **Region** — typically single region, dictated by data-residency need. Multi-region setups may be available; confirm region requirements with Xsolla sales.
- **Support** — Professional Support with stricter SLAs.

## How it differs from BYOC

| | Private Cloud | BYOC |
|---|---|---|
| Infrastructure ownership | Xsolla | Customer's own cloud account (AWS) |
| Operated by | Xsolla | Xsolla (using customer's cloud commitments) |
| Best for | Data-residency / SLA / compliance needs | Existing cloud commitments to consume |

## Pricing implications

Custom pricing — not PCCU bands. Contract-bound. Refer customers to Xsolla sales for specifics.

## Where to look in the docs

- Xsolla deployment / Enterprise tier docs: `https://docs.gamingservices.xsolla.com/`
- Xsolla sales for contract conversations.
