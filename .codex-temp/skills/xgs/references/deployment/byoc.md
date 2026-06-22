---
last-verified: 2026-05-09
sources:
- https://docs.gamingservices.xsolla.com/
see-also:
- '[shared-cloud.md](shared-cloud.md)'
- '[private-cloud.md](private-cloud.md)'
- '[tiers.md](../pricing/tiers.md)'
---

# Deployment — Bring Your Own Cloud (BYOC)

XGS deployed into the customer's own cloud environment (typically AWS). **Xsolla-managed**, but on the customer's cloud account.

---

## What it is

The customer brings their cloud account (typically AWS; confirm cloud provider with Xsolla sales — existing org-level commitments, cost-allocation buckets, security boundaries). Xsolla deploys XGS into that account and runs ops on top of it. Customer pays the cloud provider directly for infrastructure; pays Xsolla for the platform license and management.

## When it's the right answer

- **Existing cloud commitments** — customer has a multi-year AWS spend agreement and wants to consume that commit.
- **Cost-allocation discipline** — finance / IT requires XGS infra costs to live in the customer's AWS account for reporting.
- **Specific cloud-account isolation requirements** — security model that demands XGS run inside the customer's network boundary even if Xsolla operates it.
- **Hybrid setups** — pairing BYOC of XGS with bare-metal AMS, or with on-prem services the customer already runs.

## What's included

- Xsolla deploys XGS components into the customer's AWS account.
- Xsolla continues to manage operations, upgrades, monitoring, security patches.
- Customer maintains AWS-account-level controls (IAM at the AWS layer, billing, network).

## Operational shape

- **Upgrades** — coordinated with customer; similar to Private Cloud but with customer-side AWS-layer validation steps.
- **Support** — Professional Support / Delivery Manager typical, since BYOC is enterprise-tier.
- **Region** — wherever the customer's hosting environment is present.

## How it differs from Private Cloud

| | Private Cloud | BYOC |
|---|---|---|
| Infra owned by | Xsolla | Customer (cloud account) |
| Infra paid by | Xsolla (rolled into contract) | Customer (direct to AWS) |
| Best for | Data-residency / SLA / compliance | Existing AWS commitments to consume |

## Pricing implications

Custom — typically Enterprise tier. Customer has AWS bill plus Xsolla license. The shape of the Xsolla license depends on the contract; this is a sales conversation.

## Where to look in the docs

- Xsolla deployment / Enterprise tier docs: `https://docs.gamingservices.xsolla.com/`
- Xsolla sales for contract conversations.
