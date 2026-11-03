---
last-verified: 2026-09-30
sources:
- https://docs.accelbyte.io/
- https://docs.gamingservices.xsolla.com/gaming-services/services/getting-started/unity-sdk/
- https://github.com/xsolla/xsolla-accelbyte-services-unity-sdk
- https://github.com/xsolla/xsolla-accelbyte-bytewars-unity-sample
- https://github.com/AccelByte/accelbyte-unity-sdk
- https://github.com/AccelByte/accelbyte-unity-networking
see-also:
- '[deprecation-check.md](../deprecation-check.md)'
- '[unreal.md](unreal.md)'
- '[godot.md](godot.md)'
- '[roblox.md](roblox.md)'
- '[typescript.md](../web/typescript.md)'
- '[install-sdk.md](../../../subskills/install-sdk.md)'
- '[unity-install.md](unity/install.md)'
---

# SDK — Unity

The AGS **Unity SDK** for game clients and dedicated game servers. Requires Unity 2021.3 or later (the SDK package's `package.json` `unity` field is the authoritative minimum). Wraps the AGS REST + OpenAPI surface; same module shape as the Unreal, Godot, and Roblox SDKs.

> **Versions move.** Treat the Unity version range above as a starting point. Do not use generic web search to discover compatible tags. Resolve the version with the flow in `references/sdks/game-engine/unity/install.md` Step 2 — `git ls-remote` for the available tags and the repo `package.json` (`version` + minimum `unity`) for the current release — or use a user-provided tag. Do not pin a remembered version.

---

## What's in scope here

- Installation path: the SDK package `com.xsolla.accelbyte` from `https://github.com/xsolla/xsolla-accelbyte-services-unity-sdk.git`, added to the project as a recursive Git checkout (submodule or clone) and referenced from `Packages/manifest.json` with a `file:` path. A UPM Git URL cannot install it, because UPM does not fetch the Git submodules it depends on.
- What the package contains:
  - the AGS Unity SDK (`com.accelbyte.unitysdk`, upstream `https://github.com/AccelByte/accelbyte-unity-sdk`), embedded as a submodule under `Plugins/com.AccelByte.SDK`;
  - the AGS networking package (`com.accelbyte.networking`, upstream `https://github.com/AccelByte/accelbyte-unity-networking`), embedded under `Plugins/com.AccelByte.Networking`, used for peer-to-peer (P2P) multiplayer over WebRTC;
  - an Xsolla account login bridge (`Xsolla.AccelByte` namespace) that signs a player into AGS with an Xsolla account.
- Required companion: the Xsolla commerce SDK, `com.xsolla.commerce-sdk` from `https://github.com/xsolla/store-unity-sdk.git?path=Assets/Xsolla`. Resolve its version from GitHub's "Latest release" (`https://api.github.com/repos/xsolla/store-unity-sdk/releases/latest`, field `tag_name`) and pin that exact tag — never from a sorted tag list, whose mixed spellings put a non-latest tag first.
- Module structure: the Unity SDK exposes services per AGS module under `AccelByte.*` namespaces. The networking package builds on the Unity SDK. Do not add `com.accelbyte.unitysdk` or `com.accelbyte.networking` separately — the package already embeds them.
- Convention: callback-based async with optional `async/await` wrappers depending on SDK version. (Verify against SDK release notes.)
- Build target shape: client builds use a public IAM client; dedicated server builds use a confidential IAM client with a server secret.

`references/sdks/game-engine/unity/install.md` is the operational install flow used by `/xgs install-sdk` for Unity projects. This file is the conceptual "what is the Unity SDK?" reference.

## Install workflow

Add the SDK repo at a pinned tag, with its submodules, next to `Packages/`, then reference it from `Packages/manifest.json`:

```bash
git submodule add https://github.com/xsolla/xsolla-accelbyte-services-unity-sdk.git local-packages/XsollaSDK
git -C local-packages/XsollaSDK checkout <tag>
git add local-packages/XsollaSDK
git submodule update --init --recursive
```

```json
{
  "dependencies": {
    "com.xsolla.accelbyte": "file:../local-packages/XsollaSDK",
    "com.xsolla.commerce-sdk": "https://github.com/xsolla/store-unity-sdk.git?path=Assets/Xsolla#<tag>"
  }
}
```

The Byte Wars Unity sample (`https://github.com/xsolla/xsolla-accelbyte-bytewars-unity-sample`) is wired exactly this way; copy its structure, never its pinned versions, which trail the latest releases. Pin tags compatible with the project's Unity version. Do not copy package directories from arbitrary local checkouts. If UPM cannot resolve a Git URL because the repo is private or invite-only, authenticate rather than substituting a local copy — UPM uses the system `git`, so `gh` or an SSH key unblocks the same URL (see the AccelByte preflight's git-acquisition guidance).

## Common gotchas

- **Deprecated methods carry `[Obsolete]`, and often nothing else.** The attribute produces a compiler warning (`CS0612` / `CS0618`) rather than an error, so the build still succeeds and the warning is easy to lose in Unity's output. Many occurrences are the bare `[Obsolete]` with no message, which names no replacement at all — in that case the substitute has to come from the AGS release notes or the pinned SDK source, not from a similarly named method. Whichever way you find it, see `../deprecation-check.md` § Checking the substitute before adopting it.

- **iOS / Android build settings** — iOS and Android AGS SDK support lives in separate repositories (see AccelByte GitHub for iOS and Android Google packages); platform-specific OAuth flows also require their respective platform SDKs.
- **AOT-only platforms** (iOS, consoles) — Reflection-heavy patterns can hit IL2CPP edge cases; favor the SDK's typed call paths.
- **Domain reload between Editor sessions** — re-initialization of the SDK after a domain reload is a common source of "first call fails, second call succeeds" bugs.
- **Unpinned versions** — a branch checkout or a branch-only package URL can drift. Pin tags for reproducible game builds.
- **Empty embedded packages** — a download-as-zip or a non-recursive clone leaves `Plugins/com.AccelByte.SDK` and `Plugins/com.AccelByte.Networking` empty, and every AGS call fails to compile. Run `git submodule update --init --recursive`.
- **Duplicate AGS packages** — listing `com.accelbyte.unitysdk` or `com.accelbyte.networking` in `Packages/manifest.json` alongside `com.xsolla.accelbyte` loads the same assemblies twice. Keep only the package.
- **Duplicate `websocket-sharp`** — the commerce SDK ships `websocket-sharp.dll`, so a project that already bundles `websocket-sharp` (as a DLL or as source, e.g. inside a netcode websocket transport package) fails to compile with `CS0121` ambiguous-call errors. Keep one copy — the commerce SDK's DLL — and adapt any code that relied on APIs only the other copy had. The Byte Wars Unity sample removes its bundled source and adjusts its transport for exactly this.

## Where this SDK ends

- **Custom (non-Unity) engine** — integrate via REST + OpenAPI, not the Unity SDK.
- **Extend SDKs** (Go / Python / C# / Java) — unrelated to the Unity SDK; for Extend apps. Owned by `/xgs-extend`.

## Where to look in the docs

- AccelByte Unity SDK docs: `https://docs.accelbyte.io/`
- Unity SDK package (install source / releases): `https://github.com/xsolla/xsolla-accelbyte-services-unity-sdk`
- Byte Wars Unity sample: `https://github.com/xsolla/xsolla-accelbyte-bytewars-unity-sample`
- Embedded Unity SDK source (API reference): `https://github.com/AccelByte/accelbyte-unity-sdk`
- Embedded Unity Networking source (API reference): `https://github.com/AccelByte/accelbyte-unity-networking`
