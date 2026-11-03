---
description: Install or scaffold the AGS Unreal SDK in an Unreal Engine project. Installs
  xsolla-accelbyte-services-unreal-sdk (XsollaAccelByteSdk plus the embedded OnlineSubsystemAccelByte,
  AccelByteUe4Sdk, and AccelByteNetworkUtilities) and the Xsolla Login plugin, with
  pinned official sources and OSS identity verification.
last-verified: 2026-09-30
sources:
- https://docs.gamingservices.xsolla.com/gaming-services/services/getting-started/unreal-sdk/
- https://github.com/xsolla/xsolla-accelbyte-services-unreal-sdk
- https://github.com/xsolla/xsolla-accelbyte-bytewars-unreal-sample
- https://github.com/xsolla/store-ue4-sdk
- https://github.com/AccelByte/accelbyte-unreal-oss
- https://github.com/AccelByte/accelbyte-unreal-sdk-plugin
- https://github.com/AccelByte/accelbyte-unreal-network-utilities
see-also:
- '[install-sdk.md](../../../../subskills/install-sdk.md)'
- '[unreal.md](../unreal.md)'
- '[sdk-quickstart.md](../../../init/sdk-quickstart.md)'
- '[connect-portal.md](../../../../subskills/connect-portal.md)'
---

# AGS Unreal SDK Install Reference

Detailed install flow for `/xgs install-sdk` when the detected target is an Unreal Engine project. Install the AGS Unreal SDK and verify that the project can authenticate against AGS.

The Unreal SDK ships as one repo, `xsolla-accelbyte-services-unreal-sdk`. It contains the `XsollaAccelByteSdk` plugin (the Xsolla account login bridge) and embeds the AGS plugins as Git submodules:

- `AccelByteUe4Sdk` — the AGS Unreal SDK
- `OnlineSubsystemAccelByte` — the AGS Unreal Online Subsystem
- `AccelByteNetworkUtilities` — networking helpers used by the OSS

`XsollaAccelByteSdk` also depends on the Xsolla Login plugin (`Xsolla`, from `store-ue4-sdk`), so both repos are installed.

Default to `OnlineSubsystemAccelByte` as the Unreal integration surface. Use direct `AccelByteUe4Sdk` / `FApiClientPtr` calls only when the user explicitly asks for raw SDK integration, is building a low-level wrapper, or the project intentionally does not use Unreal OSS.

## Behavior Constraints

<grounding_rules>

Read `references/sdks/game-engine/unreal.md` before installing. Do not fabricate version compatibility or repo tags.

The SDK repo's README is the authoritative install, `.uproject`, `Build.cs`, and `Config/DefaultEngine.ini` reference. The Byte Wars Unreal sample (`https://github.com/xsolla/xsolla-accelbyte-bytewars-unreal-sample`) is the worked example of a project wired this way — its `.gitmodules`, `.uproject`, and `Build.cs` show the finished shape. Copy its structure, never its pinned versions — a sample trails the latest releases, so resolve every tag with Step 2.

Do not use generic web search for version discovery. Use only the official repo URLs listed in this file and the Unreal reference. To inspect available versions, ask for approval to run targeted Git commands such as `git ls-remote --tags --sort=-v:refname <official-repo-url>` (newest-first) or use a user-provided tag. Resolve a **tag**, not a branch, and cross-check it against the plugin's `.uplugin` `VersionName` (Step 2 gives the exact commands). Select the newest tag compatible with the project's Unreal Engine version — do not pin a remembered version. If the compatible tag is still unclear, ask the user to choose it before installing.

After installing, read the installed SDK README, plugin headers, and sample config for the exact `.uproject`, `Target.cs`, `Build.cs`, and `Config/DefaultEngine.ini` entries before writing configuration. Do not invent Unreal `.ini` key names or module names from memory.

When verifying Unreal C++ edits, read `references/sdks/game-engine/unreal-verification.md`. If Unreal Editor is already running and the Unreal SDK MCP tools are available, prefer `unreal_live_coding_compile`; otherwise use the normal Unreal build command.

</grounding_rules>

<dependency_checks>

Before installing:

1. An Unreal `.uproject` exists and the user confirms this is the target project.
2. The project's Unreal Engine version is 5.2 or newer — the SDK repo's stated minimum. For an older engine, stop and tell the user; do not fall back to a different SDK source.
3. AGS config values are useful for config and verification, but they are not required to install the plugins. If base URL, namespace, or client ID are missing from the project's chosen config source, still install the plugins, then stop before AGS config/login verification and route to `/xgs connect-portal`, which can use the AGS CLI to create/select IAM clients and enable login methods.
4. Unreal engine tooling exists well enough to regenerate or compile project files after installation. Do not run a baseline compile to infer whether AGS plugins are "discoverable through the engine install"; they are project plugins for this workflow.

</dependency_checks>

<action_safety>

- Confirm the install method and versions before running commands.
- Check whether the target Unreal project is inside a Git worktree before choosing the install method.
- For Git-backed game projects, recommend `git submodule add` so the official repos are tracked as external dependencies in `.gitmodules`.
- For non-Git projects, use a pinned recursive `git clone` into `Plugins/`.
- The SDK repo's AGS plugins are Git submodules. A source archive or a non-recursive clone leaves `AccelByteUe4Sdk/`, `OnlineSubsystemAccelByte/`, and `AccelByteNetworkUtilities/` empty — always initialize submodules recursively.
- Never copy plugins from arbitrary local checkouts or another workspace.
- Never search whole local drives (`D:\`, `E:\`, home directories, engine source trees, or other workspaces) for missing plugin directories. A missing plugin directory or a missing `.uproject` plugin dependency means "install from official source", not "discover a local copy".
- If network access is restricted, ask for permission to run the official `git submodule add` or `git clone` command. Do not replace the network install with local-drive discovery.
- If a `git submodule add` or `git clone` fails to authenticate against a private or invite-only repo, authenticate via `gh` or an SSH key and retry. A private repo reports this as `Repository not found` — that is an access problem, not a missing repo, a wrong URL, or a cue to search local drives. The AccelByte preflight's git-acquisition guidance covers the full ladder.
- Do not delete existing plugin directories without explicit user confirmation (see Step 1).
- Show config/code diffs before applying project edits.

</action_safety>

## Workflow

### Step 1: Confirm Unreal

Detect `.uproject`, read the engine version, and confirm with the user if multiple game projects are present.

Check only the target project's `Plugins/` directory and `.uproject` plugin references:

- If `Plugins/xsolla-accelbyte-services-unreal-sdk/` already exists, report its checked-out tag and whether its submodules are initialized, then continue to Step 2 only if the user wants to change versions.
- If the project already has standalone copies of `AccelByteUe4Sdk`, `OnlineSubsystemAccelByte`, or `AccelByteNetworkUtilities` (commonly under `Plugins/AccelByte/`), report them. The SDK repo embeds these same plugins, and two active copies in one project make UnrealBuildTool fail with duplicate module rule definitions. Propose removing the standalone copies (or their submodule entries) as part of the install, and do it only after the user confirms.

Do not search the whole project for `*AccelByte*` as a substitute for installation. The relevant install state is limited to `.uproject`, `Plugins/`, `.gitmodules`, `Config/DefaultEngine.ini`, and the module/target build files.

### Step 2: Pick Versions

Install two official repos:

- `https://github.com/xsolla/xsolla-accelbyte-services-unreal-sdk.git` → `Plugins/xsolla-accelbyte-services-unreal-sdk`
- `https://github.com/xsolla/store-ue4-sdk.git` → `Plugins/store-ue4-sdk` (provides the `Xsolla` plugin that `XsollaAccelByteSdk` depends on)

The embedded AGS plugins are pinned by the SDK repo's own submodule commits — do not re-pin them separately.

Resolve each repo's tag:

1. **Detect the project's Unreal Engine version** (from the `.uproject` engine association / project setup).

2. **List candidate tags, newest-first**, from the official repo:

   ```bash
   git ls-remote --tags --sort=-v:refname <official-repo-url> \
     | grep -v '\^{}' | awk '{print $2}' | sed 's#refs/tags/##'
   ```

   Ignore pre-release tags (`-beta`, `-rc`, `-alpha`) unless the user asks for one.

3. **SDK repo: cross-check the `.uplugin` `VersionName`.** The SDK repo tags as `<year>.<n>`. The `VersionName` of `XsollaAccelByteSdk/XsollaAccelByteSdk.uplugin` on the default branch is the authoritative current release; the tag matching it is the latest:

   ```bash
   curl -fsSL https://raw.githubusercontent.com/xsolla/xsolla-accelbyte-services-unreal-sdk/main/XsollaAccelByteSdk/XsollaAccelByteSdk.uplugin | grep '"VersionName"'
   ```

   Gate engine compatibility on the SDK repo README's requirements at the candidate tag (`Unreal Engine 5.2 or higher` at the time of writing). The embedded `OnlineSubsystemAccelByte` / `AccelByteUe4Sdk` READMEs carry the finer-grained `## Supported Unreal Engine` checklist for the submodule commits that tag pins — read them after checkout if the engine version is near either end of the range.

4. **Xsolla Login plugin: match the engine suffix.** `store-ue4-sdk` tags carry the engine version as a suffix (for example `v<version>_5.7`). Pick the newest tag whose suffix matches the project's `<major>.<minor>` engine version, and cross-check `Xsolla.uplugin` `VersionName`.

5. **Nothing resolvable or signals conflict — ask, don't guess.** When no tag matches the project's engine version or the repo signals can't be read, present the top candidate tags plus the detected engine version and have the user choose. Never pin a guessed version.

Do not search the web for the tag; use only `git ls-remote`, the `.uplugin`/README from the official repos, or a user-provided tag. Select the newest compatible tags, show them to the user, and pin only after they confirm.

### Step 3: Install

If the target project is Git-backed, recommend submodules and show commands shaped like:

```bash
git submodule add https://github.com/xsolla/xsolla-accelbyte-services-unreal-sdk.git Plugins/xsolla-accelbyte-services-unreal-sdk
git -C Plugins/xsolla-accelbyte-services-unreal-sdk checkout <confirmed-sdk-tag>
git submodule add https://github.com/xsolla/store-ue4-sdk.git Plugins/store-ue4-sdk
git -C Plugins/store-ue4-sdk checkout <confirmed-login-plugin-tag>
git add Plugins/xsolla-accelbyte-services-unreal-sdk Plugins/store-ue4-sdk
git submodule update --init --recursive
```

`git submodule add` records the default branch's commit; checking out the tag afterwards moves only the working tree. The `git add` of both paths re-stages the submodules at the confirmed tags — skip it and the next commit pins the wrong commit. Confirm with `git submodule status`: each line must show the confirmed tag, with no leading `+`.

If the target project is not Git-backed, use pinned recursive clones:

```bash
git clone --recursive --branch <confirmed-sdk-tag> https://github.com/xsolla/xsolla-accelbyte-services-unreal-sdk.git Plugins/xsolla-accelbyte-services-unreal-sdk
git clone --branch <confirmed-login-plugin-tag> https://github.com/xsolla/store-ue4-sdk.git Plugins/store-ue4-sdk
```

Do not run `git submodule add` in a non-Git Unreal project; it will fail because there is no parent Git worktree.

After either path, confirm `Plugins/xsolla-accelbyte-services-unreal-sdk/{AccelByteUe4Sdk,OnlineSubsystemAccelByte,AccelByteNetworkUtilities}` each contain a `.uplugin`. An empty directory means the submodules were not initialized — run `git submodule update --init --recursive` inside the SDK repo.

The SDK repo's `.gitmodules` points its three AGS submodules at SSH URLs (`git@github.com:AccelByte/…`), even though those repos are public. Without a GitHub SSH key, the recursive init fails with `Permission denied (publickey)` — an access problem, not a missing repo. Retry the init once over HTTPS, from the project root, without changing any git configuration:

```bash
git -c url."https://github.com/".insteadOf=git@github.com: submodule update --init --recursive
```

The `-c` rewrite applies to that one command only and persists nothing, so it is the first fix to offer. Only if the user wants every future clone on this machine to behave the same way, offer the persistent alternatives — adding an SSH key to their GitHub account, or `git config --global url."https://github.com/".insteadOf git@github.com:`, which is global and stays set, so say so and get approval before running it. `gh auth login` alone does not help here, because it configures HTTPS credentials and these URLs are SSH.

If any install command requires network access and the environment blocks it, request approval for that official command. If a clone fails to authenticate, authenticate with `gh` or SSH and retry the same command. Do not switch to a different repo URL or search local drives.

### Step 4: Configure

Enable the plugins in the `.uproject`:

```json
{ "Name": "Xsolla", "Enabled": true },
{ "Name": "XsollaAccelByteSdk", "Enabled": true }
```

`XsollaAccelByteSdk.uplugin` enables `AccelByteUe4Sdk`, `OnlineSubsystemAccelByte`, and `AccelByteNetworkUtilities` as its own dependencies; list them in the `.uproject` too if the game module calls them directly.

Add the modules the game code uses to `Source/<Game>/<Game>.Build.cs` — `XsollaAccelByteSdk` for Xsolla account login, plus `AccelByteUe4Sdk`, `OnlineSubsystemAccelByte`, and `AccelByteNetworkUtilities` when the game calls them directly:

```csharp
PublicDependencyModuleNames.AddRange(new string[]
{
    "AccelByteUe4Sdk",
    "OnlineSubsystemAccelByte",
    "AccelByteNetworkUtilities",
    "XsollaAccelByteSdk"
});
```

Configure AGS in `Config/DefaultEngine.ini` using the keys the installed SDK README documents: `[OnlineSubsystem]` `DefaultPlatformService=AccelByte`, `[OnlineSubsystemAccelByte]` `bEnabled=true`, and the SDK settings under `[/Script/AccelByteUe4Sdk.AccelByteSettings]` (client) and `[/Script/AccelByteUe4Sdk.AccelByteServerSettings]` (dedicated server) — client ID, namespace, publisher namespace, redirect URI, and base URL. Configure the Xsolla Login plugin (login project ID and related settings) through Project Settings or its `DefaultEngine.ini` section as its README documents; it is needed only for Xsolla account login.

If AGS settings are missing from the project's chosen config source, do only the plugin enable/build-file edits that do not require namespace/client values. Then stop with:

```text
Unreal SDK plugins installed

  Engine:           Unreal Engine <version>
  SDK version:      <pinned SDK tag> (+ Xsolla Login plugin tag)
  Install path:     ./Plugins/xsolla-accelbyte-services-unreal-sdk/
  AGS config:       missing
  Verification:     skipped; AGS config missing

Next step: /xgs connect-portal, then rerun /xgs install-sdk to configure and verify login
```

Do not fall back to integration code or device ID login wiring before the plugin install step is complete.

Do not add empty placeholder values to `Config/DefaultEngine.ini`. If AGS values are missing, hand off to `/xgs connect-portal`; that subskill owns using the AGS CLI to create/select a public IAM client, enable Device ID login when exposed by the CLI, and write real config values into the project's chosen config source.

### Step 5: Verify

Use the OSS identity path for the test login, including device ID login. Confirm a token comes back and a profile call works. Do not verify a default OSS install by calling the raw SDK User API directly.

#### Optional: Xsolla account login

When the user wants players to sign in with an Xsolla account, `XsollaAccelByteSdk` exposes the login in two styles — pick the one that matches how the rest of the project talks to AGS. The delegate types (`FOnXsollaAccelByteLoginSuccess`, cancelled, failed) are the same in both.

OSS style — logs in through `IOnlineIdentityPtr`, so `FXsollaAccelByteLoginResult` carries `LocalUserNum` / `UserNetId`:

```cpp
#include "Auth/XsollaAccelByteAuth.h"
#include "XsollaAccelByteSubsystem.h"

UXsollaAccelByteSubsystem* XsollaSubsystem = UXsollaAccelByteSubsystem::Get(this);
UXsollaAccelByteAuth* XsollaAuth = XsollaSubsystem ? XsollaSubsystem->GetAuth() : nullptr;
```

SDK style — for projects that use the SDK without the OSS; logs in through the API client's User API and leaves the OSS fields empty:

```cpp
#include "Api/XsollaAccelByteAuthApi.h"

AccelByte::Api::XsollaAccelByteAuthPtr XsollaAuth =
    ApiClient->GetApiPtr<AccelByte::Api::XsollaAccelByteAuth>(GetWorld());
```

Both expose `LoginWithXsollaAccount`, `LoginWithXsollaSilentAuth`, `LoginWithXsollaSessionTicket`, and `LoginWithXsollaAccessToken`; read the installed `Public/Auth/XsollaAccelByteAuth.h` for the exact signatures and any additional flows the pinned version adds. `LoginWithXsollaAccount` and `LoginWithXsollaSessionTicket` need a valid `UWorld`, because the login widget and session-ticket exchange come from the Xsolla Login plugin's game-instance subsystem. Each auth object allows one login flow at a time — an overlapping call fails through `OnLoginFailed` with `xsolla-login-in-progress`; retry only after the previous flow finishes. Steam silent auth additionally needs `OnlineSubsystemSteam` on desktop platforms.

### Step 6: Output

End with:

```text
SDK installed

  Engine:           Unreal Engine <version>
  SDK version:      <pinned SDK tag> (+ Xsolla Login plugin tag)
  Install path:     ./Plugins/xsolla-accelbyte-services-unreal-sdk/
  AGS config:       present
  Verification:     OSS identity login OK

Next step: /xgs integrate (start with IAM)
```
