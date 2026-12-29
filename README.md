# NITM Opencode Starter

This is an opinionated starter, not a general guide. It ships a working OpenCode setup tuned for mixed-skill teams: a curated 14-agent fleet, six presets (`default`, `balanced`, `high-cost`, `low-cost`, `openai` and `frontier`), with `frontier` selected as the shipped preset. The `default` preset prefers **OpenCode Go with OpenCode models as the fallback**. You can be running in under ten minutes. Pick the path that fits:

- **LLM Setup**: copy-paste prompt for an AI assistant to do the work.
- **Quick Setup**: human-readable checklist, same steps.
- **Full Guide**: reference for every option and tradeoff.

# CLI

This starter ships an npm CLI so you can bootstrap any repo with one command. Run it from the root of the project you want to set up:

```bash
npx nitm-opencode-starter install   # copy config into this repo, then run the bootstrap patch flow
npx nitm-opencode-starter patch     # re-run the bootstrap patch flow (ensure config + plugins)
npx nitm-opencode-starter upgrade   # re-copy + merge latest config, then re-run plugin installs
npx nitm-opencode-starter doctor    # checklist: verify tools and config are installed
```

- `install`: copies `opencode.jsonc` and `oh-my-opencode-slim.jsonc` into the current repo (skips files that already exist unless `--force`), then runs `patch`.
- `patch`: ensures the config files are present and installs the two plugins (`bunx oh-my-opencode-slim@latest install` and `npm i -g @dietrichgebert/ponytail`; `bun` is installed first if missing).
- `upgrade`: merges the latest starter config into the current repo's config (your active `preset`, extra plugins, and custom presets/agents are preserved; originals are backed up to a temp directory), then re-runs the plugin installs. Asks for confirmation before overwriting; in non-interactive shells `--yes` is required to proceed (without it the upgrade is refused).
- `doctor`: prints a checklist of whether OpenCode, bun, ponytail, the oh-my-opencode-slim plugin, and the starter config files are present, with a fix line for anything missing. Exits non-zero if any check fails.

# LLM Setup

Copy-paste the block below into any LLM assistant (OpenCode itself, ChatGPT, Claude, etc.) to have it set up this starter for you. It assumes the shipped `frontier` preset (OpenAI and Claude Agent providers) and the [NITM AI-Assisted Development Toolkit](https://github.com/ninjasitm/ai-assisted-dev-toolkit/) as a prerequisite.

```plaintext
You are an AI assistant that helps developers set up OpenCode with the NITM Opencode Starter. Follow these steps in order. Stop and ask the user if anything fails.

Prerequisites: The NITM AI-Assisted Development Toolkit must be installed in the project (https://github.com/ninjasitm/ai-assisted-dev-toolkit/). It ships .opencode/agents/*.md files that give the 14 custom agents their full prompts. Without it, those agents only get one-liner descriptions.

1. Install OpenCode:
   macOS/Linux: `curl -fsSL https://opencode.ai/install | bash`
   Windows: WSL is recommended; native scoop/choco/npm also work.
   Verify: `opencode --version` (must be >= 1.x).

2. Install the two plugins:
   `bunx oh-my-opencode-slim@latest install`
   `npm i -g @dietrichgebert/ponytail`
   Install bun first with `npm i -g bun` if needed.

3. Copy the two config files (opencode.jsonc and oh-my-opencode-slim.jsonc) into the project root. They are the source of truth for plugins, presets, and the 14 custom agent prompts. Skip if the files already exist in this starter. If other config files exist, back them up first, then ask the user how to merge before overwriting.

4. Subscribe to OpenCode Go at https://opencode.ai/go?ref=8N581SYDM0 and get an API key.

5. Connect providers in the TUI:
   - Run `opencode`, then `/connect`, pick "OpenCode Go", paste the key.
   - Also run `/connect` and enable "OpenCode Zen" as a fallback.
   - For the shipped `frontier` preset, also connect OpenAI (`openai/*`) and Claude Agent (`claude-agent/*`). This README does not describe how to set up the Claude Agent provider; ask the user how they want it connected.

6. Verify the setup:
   - Run `opencode` from the project directory.
   - Run `/plugins` to confirm all four plugins load.
   - Run `/preset` to confirm preset switching works.
   - Run `ping all agents` to confirm the 14 custom agents respond.
```

# Quick Setup

Five minutes to your first session, with OpenCode Go as the default model provider.

> **Prerequisite: set up the prompt-and-rules half first.** Install the [NITM AI-Assisted Development Toolkit](https://github.com/ninjasitm/ai-assisted-dev-toolkit/) in your project before continuing. It ships `.opencode/agents/*.md` thin wrappers (real OpenCode model IDs, full prompt bodies via `@.claude/agents-snippets/<name>.md`) for the 14 custom agents in this starter. OpenCode auto-discovers those files. The `.md` definitions provide the model + prompt body; the `oh-my-opencode-slim.jsonc` `orchestratorPrompt` routing hint layers on top. Without the toolkit, the 14 custom agents only get the one-liner descriptions from `oh-my-opencode-slim.jsonc`.

- [ ] **Install OpenCode**: macOS/Linux: `curl -fsSL https://opencode.ai/install | bash`. Windows: WSL is recommended; native scoop/choco/npm also work.
- [ ] **Install the two plugins**: `bunx oh-my-opencode-slim@latest install` and `npm i -g @dietrichgebert/ponytail`. Install `bun` first with `npm i -g bun` if you don't have it.
- [ ] **Copy the two config files** ([opencode.jsonc](./opencode.jsonc) and [oh-my-opencode-slim.jsonc](./oh-my-opencode-slim.jsonc)) into the root of your project. They are the source of truth for plugins, presets, and the 14 custom agent prompts. Skip this step if you are starting from this starter (the files are already there).
- [ ] **Subscribe to OpenCode Go**: $5 first month, then $10/month. Sign up at [opencode.ai/go?ref=8N581SYDM0](https://opencode.ai/go?ref=8N581SYDM0) and grab your API key.
- [ ] **Connect in the TUI**: `opencode`, then `/connect`, pick "OpenCode Go", paste your key. (Stored at `~/.local/share/opencode/auth.json`: never commit it.). You will also want to enabled `/connect` "OpenCode Zen" as well
- [ ] **Connect the shipped preset's providers**: OpenAI (`openai/*`) and Claude Agent (`claude-agent/*`). See [Shipped preset and providers](#shipped-preset-and-providers).
- [ ] **Run from a project dir**: `cd` to your project, then `opencode`. The `default` preset routes most agents to `opencode-go/*` models, with broader Zen models as fallbacks.

# Full Guide

**This is an opinionated starter, not a general guide.** The shipped preset is `frontier` (see [Shipped preset and providers](#shipped-preset-and-providers)). The Go-first path for this repo is the `default` preset:

1. **Primary: OpenCode Go.** The $5 first-month / $10/month subscription unlocks the `opencode-go/*` model family on Zen (curated open-coding models with generous limits: 5h rolling $12, weekly $30, monthly $60). Most of the agents in the `default` preset point at Go models first.
2. **Fallback: OpenCode models.** When Go is unavailable (rate limit, billing paused, model down), the agents fall through to the broader OpenCode model family: Zen pay-as-you-go and the free models on it.
3. You may switch to another preset as your workload changes: `default`, `balanced`, `high-cost`, `low-cost` and `openai`. Switching requires restarting Opencode (see the `/preset` bug note below).

The shipped preset is `frontier`, not `default`. The `default` preset in [oh-my-opencode-slim.jsonc](./oh-my-opencode-slim.jsonc) is the Go-first path: OpenCode Go (`opencode-go/*`) and OpenCode Zen (`opencode/*`). To use another preset, see [Switch presets](#switch-presets).

If you would rather not subscribe to Go, the starter still works with Zen or BYO providers: the table below spells out the trade-offs. The opinionated defaults here are tuned for Go; the other paths get the same agent fleet with different billing.

## Pick your connection

**TL;DR**: the `default` preset assumes **Go** (one bill, broad coverage) with certain **Zen** models as fallbacks. The shipped `frontier` preset needs OpenAI and Claude Agent instead. Pick **Zen** if you will mix free and paid models and want to bypass Opencode Go. Pick **BYO** if you are privacy-first or air-gapped and willing to bring your own provider keys.

OpenCode is one tool; how you connect it to models is the real choice. Three paths:

| Connection         | What it is                                                                                                   | Model prefix                     | Best for                                                                                 |
| ------------------ | ------------------------------------------------------------------------------------------------------------ | -------------------------------- | ---------------------------------------------------------------------------------------- |
| **OpenCode + Zen** | The curated pay-as-you-go gateway run by the OpenCode team. Free models included; recommended for new users. | `opencode/`                      | New users, mixed workloads, occasional frontier calls.                                   |
| **OpenCode + Go**  | The $5 first-month / $10/month subscription on Zen. Curated open-coding models with generous limits.         | `opencode-go/`                   | Solo devs who want one bill and reliable model access. **Used by the `default` preset.** |
| **OpenCode + BYO** | Bring your own provider keys (Anthropic, OpenAI, Google, local models). OpenCode is provider-agnostic.       | (whatever your provider exposes) | Privacy-first teams, air-gapped work, specific provider needs.                           |

The Go model catalog is public: `https://opencode.ai/zen/go/v1/models`.

## Install OpenCode

| OS      | Recommended                                                        | Alternative                                                                                  |
| ------- | ------------------------------------------------------------------ | -------------------------------------------------------------------------------------------- |
| macOS   | `curl -fsSL https://opencode.ai/install \| bash`                   | `brew install anomalyco/tap/opencode` (always up to date)                                    |
| Linux   | `curl -fsSL https://opencode.ai/install \| bash`                   | `brew install anomalyco/tap/opencode` (works on Linux too) or `npm i -g opencode-ai@latest`  |
| Windows | **WSL is recommended.** Inside WSL, run the macOS/Linux curl line. | Native: `scoop install opencode`, `choco install opencode`, or `npm i -g opencode-ai@latest` |

> **Heads-up**: `curl | bash` is the official path. If you are cautious, run `curl -fsSL https://opencode.ai/install | less` first, then pipe it to `bash`.

Verify:

```bash
opencode --version
```

Anything ≥ `1.x` is supported.

## Install the plugins

Two plugins need to be installed before OpenCode will read the repo's config.

```bash
# oh-my-opencode-slim: the preset / agent layer
bunx oh-my-opencode-slim@latest install

# @dietrichgebert/ponytail: lazy-senior-dev mode (npm package, not vendored)
npm i -g @dietrichgebert/ponytail
```

Re-running `bunx oh-my-opencode-slim@latest install` is the upgrade path. If you do not have `bun` yet, install it with `npm i -g bun` first.

## Shipped preset and providers

The shipped `preset` is `frontier`. It needs these providers:

- **OpenAI** (`openai/*`): `gpt-6.3-astra`, `gpt-6.1-terra`, `gpt-6-luna` and `gpt-6.2-sol` models.
- **Claude Agent** (`claude-agent/*`): `opus`, `sonnet` and `haiku` models.

Each agent in `frontier` lists one model from each provider, so if one of them is missing, every agent keeps only its model from the other. This README does not describe how to set up the Claude Agent provider.

To use another preset, set `"preset"` in [oh-my-opencode-slim.jsonc](./oh-my-opencode-slim.jsonc) to one of `default`, `balanced`, `high-cost`, `low-cost` and `openai`, or start OpenCode with `OH_MY_OPENCODE_SLIM_PRESET=<name>`. The environment variable takes precedence over the file. See [Switch presets](#switch-presets).

## Authenticate

OpenCode is provider-agnostic. The canonical way to authenticate is the `/connect` slash command in the TUI:

```bash
opencode
> /connect
# pick a provider, follow the prompts
```

For OpenCode Go: sign in at [opencode.ai](https://opencode.ai), subscribe to Go at [opencode.ai/go?ref=8N581SYDM0](https://opencode.ai/go?ref=8N581SYDM0), then `/connect` and pick "OpenCode". Your key is stored at `~/.local/share/opencode/auth.json`: never paste it into a chat or commit it.

### Configure your account

After subscribing to Go, configure your OpenCode account at [opencode.ai](https://opencode.ai) to avoid surprise charges:

1. **Use available balance**: in the Go config, enable "Use your available balance after reaching the usage limits". This lets you continue using Go models when you hit the rolling limits, drawing from your account balance instead of failing.
2. **Enable Billing**: in your OpenCode account Billing settings, turn on Billing. This is required for pay-as-you-go usage beyond the Go subscription.
3. **Auto Reload**: in Billing settings, enable Auto Reload so your balance tops up automatically when it runs low.
4. **Monthly Limit**: in Billing settings, set a Monthly Limit to cap your maximum spend. This is the hard stop that prevents runaway costs. Recommended $40 to start which brings you to $50 total with the Go subscription.

## Where your config lives

OpenCode looks for config in many places; the project file walks up to the nearest `.git`. For this starter, the two files that matter are the project-root [opencode.jsonc](./opencode.jsonc) and [oh-my-opencode-slim.jsonc](./oh-my-opencode-slim.jsonc).

OpenCode also auto-discovers agent definitions from any `.opencode/agent/*.md` or `.opencode/agents/*.md` file under a `.opencode/` directory in the project tree. The [NITM AI-Assisted Development Toolkit](https://github.com/ninjasitm/ai-assisted-dev-toolkit/) (see the Quick setup prerequisite) ships 14 such files: one per custom agent in this starter.

| OS      | Global config                                                                     | Auth                                            | Project file                         |
| ------- | --------------------------------------------------------------------------------- | ----------------------------------------------- | ------------------------------------ |
| macOS   | `~/.config/opencode/opencode.json`                                                | `~/.local/share/opencode/auth.json`             | [./opencode.jsonc](./opencode.jsonc) |
| Linux   | `~/.config/opencode/opencode.json` (or `$XDG_CONFIG_HOME/opencode/opencode.json`) | `~/.local/share/opencode/auth.json`             | [./opencode.jsonc](./opencode.jsonc) |
| Windows | `%USERPROFILE%\.config\opencode\opencode.json`                                    | `%USERPROFILE%\.local\share\opencode\auth.json` | [./opencode.jsonc](./opencode.jsonc) |

If you are inside a project with an `opencode.json` / `opencode.jsonc`, that takes precedence. Otherwise, OpenCode falls back to the global file. The full config-resolution order is in [opencode.ai/docs/config](https://opencode.ai/docs/config).

## Minimal config files

The repo ships two config files. If you are using this starter as a template, the full files are the source of truth and can be copied verbatim into your project root.

### `opencode.jsonc`

```jsonc
{
	"$schema": "https://opencode.ai/config.json",
	"lsp": true,
	"share": "disabled",
	"plugin": [
		"@tarquinen/opencode-dcp@latest",
		"opencode-mem",
		"@dietrichgebert/ponytail",
		"oh-my-opencode-slim",
	],
	"agent": {
		"build": { "disable": true },
		"general": { "disable": true },
	},
}
```

This disables OpenCode's built-in `build` and `general` agents so they do not fight with the slim fleet.

### `oh-my-opencode-slim.jsonc`

See [oh-my-opencode-slim.jsonc](./oh-my-opencode-slim.jsonc) for the full contents: all six presets (`default`, `balanced`, `high-cost`, `low-cost`, `openai`, `frontier`) with every agent's model array and variant settings. The file is self-contained; copy it into your project root.

> **Note on `reasoningEffort`**: set it per-model inside the model array, not at the agent level. Setting it on the agent applies it to every model in the fallback chain, including free/flash models where "max" reasoning effort mostly just burns quota for no quality gain.

The `fallback` block sets `enabled: true` and `maxRetries: 1`. `maxRetries` is the number of host retries tolerated before a model switch; `0` switches immediately, and the schema default is `3`. The older `timeoutMs` key is rejected by the schema, so remove it from any config that still sets it.

## Switch presets

Two ways:

**Environment variable** (recommended: the working path today):

```bash
OH_MY_OPENCODE_SLIM_PRESET=balanced opencode
```

Useful for CI or for testing a preset without changing the saved config. The env var takes precedence over the config file's `preset` field.

**Slash command** (inside the OpenCode TUI):

```
/preset <name>
```

Picks from `default`, `balanced`, `high-cost`, `low-cost`, `openai`, `frontier`.

## Cost snapshot by preset

Rough monthly shape, assuming a single active developer. These are directional, not billed guarantees: actual spend depends on usage volume.

| Preset      | Shape                                                                                                                                                                                                                                                      |
| ----------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `default`   | ~$10/mo flat (Go subscription) + occasional Zen pay-as-you-go overage when Go falls back.                                                                                                                                                                  |
| `balanced`  | Go flat fee + a mid-cost mix of OpenCode Go (`opencode-go/*`), OpenAI (`openai/*`), Anthropic (`anthropic/*`) and OpenCode Zen (`opencode/*`) models (frontier calls for hard tasks, cheaper models for routine work). Expect ~$10–30/mo under steady use. |
| `high-cost` | Go flat fee **plus** metered frontier calls (Claude Opus/Sonnet, GPT-6.x, Gemini Pro) on Zen: expect this to be the most expensive preset by a wide margin under heavy use.                                                                                |
| `low-cost`  | Mix of OpenCode Go (`opencode-go/*`) and OpenCode Zen (`opencode/*`) models. Not every model is a `-free` id, so no $0 estimate is given. Trade-off is slower iteration and weaker output on hard tasks.                                                   |
| `openai`    | n/a (no cost data). OpenAI models are metered usage; the other models come from OpenCode Go and OpenCode Zen. Depends on how often the OpenAI models are hit.                                                                                              |
| `frontier`  | n/a (no cost data). Only OpenAI (`openai/*`) and Claude Agent (`claude-agent/*`) models, so spend follows your provider plans and usage.                                                                                                                   |

# Meet the agent fleet

22 agents run per preset: 8 built-in (orchestrator, oracle, designer, fixer, explorer, librarian, observer, council) plus 14 custom. The 14 custom agents have static `orchestratorPrompt` routing hints in [oh-my-opencode-slim.jsonc](./oh-my-opencode-slim.jsonc). When the NITM AI-Assisted Development Toolkit is installed (see the Quick setup prerequisite), each custom agent's full prompt body and model come from the toolkit's `.opencode/agents/<name>.md` and override the JSON. The per-preset built-in agent rosters and model assignments are below; the custom agent roles are stable across presets.

Built-in agent rosters by preset:

| Preset      | Built-in roster                                                                   |
| ----------- | --------------------------------------------------------------------------------- |
| `default`   | orchestrator, oracle, council, designer, explorer, librarian, fixer, observer (8) |
| `balanced`  | orchestrator, oracle, council, designer, explorer, librarian, fixer, observer (8) |
| `high-cost` | orchestrator, oracle, council, designer, explorer, librarian, fixer, observer (8) |
| `low-cost`  | orchestrator, oracle, council, designer, explorer, librarian, fixer, observer (8) |
| `openai`    | orchestrator, oracle, council, designer, explorer, librarian, fixer, observer (8) |
| `frontier`  | orchestrator, oracle, council, designer, explorer, librarian, fixer, observer (8) |

## The Presets

### `default` Preset

Uses OpenCode Go (`opencode-go/*`) and OpenCode Zen (`opencode/*`). Across all 22 agents, the first-listed model comes from OpenCode Go (10 agents) and OpenCode Zen (12 agents). All 8 built-in agents are active.

| Agent          | Primary                                             | Fallback 1                                          | Fallback 2                                          |
| -------------- | --------------------------------------------------- | --------------------------------------------------- | --------------------------------------------------- |
| `orchestrator` | `opencode-go/minimax-m3` (variant: high)            | `opencode-go/mimo-v2.6-pro` (variant: max)          | `opencode-go/qwen3.8-max` (variant: max)            |
| `oracle`       | `opencode-go/mimo-v2.6-pro` (variant: high)         | `opencode-go/minimax-m3` (variant: high)            | `opencode-go/glm-5.3` (variant: max)                |
| `council`      | `opencode-go/deepseek-v4-pro` (variant: max)        | `opencode-go/kimi-k3` (variant: max)                | `opencode-go/glm-5.3` (variant: max)                |
| `designer`     | `opencode-go/kimi-k3` (variant: medium)             | `opencode-go/glm-5.3` (variant: medium)             | `opencode-go/minimax-m3` (variant: high)            |
| `explorer`     | `opencode/deepseek-v4.1-flash-free` (variant: max)  | `opencode/mimo-v2.6-flash-free` (variant: high)     | `opencode-go/mimo-v2.6-pro` (variant: high)         |
| `librarian`    | `opencode/mimo-v2.6-flash-free` (variant: high)     | `opencode/deepseek-v4.1-flash-free` (variant: high) | `opencode-go/minimax-m3` (variant: high)            |
| `fixer`        | `opencode/deepseek-v4.1-flash-free` (variant: high) | `opencode-go/deepseek-v4-pro` (variant: high)       | `opencode/qwen3.8-flash` (variant: high)            |
| `observer`     | `opencode-go/minimax-m3` (variant: high)            | `opencode/mimo-v2.6-flash-free` (variant: high)     | `opencode/deepseek-v4.1-flash-free` (variant: high) |

### `balanced` Preset

Uses OpenCode Go (`opencode-go/*`), OpenAI (`openai/*`), Anthropic (`anthropic/*`) and OpenCode Zen (`opencode/*`). Across all 22 agents, the first-listed model comes from OpenCode Go (12 agents) and OpenCode Zen (10 agents). All 8 built-in agents are active.

| Agent          | Primary                                             | Fallback 1                                          | Fallback 2                                        |
| -------------- | --------------------------------------------------- | --------------------------------------------------- | ------------------------------------------------- |
| `orchestrator` | `opencode-go/minimax-m3` (variant: high)            | `openai/gpt-6.2-sol` (variant: high)                | `anthropic/claude-sonnet-5` (variant: high)       |
| `oracle`       | `opencode-go/mimo-v2.6-pro` (variant: high)         | `openai/gpt-6.2-sol` (variant: high)                | `anthropic/claude-opus-4-8` (variant: medium)     |
| `council`      | `opencode-go/deepseek-v4-pro` (variant: max)        | `openai/gpt-6.2-sol` (variant: medium)              | `anthropic/claude-opus-4-8` (variant: medium)     |
| `designer`     | `opencode-go/kimi-k3` (variant: medium)             | `openai/gpt-6.2-sol` (variant: high)                | `anthropic/claude-sonnet-5` (variant: high)       |
| `explorer`     | `opencode/mimo-v2.6-flash-free` (variant: high)     | `opencode/deepseek-v4.1-flash-free` (variant: high) | `opencode-go/deepseek-v4.1-flash` (variant: high) |
| `librarian`    | `opencode/mimo-v2.6-flash-free` (variant: high)     | `opencode/deepseek-v4.1-flash-free` (variant: high) | `opencode-go/minimax-m3` (variant: high)          |
| `fixer`        | `opencode/deepseek-v4.1-flash-free` (variant: high) | `openai/gpt-6-luna` (variant: high)                 | `anthropic/claude-sonnet-5` (variant: low)        |
| `observer`     | `opencode/mimo-v2.6-flash-free` (variant: high)     | `opencode/deepseek-v4.1-flash-free` (variant: high) | `opencode-go/minimax-m3` (variant: high)          |

### `high-cost` Preset

Uses OpenCode Zen (`opencode/*`), OpenCode Go (`opencode-go/*`) and OpenAI (`openai/*`). Across all 22 agents, the first-listed model comes from OpenCode Zen (12 agents), OpenCode Go (5 agents) and OpenAI (5 agents). All 8 built-in agents are active.

| Agent          | Primary                                             | Fallback 1                                          | Fallback 2                                        |
| -------------- | --------------------------------------------------- | --------------------------------------------------- | ------------------------------------------------- |
| `orchestrator` | `opencode/claude-sonnet-5-5` (variant: medium)      | `opencode/gpt-6.2-sol` (variant: medium)            | `opencode-go/glm-5.3` (variant: medium)           |
| `oracle`       | `opencode/claude-opus-5-5` (variant: medium)        | `openai/gpt-6.2-sol` (variant: medium)              | `opencode-go/glm-5.3` (variant: medium)           |
| `council`      | `opencode-go/deepseek-v4-pro` (variant: max)        | `opencode-go/kimi-k3` (variant: max)                | `opencode-go/glm-5.3` (variant: max)              |
| `designer`     | `opencode/claude-sonnet-5-5` (variant: low)         | `opencode/gemini-4-neon` (variant: xhigh)           | `opencode-go/kimi-k3` (variant: max)              |
| `explorer`     | `openai/gpt-6-luna` (variant: medium)               | `opencode/deepseek-v4.1-flash-free` (variant: high) | `opencode-go/deepseek-v4.1-flash` (variant: high) |
| `librarian`    | `openai/gpt-6-luna` (variant: high)                 | `opencode/deepseek-v4.1-flash-free` (variant: high) | `opencode-go/deepseek-v4.1-flash` (variant: high) |
| `fixer`        | `opencode/deepseek-v4.1-flash-free` (variant: high) | `opencode/claude-sonnet-5-5` (variant: low)         | `openai/gpt-6.2-sol` (variant: low)               |
| `observer`     | `openai/gpt-6.2-sol` (variant: low)                 | `opencode/gemini-3.8-flash` (variant: high)         | `opencode-go/minimax-m3` (variant: high)          |

### `low-cost` Preset

Uses OpenCode Go (`opencode-go/*`) and OpenCode Zen (`opencode/*`). Across all 22 agents, the first-listed model comes from OpenCode Go (12 agents) and OpenCode Zen (10 agents). All 8 built-in agents are active. Agents with one model and no fallback: `librarian` and `researcher`.

| Agent          | Primary                                               | Fallback 1                                         | Fallback 2                                            |
| -------------- | ----------------------------------------------------- | -------------------------------------------------- | ----------------------------------------------------- |
| `orchestrator` | `opencode-go/longcat-2.5` (variant: high)             | `opencode/muse-ember-1.1-free` (variant: high)     | `opencode/nemotron-3.5-super-vl-free` (variant: high) |
| `oracle`       | `opencode/big-pickle` (variant: max)                  | `opencode/mimo-v2.6-flash-free` (variant: high)    | `opencode/deepseek-v4.1-flash-free` (variant: max)    |
| `council`      | `opencode/mimo-v2.6-flash-free` (variant: high)       | `opencode/deepseek-v4.1-flash-free` (variant: max) | -                                                     |
| `designer`     | `opencode-go/kimi-k3` (variant: max)                  | `opencode/mimo-v2.6-flash-free` (variant: max)     | -                                                     |
| `explorer`     | `opencode/flint-v1.1-free` (variant: high)            | `opencode/deepseek-v4.1-flash` (variant: high)     | -                                                     |
| `librarian`    | `opencode/nemotron-3.5-super-vl-free` (variant: high) | -                                                  | -                                                     |
| `fixer`        | `opencode/flint-v1.1-free` (variant: high)            | `opencode/big-pickle` (variant: max)               | `opencode/mimo-v2.6-flash-free` (variant: max)        |
| `observer`     | `opencode/nemotron-3.5-super-vl-free` (variant: max)  | `opencode/mimo-v2.6-flash-free` (variant: max)     | -                                                     |

### `openai` Preset

Uses OpenAI (`openai/*`), OpenCode Go (`opencode-go/*`) and OpenCode Zen (`opencode/*`). Across all 22 agents, the first-listed model comes from OpenAI (22 agents). All 8 built-in agents are active.

| Agent          | Primary                                | Fallback 1                                         | Fallback 2                                          |
| -------------- | -------------------------------------- | -------------------------------------------------- | --------------------------------------------------- |
| `orchestrator` | `openai/gpt-6.2-sol` (variant: max)    | `opencode-go/minimax-m3` (variant: high)           | -                                                   |
| `oracle`       | `openai/gpt-6.2-sol` (variant: medium) | `opencode-go/mimo-v2.6-pro` (variant: high)        | `opencode-go/minimax-m3` (variant: high)            |
| `council`      | `openai/gpt-6.2-sol` (variant: medium) | `opencode-go/deepseek-v4-pro` (variant: max)       | `opencode-go/kimi-k3` (variant: max)                |
| `designer`     | `openai/gpt-6.2-sol` (variant: medium) | `opencode-go/kimi-k3` (variant: max)               | `opencode-go/glm-5.3` (variant: max)                |
| `explorer`     | `openai/gpt-6-luna` (variant: high)    | `opencode/deepseek-v4.1-flash-free` (variant: max) | `opencode/mimo-v2.6-flash-free` (variant: high)     |
| `librarian`    | `openai/gpt-6-luna` (variant: high)    | `opencode/mimo-v2.6-flash-free` (variant: high)    | `opencode/deepseek-v4.1-flash-free` (variant: high) |
| `fixer`        | `openai/gpt-6-luna` (variant: high)    | `opencode/deepseek-v4.1-flash-free` (variant: max) | `opencode/qwen3.8-flash` (variant: high)            |
| `observer`     | `openai/gpt-6-luna` (variant: high)    | `opencode-go/minimax-m3` (variant: high)           | `opencode/gemini-3.8-flash` (variant: high)         |

### `frontier` Preset

Uses OpenAI (`openai/*`) and Claude Agent (`claude-agent/*`). Across all 22 agents, the first-listed model comes from OpenAI (11 agents) and Claude Agent (11 agents). All 8 built-in agents are active. This is the shipped `preset`.

| Agent          | Primary                                  | Fallback 1                               |
| -------------- | ---------------------------------------- | ---------------------------------------- |
| `orchestrator` | `openai/gpt-6.3-astra` (variant: medium) | `claude-agent/opus` (variant: medium)    |
| `oracle`       | `claude-agent/opus` (variant: medium)    | `openai/gpt-6.3-astra` (variant: medium) |
| `council`      | `claude-agent/opus` (variant: medium)    | `openai/gpt-6.3-astra` (variant: medium) |
| `designer`     | `claude-agent/sonnet` (variant: medium)  | `openai/gpt-6.1-terra` (variant: medium) |
| `explorer`     | `openai/gpt-6.1-terra` (variant: low)    | `claude-agent/haiku` (variant: medium)   |
| `librarian`    | `openai/gpt-6.1-terra` (variant: medium) | `claude-agent/sonnet` (variant: medium)  |
| `fixer`        | `claude-agent/haiku` (variant: medium)   | `openai/gpt-6.1-terra` (variant: medium) |
| `observer`     | `openai/gpt-6-luna` (variant: high)      | `claude-agent/haiku` (variant: high)     |

## The Custom Agents

Grouped by lane. Lane assignments are fixed in this README. Each one-liner is that agent's `description` in the tracked [oh-my-opencode-slim.jsonc](./oh-my-opencode-slim.jsonc); the full `orchestratorPrompt` for each sits in the same file under `agents.<name>.orchestratorPrompt`. (The `orchestratorPrompt` is sourced from [ninjasitm/ai-assisted-dev-toolkit](https://github.com/ninjasitm/ai-assisted-dev-toolkit/)'s `src/repo/.claude/agents/<name>.agent.md`.) **The full prompt body and model for each custom agent come from `.opencode/agents/<name>.md`, which the NITM AI-Assisted Development Toolkit supplies** (each file `@`-references the matching `.claude/agents-snippets/<name>.md`); OMO slim only adds the `orchestratorPrompt` routing hint on top.

### Codegen

| Agent                 | When to call it                                                                                                                                                                                                                         |
| --------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `@green`              | Only the second TDD step: minimal code to pass failing tests that already exist. For the whole cycle use tdd.                                                                                                                           |
| `@frontend-developer` | Implement UI from an accepted design: components, state, accessibility, performance and browser tests. Not for layout or visual decisions (designer).                                                                                   |
| `@backend-architect`  | Backend work whose design is still open: data models, storage, concurrency, system structure, including building it. Not for known fixes (tdd) or changes already decided (implementer).                                                |
| `@feature-builder`    | One feature with several parts, end to end; splits it across planning, building and review. Not for single fixes or one-part changes.                                                                                                   |
| `@tdd`                | A pinpointed bug, review finding or precisely defined behavior that needs a failing test first, through to the fix. Not for open design (backend-architect).                                                                            |
| `@refactor`           | Improve the structure of working code without changing behavior, with tests staying green. Not for bug fixes or new behavior.                                                                                                           |
| `@implementer`        | A clear, already decided change with a known approach, usually across several files, tests included; also Factory build and repair passes. Not for open design (backend-architect), a pinpointed bug (tdd) or mechanical edits (fixer). |

### Review

| Agent       | When to call it                                                                                                                                                                       |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `@red`      | Only the first TDD step: failing tests that define expected behavior. For the whole cycle use tdd.                                                                                    |
| `@reviewer` | Independent, read-only review of a finished change: correctness, security, project rules, with file and line. Never the agent that built it. Not for architecture decisions (oracle). |

### Ops

| Agent           | When to call it                                                                                                                                              |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `@admin-portal` | Admin portals: roles and permissions screens, system dashboards, reporting and operational tools. Not for customer-facing UI (designer, frontend-developer). |

### Research / docs

| Agent             | When to call it                                                                                                                                           |
| ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `@api-specialist` | API contracts: REST, GraphQL, OpenAPI specs, versioning, SDKs and API docs. Not for the server or storage behind them (backend-architect).                |
| `@planner`        | Turn an agreed request or spec into an ordered plan with tasks and dependencies. Writes no code. Not for judging trade-offs (oracle).                     |
| `@researcher`     | Read-only research that needs analysis or comparison: patterns, dependencies, technical background, with sources. For quickly locating code use explorer. |
| `@documenter`     | Write or change documentation and agent instructions: README, AGENTS.md, guides, skills, changelogs. Not for product copy inside a UI (designer).         |

# Bonus Commands

## ponytail

`@dietrichgebert/ponytail` ships with these slash commands:

- `/ponytail [lite | full | ultra | off]`: set the intensity. Default is `full`.
- `/ponytail-review`: review the current diff for over-engineering.
- `/ponytail-audit`: audit the whole repo.
- `/ponytail-debt`: list deferred shortcuts.
- `/ponytail-gain`: show measured impact scoreboard.
- `/ponytail-help`: quick reference.

Set the default for every new session with the `PONYTAIL_DEFAULT_MODE` env var (or a `defaultMode` field in `~/.config/ponytail/config.json`). See [the ponytail README](https://github.com/DietrichGebert/ponytail) for the philosophy.

# Telemetry

`oh-my-opencode-slim` sends anonymous usage telemetry. Opt out with:

```bash
export OMO_SEND_ANONYMOUS_TELEMETRY=0
```

Or `OMO_DISABLE_POSTHOG=1`: both work. Drop one in your `~/.zshrc` / `~/.bashrc` / shell profile of choice.

# Edge cases

- **No Node?** The curl installer is the only path that does not need Node first. Install Node LTS, then come back.
- **Behind a corporate proxy?** OpenCode respects `HTTPS_PROXY` / `HTTP_PROXY`. Set them like any other CLI tool.
- **Running outside a project dir?** OpenCode walks up to the nearest `.git` looking for `opencode.json`, then falls back to `~/.config/opencode/opencode.json`. If neither is found, it uses the defaults.

# Validating

A quick smoke test:

```bash
# 1. Confirm OpenCode runs
opencode --version

# 2. Confirm the four plugins load
opencode
> /plugins   # should list all four
> exit

# 3. Confirm preset switching works (env-var path, since /preset has a bug)
OH_MY_OPENCODE_SLIM_PRESET=low-cost opencode
> /preset   # may show "low-cost" as active, or fail: see the known bug
> exit
```

For ongoing maintenance, this README is checked by:

- **`markdownlint`** with a custom config (100-col soft wrap, allow `<details>`).
- **`lychee`** for external link checks.
- **A JSON-parse snippet check** that extracts every fenced ` ```jsonc ` block, strips `//` comments, and asserts the result is valid.
- **A preset-table cross-check** that reads [oh-my-opencode-slim.jsonc](./oh-my-opencode-slim.jsonc) and asserts: (a) all six presets are present, (b) every preset defines the same 22-agent roster, (c) every `model` array is non-empty, (d) each of the 14 custom agents has a non-empty `description` and `orchestratorPrompt`. The check should diff agent-by-agent, not just count rows. Cross-check against `.opencode/agents/*.md` when present in the same repo (i.e. if the NITM AI-Assisted Development Toolkit is vendored here): the 14 custom agents' `name`, `model`, `mode`, and `permission` keys should be consistent across both sources. [oh-my-opencode-slim.jsonc](./oh-my-opencode-slim.jsonc) is the fallback when `.opencode/agents/` is absent.

# Related

- [OpenCode docs](https://opencode.ai/docs)
- [OpenCode Go subscription](https://opencode.ai/go?ref=8N581SYDM0)
- [OpenCode config reference](https://opencode.ai/docs/config)
- [Go model catalog (JSON)](https://opencode.ai/zen/go/v1/models)
- [oh-my-opencode-slim on GitHub](https://github.com/alvinunreal/oh-my-opencode-slim)
- [oh-my-opencode-slim schema](https://unpkg.com/oh-my-opencode-slim@latest/oh-my-opencode-slim.schema.json)
- [ponytail on npm](https://www.npmjs.com/package/@dietrichgebert/ponytail)
- [ponytail on GitHub](https://github.com/DietrichGebert/ponytail)
- **[NITM AI-Assisted Development Toolkit](https://github.com/ninjasitm/ai-assisted-dev-toolkit/)**: Cursor rules, GitHub Copilot instructions, `AGENTS.md` templates, and bundled skills (TDD, debugging, etc.). Use it for the prompt-and-rules half of the stack; this repo is the OpenCode-runtime half.
- [opencode.jsonc](./opencode.jsonc) (in this repo): full project config
- [oh-my-opencode-slim.jsonc](./oh-my-opencode-slim.jsonc) (in this repo): full preset + agent config
