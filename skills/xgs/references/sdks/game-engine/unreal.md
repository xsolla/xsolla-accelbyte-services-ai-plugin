---
last-verified: 2026-09-30
sources:
- https://docs.accelbyte.io/
- https://docs.gamingservices.xsolla.com/gaming-services/services/getting-started/unreal-sdk/
- https://docs.accelbyte.io/gaming-services/modules/foundations/identity-access/authentication/device-id-identity/
- https://docs.accelbyte.io/gaming-services/tutorials/byte-wars/unreal-engine/learning-modules/general/module-initial-setup/unreal-module-initial-setup-install-the-accelbyte-game-sdk/
- https://github.com/xsolla/xsolla-accelbyte-services-unreal-sdk
- https://github.com/xsolla/xsolla-accelbyte-bytewars-unreal-sample
- https://github.com/xsolla/store-ue4-sdk
- https://github.com/AccelByte/accelbyte-unreal-oss
- https://github.com/AccelByte/accelbyte-unreal-sdk-plugin
- https://github.com/AccelByte/accelbyte-unreal-network-utilities
see-also:
- '[deprecation-check.md](../deprecation-check.md)'
- '[unity.md](unity.md)'
- '[godot.md](godot.md)'
- '[roblox.md](roblox.md)'
- '[typescript.md](../web/typescript.md)'
- '[unreal-verification.md](unreal-verification.md)'
- '[unreal-p2p.md](unreal-p2p.md)'
- '[install-sdk.md](../../../subskills/install-sdk.md)'
- '[unreal-install.md](unreal/install.md)'
---

# SDK — Unreal Engine

The AGS **Unreal Engine SDK** for game clients and dedicated game servers. Requires Unreal Engine 5.2 or later (the SDK repo README is the authoritative minimum). Wraps the AGS REST + OpenAPI surface; same module shape as the Unity, Godot, and Roblox SDKs.

For normal Unreal game-client work, prefer the AGS Unreal Online Subsystem (`OnlineSubsystemAccelByte`) as the integration surface. It implements Unreal's Online Subsystem interfaces and should be the default path for identity/auth, sessions, lobby, and gameplay-facing AGS flows. Use direct `AccelByteUe4Sdk` / `FRegistry::User.*` calls only when the user explicitly asks for raw SDK integration, is building a low-level wrapper, or the project is intentionally not using OSS.

When editing or verifying Unreal C++ code, also read `unreal-verification.md`. If the Unreal Editor is already running and the Unreal SDK MCP tools are available, prefer live coding compile verification before falling back to a normal Unreal build.

For peer-to-peer sessions, also read `unreal-p2p.md`; it contains the reusable Session V2, Network Utilities, and `GameNetDriver` setup for both custom/joinable sessions and matchmaking-created sessions.

> **Versions move.** Treat the version range above as a starting point. Do not use generic web search to discover compatible tags. Use targeted Git queries against the official repos listed below, a user-provided tag, or a user-approved official release archive.

---

## What's in scope here

- Installation paths: a Git submodule or a pinned recursive Git clone of the SDK repo, depending on team workflow.
- The SDK repo: `https://github.com/xsolla/xsolla-accelbyte-services-unreal-sdk.git`, installed at `Plugins/xsolla-accelbyte-services-unreal-sdk`. It contains:
  - `XsollaAccelByteSdk` — an Xsolla account login bridge that signs a player into AGS with an Xsolla account;
  - `OnlineSubsystemAccelByte` (upstream `https://github.com/AccelByte/accelbyte-unreal-oss`), `AccelByteUe4Sdk` (upstream `https://github.com/AccelByte/accelbyte-unreal-sdk-plugin`), and `AccelByteNetworkUtilities` (upstream `https://github.com/AccelByte/accelbyte-unreal-network-utilities`), embedded as Git submodules and pinned by the SDK repo's own tag.
- Required companion: the Xsolla Login plugin (`Xsolla`) from `https://github.com/xsolla/store-ue4-sdk.git`, which `XsollaAccelByteSdk` depends on.
- Resulting project layout: `Plugins/xsolla-accelbyte-services-unreal-sdk/{XsollaAccelByteSdk,OnlineSubsystemAccelByte,AccelByteUe4Sdk,AccelByteNetworkUtilities}` and `Plugins/store-ue4-sdk`.
- Module structure: `OnlineSubsystemAccelByte` is the preferred high-level Unreal integration API; `AccelByteUe4Sdk` exposes lower-level AGS module services; `AccelByteNetworkUtilities` provides ICE-based P2P NAT punchthrough and is a required companion to `OnlineSubsystemAccelByte` for peer-to-peer session connectivity.
- Convention: Unreal-friendly delegate-based async — request → success delegate / error delegate. (Inferred convention based on Unreal idioms — verify against SDK README.)
- Build target shape: client builds use a public IAM client; dedicated server builds use a confidential IAM client with a server secret.

`references/sdks/game-engine/unreal/install.md` is the operational install flow used by `/xgs install-sdk` for Unreal projects. This file is the conceptual "what is the Unreal SDK?" reference.

## Install workflow

Default to a reproducible install. For Git-backed projects, recommend Git submodules so the official repos are tracked as external dependencies in `.gitmodules`:

```bash
git submodule add https://github.com/xsolla/xsolla-accelbyte-services-unreal-sdk.git Plugins/xsolla-accelbyte-services-unreal-sdk
git submodule add https://github.com/xsolla/store-ue4-sdk.git Plugins/store-ue4-sdk
git submodule update --init --recursive
```

After adding the submodules, check out tags compatible with the project's Unreal Engine version — the SDK repo tags as `<year>.<n>`, and `store-ue4-sdk` tags carry the engine version as a suffix. Do not guess compatibility from memory. Do not search the web for compatibility. If tags need discovery, ask approval for targeted Git commands such as `git ls-remote --tags <official-repo-url>` against the official repos listed in this file. If the compatible tags are unclear, ask the user to choose the tags before installing. The Byte Wars Unreal sample (`https://github.com/xsolla/xsolla-accelbyte-bytewars-unreal-sample`) is wired exactly this way; copy its structure, never its pinned versions, which trail the latest releases.

For non-Git projects, use a pinned `git clone --recursive` into `Plugins/`. The AGS plugins inside the SDK repo are Git submodules, so a download-as-zip or a non-recursive clone leaves them empty. Do not copy plugin directories from arbitrary local checkouts or another workspace; that is not reproducible and hides the source version.

Do not search whole local drives or engine source trees for `AccelByteUe4Sdk`, `OnlineSubsystemAccelByte`, or `AccelByteNetworkUtilities` when a project plugin is missing. A missing plugin directory should be fixed by installing from the official repos. If the environment blocks Git/network access, ask for permission to run the official install command instead of substituting a local copy. If the install command itself fails to authenticate against a private or invite-only repo (reported as `Repository not found`), that is an access problem — authenticate via `gh` or SSH and retry (see the AccelByte preflight's git-acquisition guidance), not a cue to search for a local copy.

Enable `XsollaAccelByteSdk` and `Xsolla` in the `.uproject` (`XsollaAccelByteSdk` enables the three AGS plugins as its own dependencies), add the modules to the relevant target/build files when required by the current docs, regenerate project files, and compile.

Installing the plugin set does not require `.env` or namespace/client values. If AGS config is missing, install and enable the plugins first, then route to `/xgs connect-portal` before config and login verification. Do not add empty placeholder config values; `connect-portal` owns using the AGS CLI to create/select IAM clients, enable login methods such as Device ID when exposed by the CLI, and write real project config.

Configure AGS through `Config/DefaultEngine.ini`: SDK base settings go under `[/Script/AccelByteUe4Sdk.AccelByteSettings]` (client credentials, base URL, namespace) and `[/Script/AccelByteUe4Sdk.AccelByteServerSettings]` (dedicated server settings). `[OnlineSubsystemAccelByte]` is the OSS-layer configuration, on top of those base settings. For Device ID login in an OSS project, use and verify the OSS identity login path rather than direct `FRegistry::User.LoginWithDeviceId(...)`; confirm version-specific signatures against the installed SDK source or AGS tooling. Treat Device ID as development-oriented unless production includes an explicit account-upgrade or account-linking plan.

A failed or unavailable SDK-source lookup is a stop on exact code, not
permission to fill the gap from memory. This applies to every Unreal SDK and
OSS answer, not only to login: when the installed source cannot be read, show
the stable call shape as pseudocode and tell the user to confirm credential
type strings, delegate registration, subsystem accessors, and method signatures
against the installed SDK version or AGS tooling. Present compile-ready code
only when matching installed or version-pinned source established those
details.

## Common gotchas

- **Deprecated methods are a comment, not a compiler error.** In this SDK a deprecated call is usually marked only in the doc comment above the declaration — `@brief [DEPRECATED]`, `[DEPRECATED - Will be removed in <version>]`, or `@deprecated`. A `[[deprecated]]` attribute is used only occasionally, so in most cases the build says nothing and the editor shows no warning. Grepping a header for a matching function name will happily land on one. Read the full comment block above any method before calling it; this is the weakest deprecation signal of any AGS SDK. When the comment names a replacement, that replacement is a candidate and not yet the fix — see `../deprecation-check.md` § Checking the substitute.

- **Public vs. confidential client mixup** — using the dedicated-server SDK with a public client (or vice versa) silently fails at token-exchange time. The error usually shows up in a Lobby or Session call later.
- **UE 5 module renames** — engine version transitions occasionally rename modules; pin SDK version against the engine version when supporting multiple branches.
- **Duplicate AGS plugins** — standalone copies of `AccelByteUe4Sdk`, `OnlineSubsystemAccelByte`, or `AccelByteNetworkUtilities` (for example an older `Plugins/AccelByte/` install) alongside the SDK repo make UnrealBuildTool fail with duplicate module rule definitions. Keep only the copies inside `Plugins/xsolla-accelbyte-services-unreal-sdk`.
- **Empty embedded plugins** — a download-as-zip or a non-recursive clone leaves the embedded AGS plugin directories empty. Run `git submodule update --init --recursive` inside the SDK repo.
- **SSH submodule URLs** — the SDK repo's submodules use `git@github.com:` URLs, so the recursive init fails with `Permission denied (publickey)` on a machine without a GitHub SSH key, even though the repos are public. Retry once with `git -c url."https://github.com/".insteadOf=git@github.com: submodule update --init --recursive`, which changes no configuration. An SSH key, or the persistent `git config --global url."https://github.com/".insteadOf git@github.com:`, are the machine-wide alternatives — confirm before the global one.
- **Submodule pinned at the wrong commit** — `git submodule add` records the default branch's commit, and checking out a tag afterwards moves only the working tree. `git add` the submodule path after the checkout, or the next commit pins the wrong commit; `git submodule status` shows a leading `+` when they differ.
- **P2P net driver config wraps** — `NetDriverDefinitions` entries in `DefaultEngine.ini` must stay on one physical line. If `DriverClassName="/Script/..."` is split across lines, Unreal logs `Bad quoted string` and then fails to create `GameNetDriver`.
- **Non-Git projects** — `git submodule add` requires a parent Git worktree. Use a pinned `git clone --recursive` instead.
- **Local copy drift** — copying from `D:\...` or another local repo makes the workflow non-reproducible. Use a pinned official repo, submodule, clone, or release archive.
- **Drive-wide discovery** — recursive searches such as `Get-ChildItem D:\ -Recurse -Filter AccelByteUe4Sdk` are not part of the installer workflow. They are slow, brittle, and bias the agent toward non-reproducible local state.
- **Config-before-install deadlock** — missing `.env` should not block plugin installation. It only blocks AGS config and login verification.
- **Async ownership** — delegate captures must respect Unreal's GC. Use weak object pointers or `TWeakObjectPtr` to avoid stale captures across async boundaries.

## Where this SDK ends

- **Native C++ projects on a custom (non-Unreal) engine** — integrate via REST + OpenAPI, not the Unreal SDK.
- **Extend SDKs** (Go / Python / C# / Java) — these are unrelated to the Unreal SDK; they're used by Extend apps. Owned by `/xgs-extend`.

## Where to look in the docs

- AccelByte Unreal SDK docs: `https://docs.accelbyte.io/`
- Unreal SDK repo (install source / releases): `https://github.com/xsolla/xsolla-accelbyte-services-unreal-sdk`
- Byte Wars Unreal sample: `https://github.com/xsolla/xsolla-accelbyte-bytewars-unreal-sample`
- Xsolla Login plugin: `https://github.com/xsolla/store-ue4-sdk`
- Embedded Unreal SDK source (API reference): `https://github.com/AccelByte/accelbyte-unreal-sdk-plugin`
- Embedded Unreal OSS source (API reference): `https://github.com/AccelByte/accelbyte-unreal-oss`
- Embedded Unreal Network Utilities source (API reference): `https://github.com/AccelByte/accelbyte-unreal-network-utilities`
