---
description: Install or scaffold the AGS Unity SDK in a Unity project. Adds xsolla-accelbyte-services-unity-sdk
  (package com.xsolla.accelbyte, which embeds the AGS Unity SDK and networking packages)
  plus the Xsolla commerce SDK it depends on.
last-verified: 2026-09-30
sources:
- https://github.com/xsolla/xsolla-accelbyte-services-unity-sdk
- https://github.com/xsolla/xsolla-accelbyte-bytewars-unity-sample
- https://github.com/xsolla/store-unity-sdk
- https://github.com/AccelByte/accelbyte-unity-sdk
- https://github.com/AccelByte/accelbyte-unity-networking
- https://docs.accelbyte.io/
- https://docs.gamingservices.xsolla.com/gaming-services/services/getting-started/unity-sdk/
see-also:
- '[install-sdk.md](../../../../subskills/install-sdk.md)'
- '[unity.md](../unity.md)'
- '[sdk-quickstart.md](../../../init/sdk-quickstart.md)'
- '[connect-portal.md](../../../../subskills/connect-portal.md)'
---

# AGS Unity SDK Install Reference

Detailed install flow for `/xgs install-sdk` when the detected target is a Unity project. Install the AGS Unity SDK and verify that the project can authenticate against AGS.

The Unity SDK ships as one package, `com.xsolla.accelbyte`, from `xsolla-accelbyte-services-unity-sdk`. It adds the Xsolla account login bridge and embeds, as Git submodules under its `Plugins/` folder, the AGS Unity SDK (`com.accelbyte.unitysdk`) and the AGS networking package (`com.accelbyte.networking`). It depends on the Xsolla commerce SDK (`com.xsolla.commerce-sdk`) and `com.unity.nuget.newtonsoft-json`.

Because the AGS packages are submodules, a Unity Package Manager Git URL cannot install the SDK repo — UPM does not fetch submodules. Add the SDK repo to the project with Git (submodule or clone, recursively) and reference it from `Packages/manifest.json` with a `file:` path.

## Behavior Constraints

<grounding_rules>

Read `references/sdks/game-engine/unity.md` before installing. Do not fabricate Unity compatibility or package tags.

The SDK repo's README is the authoritative install and configuration reference. The Byte Wars Unity sample (`https://github.com/xsolla/xsolla-accelbyte-bytewars-unity-sample`) is the worked example of a project wired this way — its `.gitmodules` and `Packages/manifest.json` show the finished shape. Copy its structure, never its pinned versions — a sample trails the latest releases, so resolve every tag with Step 2.

Do not use generic web search for version discovery. Resolve the version from the official repo only — `git ls-remote` for the available tags and the repo's `package.json` (`version` and `unity` fields) for the current release and its minimum Unity version. Step 2 gives the exact procedure. If the resolved tag is still ambiguous, ask the user to choose it before installing.

</grounding_rules>

<dependency_checks>

Before installing:

1. `Assets/` and `ProjectSettings/ProjectVersion.txt` exist and the user confirms this is the target Unity project.
2. AGS config values are useful for config and verification, but they are not required to install the packages. If base URL, namespace, or client ID are missing from the project's chosen config source, still install the packages, then stop before AGS config/login verification and route to `/xgs connect-portal`.
3. Git is available — the SDK repo is installed as a recursive Git checkout, not a UPM Git URL.

</dependency_checks>

<action_safety>

- Confirm package versions or tags before editing `Packages/manifest.json` or `.gitmodules`.
- Install only from the official repos listed in this file.
- Always initialize the SDK repo's submodules recursively. A source archive or a non-recursive clone leaves `Plugins/com.AccelByte.SDK/` and `Plugins/com.AccelByte.Networking/` empty, and the project fails to compile against the AGS APIs.
- Do not also add `com.accelbyte.unitysdk` or `com.accelbyte.networking` to `Packages/manifest.json` — the SDK repo already embeds them, and a second copy duplicates their assemblies. If the project already lists either, report it and propose removing those entries; remove them only after the user confirms.
- The commerce SDK ships its own `websocket-sharp.dll` (`Core/Plugins/websocket-sharp.dll`). If the project already carries `websocket-sharp` — as a DLL, or as source inside another package (Byte Wars' `com.community.netcode.transport.websocket` bundles it under `Runtime/Libraries/websocket-sharp`) — the two copies collide and every call into it fails with `CS0121` "The call is ambiguous". Report it in Step 1 and propose keeping only the commerce SDK's DLL; remove the project's copy only after the user confirms, and flag any project code that used APIs the stock DLL lacks (Byte Wars' transport calls a `bool`-returning `Connect()` and `WebSocketServer.AllowForwardedRequest`, both of which need adapting). The Byte Wars Unity sample is resolved exactly this way.
- If a clone or submodule add fails to authenticate because the repo is private or invite-only, authenticate rather than copy locally — `gh` (which configures git's credential helper) or an SSH key. The AccelByte preflight's git-acquisition guidance covers the full ladder.
- Do not copy package directories from arbitrary local checkouts or another workspace.
- Show the manifest/config diff before applying edits.

</action_safety>

## Workflow

### Step 1: Confirm Unity

Read `ProjectSettings/ProjectVersion.txt`, detect `Packages/manifest.json`, and confirm with the user if multiple Unity projects are present. Note any existing `com.accelbyte.unitysdk`, `com.accelbyte.networking`, `com.xsolla.accelbyte`, or `com.xsolla.commerce-sdk` entries.

Also check for an existing `websocket-sharp` anywhere in the project — a `websocket-sharp.dll` or a `websocket-sharp` source folder under `Assets/`, `Packages/`, or a local package — and report it before installing (see `<action_safety>`).

### Step 2: Pick Packages And Resolve The Latest Compatible Tag

Install the official package set:

- Required: `com.xsolla.accelbyte` from `https://github.com/xsolla/xsolla-accelbyte-services-unity-sdk.git` (recursive Git checkout, referenced by `file:` path)
- Required: `com.xsolla.commerce-sdk` from `https://github.com/xsolla/store-unity-sdk.git?path=Assets/Xsolla` (UPM Git URL)

Do not pin a tag from memory — that is how stale versions get installed. Resolve the newest tag the project's Unity version supports:

1. **Detect the project's Unity version** from `ProjectSettings/ProjectVersion.txt` (the `m_EditorVersion` line).

2. **List the available tags, newest-first**, straight from the official repo:

   ```bash
   git ls-remote --tags --sort=-v:refname https://github.com/xsolla/xsolla-accelbyte-services-unity-sdk.git \
     | grep -v '\^{}' | awk '{print $2}' | sed 's#refs/tags/##'
   ```

   Ignore pre-release tags (`-beta`, `-rc`, `-alpha`) unless the user explicitly asks for one. The SDK repo tags as `<year>.<n>`.

3. **Cross-check `package.json` — do not trust raw tag order.** Confirm the real current release, its minimum Unity version, and the commerce SDK version it depends on:

   ```bash
   curl -fsSL https://raw.githubusercontent.com/xsolla/xsolla-accelbyte-services-unity-sdk/main/package.json \
     | grep -E '"version"|"unity"|"com.xsolla.commerce-sdk"'
   ```

   The `version` field is the authoritative current release; the matching Git tag is the intended latest. The `unity` field is the package's **minimum** supported Unity version. The `com.xsolla.commerce-sdk` dependency is the minimum commerce SDK version — pin a `store-unity-sdk` release at or above it.

   Resolve the commerce SDK release with one call — GitHub's own "Latest release" — never by listing or sorting tags:

   ```bash
   curl -fsSL https://api.github.com/repos/xsolla/store-unity-sdk/releases/latest | grep '"tag_name"'
   ```

   Pin exactly that `tag_name`. Then confirm it at that tag — `curl -fsSL https://raw.githubusercontent.com/xsolla/store-unity-sdk/<tag_name>/Assets/Xsolla/package.json | grep -E '"version"|"unity"'` — is at or above the SDK's required minimum and supports the project's Unity version. The repo's tags mix spellings and include dated and test tags, so a version-sorted tag list or `git ls-remote --sort` puts a non-latest tag first; do not pick from it, and do not reuse a tag seen in a sample project or elsewhere. Only if the latest release fails the Unity check, step back through the Releases list (`/releases`, newest published first) to the newest one that passes.

4. **Apply the compatibility gate.** Install the newest release only when the project's Unity version ≥ the package's `unity` minimum. Otherwise step back to the newest tag that still satisfies it.

5. **If `package.json` can't be read**: do not fall back to raw tag order. **State that the current release and minimum Unity version could not be auto-verified from the repo**, present the top candidate tags, and confirm with the user before pinning.

Propose the resolved tags as the default, show them to the user alongside the detected Unity version, and pin them only after they confirm.

### Step 3: Install

Add the SDK repo next to the project's `Packages/` folder. The conventional location is `local-packages/XsollaSDK`.

If the project is Git-backed:

```bash
git submodule add https://github.com/xsolla/xsolla-accelbyte-services-unity-sdk.git local-packages/XsollaSDK
git -C local-packages/XsollaSDK checkout <resolved-tag>
git add local-packages/XsollaSDK
git submodule update --init --recursive
```

`git submodule add` records the default branch's commit; checking out the tag afterwards moves only the working tree, so the `git add` re-stages the submodule at the resolved tag. Skip it and the next commit pins the wrong commit. `git submodule status` must show the tag with no leading `+`.

If the project is not Git-backed:

```bash
git clone --recursive --branch <resolved-tag> https://github.com/xsolla/xsolla-accelbyte-services-unity-sdk.git local-packages/XsollaSDK
```

Confirm `local-packages/XsollaSDK/Plugins/com.AccelByte.SDK/package.json` exists — if not, the submodules were not initialized.

Then edit `Packages/manifest.json`:

```json
{
  "dependencies": {
    "com.xsolla.accelbyte": "file:../local-packages/XsollaSDK",
    "com.xsolla.commerce-sdk": "https://github.com/xsolla/store-unity-sdk.git?path=Assets/Xsolla#<resolved-commerce-tag>"
  }
}
```

### Step 4: Configure

Configure AGS with the SDK's own config assets and editor windows, as the SDK repo README documents: `AccelByte > Edit Client Settings` (base URL, redirect URI, namespace, OAuth client) and `AccelByte > Edit Server Settings` (dedicated server). Wire them to the project's chosen config source when AGS values are available. Keep secrets out of client builds; Unity game clients use a public IAM client.

Xsolla login settings live in the Xsolla SDK's own `Resources/XsollaSettings` asset; configure them only when the project uses Xsolla account login.

If AGS values are missing, do not create placeholder config values. Stop after package installation and route to `/xgs connect-portal`.

### Step 5: Verify

Run the Unity SDK test login from `references/init/sdk-quickstart.md`. Confirm a token comes back and a profile call works. If verification fails, route to `/xgs debug` or `references/debug/auth-failures.md`.

#### Optional: Xsolla account login

When the user wants players to sign in with an Xsolla account, the SDK exposes the login as an extension on the AGS API client, in the `Xsolla.AccelByte` namespace (assembly `Xsolla.AccelByte`, auto-referenced):

```csharp
using AccelByte.Core;
using Xsolla.AccelByte;

AccelByteSDK.GetClientRegistry().GetApi().GetXsollaAuth().LoginWithXsollaAccount(result =>
{
    if (result.IsError)
    {
        Debug.LogError(result.Error.error_description);
        return;
    }

    // result.Value is the AGS TokenData.
});
```

`XsollaAccelByteSDK.Auth` is the same object through a static facade. It also exposes `LoginWithXsollaSilentAuth`, `LoginWithXsollaAccessToken`, and `Logout`; read the installed `Runtime/Api/XsollaAuth/IXsollaAccelByteAuth.cs` for the exact signatures and any additional flows the pinned version adds.

### Step 6: Output

End with:

```text
SDK installed

  Engine:           Unity <version>
  SDK version:      <pinned SDK tag> (+ commerce SDK tag)
  Install path:     local-packages/XsollaSDK (Packages/manifest.json)
  AGS config:       present / missing - <reason>
  Verification:     test login OK

Next step: /xgs integrate (start with IAM)
```
