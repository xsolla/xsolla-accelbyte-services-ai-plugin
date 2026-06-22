---
last-verified: 2026-05-09
sources:
- https://docs.gamingservices.xsolla.com/
- https://gamingservices.xsolla.com/xgs-eos
see-also:
- '[eos-coexistence.md](eos-coexistence.md)'
- '[auth-flow.md](../integrate/auth-flow.md)'
- '[crossplay-identity.md](../integrate/crossplay-identity.md)'
- '[iam.md](../modules/iam.md)'
---

# Cookbook — Headless Account Linking

How XGS bridges to a third-party identity provider (most notably **EOS**, but the same pattern applies to Steam, PSN, Xbox, etc.) by auto-creating a "headless" XGS account when a player first authenticates via that provider.

---

## What "headless" means

A **headless account** is an XGS player account created when a user signs in via an external identity provider or custom device ID. It carries full XGS internals (player ID, namespace scope, entitlements, etc.) but has no Xsolla-native email/password credential. The player authenticates via the third-party identity; XGS attaches its own player ID and state to that identity transparently.

The player can **upgrade** a headless account later by adding an Xsolla-native credential (email + password), or by linking additional platform identities (e.g. a Steam-headless account links PSN as well, becoming crossplay-ready).

## Reference flow for EOS overlay

```
   1. Player authenticates via EOS Auth (Epic-side flow)
   2. Game client receives EOS auth ticket
   3. Game client passes the EOS ticket to XGS IAM
   4. XGS IAM:
        a. Checks: is this EOS identity already linked to an XGS player?
        b. If yes: log in as that XGS player. Mint XGS access + refresh tokens.
        c. If no: auto-create a headless XGS account linked to the EOS
           identity. Mint XGS access + refresh tokens. Return.
   5. Game client now has both an EOS auth state AND an XGS auth state.
      Player sees only the EOS login UX; XGS state is invisible.
   6. Subsequent calls to XGS modules attach the XGS access token. EOS
      calls (friends, lobbies, sessions, P2P) continue to use the EOS state.
```

## Why this pattern is good

- **No second login UX.** Players don't see an XGS sign-up flow on top of their EOS sign-in.
- **No data migration.** Existing EOS players get headless XGS accounts when they first hit XGS-backed code paths; no batch migration required.
- **Reversible.** If a studio walks away from XGS, EOS auth keeps working; the headless XGS layer is dormant rather than blocking.
- **Linkable.** A headless XGS account can later be upgraded with XGS-native credentials or linked to additional platform identities for crossplay.

## When to use it (other than EOS)

The same pattern applies to any platform identity provider XGS supports:

- **Steam** — first Steam login auto-creates a headless XGS account linked to the Steam identity.
- **PSN, Xbox, Nintendo Switch** — same.
- **Apple Sign-In, Google Sign-In, Facebook** — same on mobile.

In practice, "headless account linking" is the *default* XGS auth pattern for platform-mediated logins — it just got a name because the EOS coexistence story made it explicit.

## Configuration knobs

- **Auto-create vs. require explicit opt-in** — check Admin Portal IAM config for namespace-level headless account creation policies; default behavior may be auto-create.
- **Default permissions / role** for headless accounts — configurable per namespace.
- **Upgrade path** — whether players can later add email/password, link other platforms, etc., is controlled by namespace policy.

## Where to look in the docs

- XGS + EOS positioning: `https://gamingservices.xsolla.com/xgs-eos`.
- AccelByte IAM headless-account documentation: `https://docs.gamingservices.xsolla.com/`.
- Glossary: `references/glossary.md` — headless account, headless account linking, account linking.
