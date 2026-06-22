---
last-verified: 2026-06-08
sources:
- https://docs.gamingservices.xsolla.com/
- https://docs.gamingservices.xsolla.com/gaming-services/modules/foundations/identity-access/authentication/
- https://docs.gamingservices.xsolla.com/gaming-services/modules/foundations/identity-access/authentication/psn-identity/
- https://docs.gamingservices.xsolla.com/gaming-services/modules/foundations/identity-access/authentication/xbox-identity/
see-also:
- '[iam.md](../modules/iam.md)'
- '[auth-provider-configuration.md](auth-provider-configuration.md)'
- '[pc-steam-epic.md](pc-steam-epic.md)'
- '[mobile.md](mobile.md)'
---

# Platform — Consoles (PlayStation, Xbox, Nintendo Switch)

Reference notes for XGS integrations targeting console platforms. The big variable on console is **certification**: each platform holder has its own requirements that interleave with the XGS integration but are mostly independent of it.

---

## PlayStation (PS4, PS5)

- **Configuration stop point** - the public XGS PSN setup page says to contact Xsolla for access to the guide. Do not guess PSN credential fields. Ask the user for the confidential Xsolla/PlayStation setup output and platform-holder approval before configuring XGS or game login code.
- **Identity binding** — PSN is one of the XGS-supported platform identity providers. Players auth via PSN ID; XGS issues an XGS token.
- **PSN DLC** — DLC reconciliation via the XGS Third-party IAP component. See the Store & Catalog module docs for current details.
- **Crossplay** — supported via account linking on a single XGS player. Sony's crossplay rules apply at the platform-policy level.
- **Cert-related XGS surface** — In practice, IAM platform-binding flows are often scrutinized during certification — confirm requirements with your PlayStation certification contact.

## Xbox (Xbox One, Xbox Series X|S)

- **Configuration stop point** - the public XGS Xbox setup page says to contact Xsolla for access to the guide. Do not guess Xbox credential fields. Ask the user for the confidential Xsolla/Xbox setup output and platform-holder approval before configuring XGS or game login code.
- **Identity binding** — Xbox Live is one of the XGS-supported platform identity providers. Players auth via Xbox Live token; XGS issues an XGS token.
- **Xbox DLC** — DLC reconciliation via the XGS Third-party IAP component. See the Store & Catalog module docs for current details.
- **Crossplay** — supported.
- **Cert-related XGS surface** — same shape as PlayStation; in practice, IAM platform-binding is often scrutinized — confirm requirements with your Xbox certification contact.

## Nintendo Switch

- **Configuration stop point** - the XGS authentication overview lists Nintendo in-game login as supported, but no public Nintendo setup guide is exposed in the authentication navigation. Ask the user for confidential Xsolla/Nintendo setup requirements and Nintendo developer credentials before configuring XGS or game login code.
- Identity binding for Switch follows Nintendo's flow; XGS supports it as a platform identity provider.
- Cert and platform constraints follow Nintendo's guidelines, not XGS's.

## DevKit considerations

- Console DevKits are often the *first* place XGS integration is exercised end-to-end. ADT's console DevKit support is a meaningful coordinator here for build delivery — see `references/ecosystem/adt.md`.
- XGS endpoints may need to be on the DevKit allow-list — check with Xsolla support for the current endpoint list.

## Crossplay across console + PC + mobile

- Single XGS player can have multiple platform identities bound (PSN + Xbox + Steam + Epic + mobile).
- Crossplay matchmaking and sessions work; the matchmaking module's region routing helps balance latency.
- Per-platform certification rules (e.g. "no crossplay between PSN and Xbox without policy approval") apply at the platform level — XGS doesn't override those.

## Where to look in the docs

- AccelByte IAM platform-provider docs: `https://docs.gamingservices.xsolla.com/`
- Provider configuration matrix: `references/platforms/auth-provider-configuration.md`
- ADT (console DevKit support): `references/ecosystem/adt.md` and `/adt`.
