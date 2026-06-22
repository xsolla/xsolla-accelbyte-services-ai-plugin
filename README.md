# xsolla-ai-plugins

![version](https://img.shields.io/badge/version-0.3.0-blue)

AI coding agents, skills, and MCP servers for Xsolla Gaming Services.

## How it works

Once installed, skills activate automatically when your AI assistant recognizes a relevant Xsolla Gaming Services question — no special commands needed. You can also invoke any skill directly using its slash command.

For connecting your assistant to a live Xsolla Gaming Services environment, each skill can configure MCP servers on a per-project basis — your assistant will walk you through it when you're ready.


## Skills

- **xsolla** — Use before working with Xsolla skills or when a request mentions Xsolla, XGS, AMS, Extend, Matchmaking, ADT, IAM, namespaces, SDKs, Xsolla CLI, or Xsolla MCP servers. Establishes Xsolla skill routing, grounding rules, and host-native progress tracking across harnesses.
### xgs

Xsolla Gaming Services (XGS) is the managed backend that handles player accounts, sessions, matchmaking, leaderboards, achievements, the item store, wallet, and more — so you can focus on building your game.

#### What it covers

The full XGS platform: player authentication (IAM), real-time lobby and presence, sessions and matchmaking, leaderboards, achievements, item store, wallet, entitlements, and namespace management.

#### Examples

```
/xgs matchmaking plan
```
```
/xgs matchmaking debug
```
```
/xgs ams fleet
```
```
/xgs ams debug
```
```
/xgs integrate
```
```
/xgs doctor
```

#### What you can do

- **Set up a new project** — `/xgs init` walks you through namespace setup, SDK install, and IAM client config from scratch.
- **Integrate a feature** — `/xgs integrate` guides you module by module: auth, lobby, matchmaking, store, achievements, and more.
- **Install the SDK** — `/xgs install-sdk` detects your engine (Unreal, Unity, Godot, web) and runs the right installer.
- **Debug a live issue** — `/xgs debug` traces auth errors, lobby disconnects, matchmaking timeouts, and store failures.
- **Diagnose without touching anything** — `/xgs doctor` walks from symptom to root cause, then hands off to the right fix.
- **Explore your namespace** — `/xgs explore` gives you a read-only overview of what's configured in your XGS environment.
- **Plan your next feature** — `/xgs wizard` helps you decide what to build next and produces an implementation plan.
- **Plan and debug matchmaking** — `/xgs matchmaking plan` and `/xgs matchmaking debug` cover rules, tickets, MMR, pools, and X-Ray.
- **Operate dedicated servers** — `/xgs ams fleet` and `/xgs ams debug` cover fleet sizing, uploads, AMS Simulator, and claimability.

Legacy Matchmaking and AMS compatibility shims remain for one release. New prompts should use `/xgs matchmaking ...` and `/xgs ams ...`.

#### Intended workflow

1. **New to XGS?** `/xgs ask` explains what XGS is and which modules cover your needs.
2. **Starting a project** — `/xgs init` does the full setup: picks modules, bootstraps your namespace and IAM client, installs the SDK and CLI. Or step through it manually: `/xgs wizard` → `/xgs connect-portal` → `/xgs install-sdk` → `/xgs install-cli`.
3. **Taking stock of an existing namespace** — `/xgs explore` gives you a read-only overview of what's already configured before you touch anything.
4. **Wiring XGS into your game** — `/xgs integrate` walks you module by module: auth, lobby, matchmaking, store, achievements, and more.
5. **Something broken?** `/xgs doctor` narrows the symptom to a cause, then `/xgs debug` traces the failure in your running game.
6. **Checking live state** — `/xgs observe` pulls logs and signals from a deployed namespace. Pair it with the XGS API MCP server for real-time data.

### xgs-extend

XGS Extend lets you run custom server-side game logic — matchmaking filters, leaderboard tiebreakers, anti-cheat hooks, custom statistics, and more — as lightweight services deployed on Xsolla's infrastructure, without managing your own servers.

#### What it covers

Picking the right Extend pattern, scaffolding a new service, defining its API, running it locally, deploying it to XGS, and debugging it in production.

#### Examples

```
/xgs-extend What Extend pattern fits a custom matchmaking filter?
```
```
/xgs-extend Scaffold a new Override service for leaderboard ranking
```
```
/xgs-extend My service won't start after deploy — help me debug it
```

#### What you can do

- **Plan your service** — `/xgs-extend wizard` helps you pick the right pattern (Override, Custom Function, Event Handler) for your use case.
- **Scaffold a project** — `/xgs-extend init` sets up a new service from an official template, with dependencies and tooling ready.
- **Define the interface** — `/xgs-extend proto` helps you write the protobuf definition for your service's API.
- **Run and test locally** — `/xgs-extend test` runs your service against a local XGS environment before you deploy.
- **Deploy to XGS** — `/xgs-extend deploy` packages and pushes your service to your XGS namespace.
- **Check logs and health** — `/xgs-extend observe` and `/xgs-extend debug` trace what's happening once it's live.
- **Set up CI** — `/xgs-extend ci` wires automated builds and deploys into your pipeline.

#### Intended workflow

1. **Not sure where to start?** `/xgs-extend ask` explains Extend patterns and when to use each one.
2. **Planning a multi-app project?** `/xgs-extend design` helps you shape the architecture before writing a line of code (optional for single-service work).
3. **Starting a service** — `/xgs-extend init` does the full setup: scaffolds a template, installs dependencies and the CLI, and optionally sets up MCP servers. Or step through it: `/xgs-extend wizard` → `/xgs-extend install-dep` → `/xgs-extend install-cli`.
4. **Iterating** — `/xgs-extend proto` after SDK or contract changes, `/xgs-extend debug` to run locally, `/xgs-extend test` for unit, integration, and contract tests.
5. **Ready to ship** — `/xgs-extend deploy` builds, pushes, and deploys to XGS. `/xgs-extend ci` wires it into GitHub Actions or GitLab CI.
6. **In production** — `/xgs-extend observe` for logs and health, `/xgs-extend doctor` if something's off, `/xgs-extend upgrade` for SDK or proto version bumps.


## MCP Servers

### XGS API MCP Server

Connects your AI assistant directly to your live XGS environment. Instead of guessing, it can read your actual namespace config, check API responses, and give advice grounded in your real setup.

Useful when debugging a live integration or validating how your game's backend is actually configured.


### XGS Extend SDK MCP Server

Gives your AI assistant direct access to Xsolla Extend SDK types, functions, and models while you code. Supports Go, Java, Python, and C#.

Instead of hallucinating API shapes, your assistant can look them up — making AI-generated Extend code significantly more accurate.


### Xsolla Unity MCP

Adds Unity-specific Xsolla tooling, starting with deterministic XGS uGUI prefab generation.

Your assistant can discover project style, inspect XGS kit/spec drift, validate shared XGS recipes, resolve Unity prefab specs, and generate typed TMP/uGUI screens through the live editor bridge or Unity batch mode.


### Xsolla Unreal SDK MCP Server

Indexes the Xsolla Unreal SDK - classes, methods, code snippets, and ready-made Slate UI panels for Login, Achievements, and Matchmaking.

Your assistant can search real SDK symbols and examples instead of guessing, making Unreal Engine integration with Xsolla significantly more reliable.



## Installation

### Claude Code

**CLI:**

```
/plugin marketplace add xsolla/xsolla-gaming-services-ai-plugin
/plugin install xsolla-ai-plugins@xsolla
```

**From within Claude Code:**

1. Run `/plugin` and navigate to the **Marketplaces** tab.
2. Select **Add Marketplace**, enter `xsolla/xsolla-gaming-services-ai-plugin`, and confirm.
3. Install the **xsolla-ai-plugins** plugin.
4. Run `/reload-plugins` to activate the plugin.

### Claude Desktop

**Automatic (Cowork) — paste this prompt into a Cowork chat:**

```
Download `https://github.com/xsolla/xsolla-gaming-services-ai-plugin/archive/refs/heads/main.zip`, unzip it, remove the `mcpServers` and `userConfig` fields from .claude-plugin/plugin.json (Cowork's plugin validator does not support these fields yet), repack it as a .zip with all contents at the archive root — if the zip contains a single top-level directory (as GitHub typically adds), strip that wrapper so files like `.claude-plugin/` appear directly at the root — rename it to `xsolla-ai-plugins.plugin`, and use the `present_files` tool to present it to me.
```

**Manual (Chat and Cowork):**

1. Download the repo archive: [xsolla/xsolla-gaming-services-ai-plugin/archive/refs/heads/main.zip](https://github.com/xsolla/xsolla-gaming-services-ai-plugin/archive/refs/heads/main.zip)
2. In Claude Desktop, open **Customize → Upload plugin** and select the downloaded file.
3. Confirm the install.

### Codex

**CLI:**

```
codex plugin marketplace add xsolla/xsolla-gaming-services-ai-plugin
```

**From within Codex:**

1. Run `/plugins` and navigate to the **Add Marketplace** tab.
2. Enter `xsolla/xsolla-gaming-services-ai-plugin` and confirm.
3. Install the **xsolla-ai-plugins** plugin.
4. Restart Codex to activate the plugin.

### Any agent (Agent Skills)

```
npx skills add xsolla/xsolla-gaming-services-ai-plugin
```

### Cursor, Kiro, OpenCode

Paste this into your AI assistant:

```
Fetch and follow instructions from https://raw.githubusercontent.com/xsolla/xsolla-gaming-services-ai-plugin/refs/heads/main/INSTALL.md
```

---

Built with Xsolla External Marketplace compiler `v0.3.0`.
