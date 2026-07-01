---
name: xgs-install-cli
description: Install the XGS CLI for namespace and IAM management. Required by `/xgs
  connect-portal` (for IAM client provisioning), and by `/xgs observe` (for read-only
  namespace queries). NOT the same as `extend-helper-cli` - that's an Extend tool
  installed via /xgs-extend.
allowed-tools: Read Bash Glob
model: sonnet
last-verified: 2026-05-09
sources:
- https://github.com/AccelByte/accelbyte-ags-cli/releases/latest
- https://github.com/AccelByte/accelbyte-ags-cli/releases/tag/v0.1.0
see-also:
- '[cli-commands.md](../references/observe/cli-commands.md)'
- '[connect-portal.md](connect-portal.md)'
- '[observe.md](observe.md)'
---

# XGS CLI Installer

Install the XGS CLI on the user's machine. The current CLI binary is `xgs` (`xgs.exe` on Windows). It is used for namespace, IAM, profile, authentication, diagnostics, and generated XGS API commands.

> **Important:** this is the **XGS CLI** (binary: `xgs`), **not** `extend-helper-cli`. The Extend CLI is owned by `/xgs-extend install-cli`.
>
> If the user is asking about `extend-helper-cli` - building, pushing, or deploying Extend apps - route to `/xgs-extend install-cli`.

## Behavior Constraints

<grounding_rules>

- XGS CLI is distributed as prebuilt release archives from `https://github.com/AccelByte/accelbyte-ags-cli/releases/latest`.
- Always fetch the latest release metadata first, then select the asset that matches the user's OS and architecture. Do not pin to `v0.1.0` unless the user asks for that version.
- Use only assets from the official `Xsolla/accelbyte-ags-cli` GitHub release. Do not install from package managers, mirrors, local caches, or the old Bitbucket source checkout as the primary path.
- Verify the downloaded archive with the matching `.sha256` asset before extracting when checksum download is available.
- Build from source only as an explicit fallback when no release asset exists for the user's platform and the user accepts that fallback.

</grounding_rules>

<tool_usage_rules>

- `Bash` for OS / arch detection, release metadata fetch, download, checksum verification, extraction, PATH setup, and verification commands.
- `Read` for `references/observe/cli-commands.md` if the user asks what the CLI can do.
- Don't read other subskills.
- Never use `sudo` without explicit user confirmation. Prefer a user-writable directory on `PATH` first.
- Do not modify shell profiles, PowerShell profiles, or persistent user `PATH` without showing the exact change and receiving confirmation.

</tool_usage_rules>

<dependency_checks>

Before installing:

1. Detect OS and architecture (`uname -s -m` on macOS/Linux; PowerShell equivalent on Windows).
2. Check whether `xgs` is already on `PATH`:
   - macOS/Linux: `command -v xgs && xgs --version`
   - Windows PowerShell: `Get-Command xgs -ErrorAction SilentlyContinue; xgs --version`
3. Check download/extract tools:
   - macOS/Linux: `curl` or `wget`, `tar`, and `shasum` or `sha256sum`.
   - Windows PowerShell: `Invoke-RestMethod` or `curl.exe`, `Expand-Archive`, and `Get-FileHash`.
4. Fetch `https://api.github.com/repos/AccelByte/accelbyte-ags-cli/releases/latest` and select a non-checksum asset for the detected platform.
5. If the CLI is already installed, skip installation unless the user asks to upgrade. Still confirm authentication state with `xgs auth status`.

</dependency_checks>

<action_safety>

Installing the CLI downloads an archive and writes `xgs` / `xgs.exe` into a directory intended to be on the user's `PATH`. Confirm before:

- Downloading the release archive.
- Copying or moving `xgs` / `xgs.exe` into the install directory.
- Creating a user bin directory.
- Modifying persistent user `PATH`.
- Retrying with elevated privileges for a system directory.

Prefer user-writable install locations:

- macOS/Linux: an existing user-writable `PATH` directory such as `$HOME/.local/bin`; create it if the user confirms and it is not present. Use `/usr/local/bin` only if the user asks for a system-wide install or the directory is already writable.
- Windows: a user directory such as `%LOCALAPPDATA%\AccelByte\xgs-cli\bin`; add it to the user's `PATH` only after showing the exact path and receiving confirmation.

If the download succeeds but checksum verification, extraction, or `xgs --version` fails, surface the failure and do not claim installation succeeded.

</action_safety>

<output_contract>

End with an "installed" block:

```
XGS CLI installed

  OS / arch:          <os> <arch>
  Version:            <version>
  Install path:       <path>
  Authenticated:      yes / no - run `xgs auth login` to authenticate

Next step: /xgs connect-portal (if you haven't done it yet)
            or /xgs observe (to query a live namespace)
```

</output_contract>

<completeness_contract>

The install is complete when:

1. The user can run `xgs` from `PATH`, or knows the exact binary path and the exact PATH step still needed.
2. `xgs --version` returns a version string, or `xgs describe` returns structured XGS CLI discovery output. Use `xgs --help` only as a final fallback if `describe` is unavailable.
3. The user knows the next step: authenticate via `xgs auth login` (interactive; don't run the browser flow for them) or use `xgs auth login --grant client-credentials` for headless environments.
4. The "installed" block is printed.

If the CLI was already installed, "complete" means the install confirmation + authentication state are reported; no build was needed.

</completeness_contract>

## Workflow

### Step 1: Detect existing install

macOS / Linux:

```bash
command -v xgs && xgs --version || echo "not installed"
```

Windows PowerShell:

```powershell
Get-Command xgs -ErrorAction SilentlyContinue
xgs --version
```

If installed, capture the version and path. Then run:

```bash
xgs auth status
xgs doctor
```

If authenticated and diagnostics are healthy enough for the user's task, skip the install.

If installed but the user asked to upgrade, continue to the release flow and show the current path/version before replacing anything.

### Step 2: Detect platform and fetch latest release

macOS / Linux:

```bash
uname -s -m
curl -fsSL https://api.github.com/repos/AccelByte/accelbyte-ags-cli/releases/latest
```

Windows PowerShell:

```powershell
[System.Runtime.InteropServices.RuntimeInformation]::OSArchitecture
Invoke-RestMethod -Uri https://api.github.com/repos/AccelByte/accelbyte-ags-cli/releases/latest
```

Capture the release `tag_name`, `html_url`, asset names, and `browser_download_url` values. Do not assume `v0.1.0` is still latest.

### Step 3: Resolve the release asset

Map the platform to the release asset name pattern. Select the actual matching asset from the latest release metadata, plus its matching `.sha256` asset:

| Platform | Architecture | Preferred asset |
|---|---|---|
| macOS | Apple Silicon / `arm64` / `aarch64` | `xgs-aarch64-apple-darwin.tar.gz` |
| macOS | Intel / `x86_64` | `xgs-x86_64-apple-darwin.tar.gz` |
| Linux glibc | `x86_64` | `xgs-x86_64-unknown-linux-gnu.tar.gz` |
| Linux glibc | `arm64` / `aarch64` | `xgs-aarch64-unknown-linux-gnu.tar.gz` (verify this asset exists in the latest release with `curl https://api.github.com/repos/AccelByte/accelbyte-ags-cli/releases/latest \| jq '.assets[].name'`) |
| Linux musl / Alpine | `x86_64` | `xgs-x86_64-unknown-linux-musl.tar.gz` |
| Linux musl / Alpine | `arm64` / `aarch64` | `xgs-aarch64-unknown-linux-musl.tar.gz` |
| Windows | `x86_64` / AMD64 | `xgs-x86_64-pc-windows-msvc.zip` |

If Linux libc is unclear, default to GNU for normal desktop/server distributions and musl for Alpine. If the detected OS/arch has no release asset, stop and say exactly which platform was unsupported. Offer source build only as a fallback, not as the normal install flow.

### Step 4: Choose install directory

Choose a user-writable directory that is or can become part of user `PATH`:

- macOS/Linux: prefer `$HOME/.local/bin/xgs`. If `$HOME/.local/bin` is not on `PATH`, show the PATH line the user needs to add and ask whether to create/use it anyway. If the user asks for a system-wide install, use `/usr/local/bin/xgs` and ask before using `sudo`.
- Windows: prefer `%LOCALAPPDATA%\AccelByte\xgs-cli\bin\xgs.exe`. If that directory is not on the user `PATH`, show the exact user PATH addition and ask before applying it.

Show the plan before downloading:

```
Will install XGS CLI from the latest GitHub release.

  Release:      <tag_name>
  Asset:        <asset name>
  Checksum:     <asset name>.sha256
  Install path: <path to xgs or xgs.exe>

Continue? (yes/no)
```

### Step 5: Download, verify, and extract

macOS / Linux:

```bash
tmpdir="$(mktemp -d)"
curl -fsSL "<asset-browser-download-url>" -o "$tmpdir/<asset>"
curl -fsSL "<sha256-browser-download-url>" -o "$tmpdir/<asset>.sha256"
(cd "$tmpdir" && shasum -a 256 -c "<asset>.sha256")
tar -xzf "$tmpdir/<asset>" -C "$tmpdir"
install -m 0755 "$tmpdir/xgs" "<install-path>"
xgs --version
```

On macOS, the first run of `xgs` may be blocked by Gatekeeper. Go to System Settings → Privacy & Security and click Allow Anyway, then re-run `xgs --version`.


If `shasum` is unavailable and `sha256sum` is available, use `sha256sum -c` instead.

Windows PowerShell:

```powershell
$Tmp = Join-Path $env:TEMP ("xgs-cli-" + [guid]::NewGuid())
New-Item -ItemType Directory -Path $Tmp | Out-Null
Invoke-RestMethod -Uri "<asset-browser-download-url>" -OutFile (Join-Path $Tmp "<asset>")
Invoke-RestMethod -Uri "<sha256-browser-download-url>" -OutFile (Join-Path $Tmp "<asset>.sha256")
$Expected = (Get-Content (Join-Path $Tmp "<asset>.sha256")).Split(" ")[0].ToLower()
$Actual = (Get-FileHash (Join-Path $Tmp "<asset>") -Algorithm SHA256).Hash.ToLower()
if ($Expected -ne $Actual) { throw "Checksum mismatch" }
Expand-Archive (Join-Path $Tmp "<asset>") -DestinationPath $Tmp
New-Item -ItemType Directory -Path "<install-dir>" -Force | Out-Null
Copy-Item (Join-Path $Tmp "xgs.exe") "<install-path>" -Force
xgs --version
```

If `xgs --version` fails because the install directory is not yet on `PATH`, run the binary by direct path to verify, then complete the PATH step below.

### Step 6: Ensure `xgs` is on PATH

macOS / Linux:

- If installing into a directory already on `PATH`, no profile change is needed.
- If installing into `$HOME/.local/bin` and it is not on `PATH`, show the shell-specific command the user can run, or ask before appending it to the appropriate shell profile.

Windows PowerShell:

- Check whether the install directory is already in the user PATH.
- If not, show the exact command and ask before applying it:

```powershell
[Environment]::SetEnvironmentVariable(
  "Path",
  [Environment]::GetEnvironmentVariable("Path", "User") + ";<install-dir>",
  "User"
)
```

Tell the user to open a new shell after a persistent PATH change. In the current PowerShell session, prepend the directory to `$env:Path` for verification only.

### Step 7: Authenticate (interactive - point at it, don't run)

For interactive use with a public IAM client:

```bash
xgs auth login
```

Public IAM clients must allow the redirect URI `http://127.0.0.1:8080` unless the user passes a different `--port`.

For CI or service-to-service use with a confidential IAM client:

```bash
xgs auth login --grant client-credentials
```

Then verify:

```bash
xgs auth status
xgs doctor
```

### Step 8: Print the "installed" block

Per `output_contract`.

## Examples

### Already installed

```
User: /xgs install-cli

Skill: Checking for existing install...
       OK xgs 0.1.0 already installed at /usr/local/bin/xgs
       OK auth status checked with `xgs auth status`

       XGS CLI installed

         OS / arch:        darwin arm64
         Version:          0.1.0
         Install path:     /usr/local/bin/xgs
         Authenticated:    yes

       Next step: /xgs connect-portal - looks like you're set up to go.
```

### Fresh release install

```
User: /xgs install-cli

Skill: Checking for existing install... not found.
       Detected: windows x86_64.
       Latest release: v0.1.0
       Asset: xgs-x86_64-pc-windows-msvc.zip

       I will download the release archive, verify its .sha256 checksum,
       extract xgs.exe, and place it at:
         C:\Users\you\AppData\Local\AccelByte\xgs-cli\bin\xgs.exe
       Confirm? (y/n)

User: y

Skill: OK checksum verified
       OK xgs --version

       XGS CLI installed

         OS / arch:        windows x86_64
         Version:          0.1.0
         Install path:     C:\Users\you\AppData\Local\AccelByte\xgs-cli\bin\xgs.exe
         Authenticated:    no - run `xgs auth login` to authenticate

       Next step: run `xgs auth login` (interactive), then `/xgs connect-portal`.
```

### Wrong CLI requested

```
User: /xgs install-cli - I need to deploy an Extend app.

Skill: That's the Extend CLI (extend-helper-cli), not the XGS CLI.
       Two different tools. Run /xgs-extend install-cli instead - it
       owns extend-helper-cli setup.

       (`/xgs install-cli` installs the XGS CLI for namespace and IAM
       management - not what you need for Extend deploys.)
```

## Error handling

- **GitHub release metadata fetch fails** - show the error and stop. If the user approves, retry with their proxy/auth/network settings. Do not fall back to stale asset names without release metadata unless the user explicitly asks for a pinned version.
- **No matching asset** - report the detected OS/arch and the assets present in the latest release. Offer source build as a fallback only if the user wants it.
- **Checksum mismatch** - stop, delete the downloaded archive if possible, and tell the user the expected and actual hashes.
- **Archive does not contain `xgs` / `xgs.exe`** - stop and report the asset name; the release format may have changed and this skill needs updating.
- **Install succeeds but `xgs` is not on `PATH`** - report the direct binary path and offer the PATH setup.
- **Multiple versions present** - surface each path and version; ask which one the user wants to use.
- **User asked for the Extend CLI by mistake** - route to `/xgs-extend install-cli`.
