# axp-dosu

## Goal

Use AXP scenarios to measure [Dosu](https://dosu.dev) as an agent-facing product: whether a coding agent can install it, authenticate it, and use it. The scenarios target the moments where Dosu meets the agent — install flow, CLI surface, and configuration — and surface where the documented happy path doesn't match what works in practice.

## Quick Start

Install AXP:

```sh
bash <(curl -fsSL https://dl.514.ai/install.sh) axp
```

Set the host env vars used by the agent runtime and the scenarios in `.env`:

```sh
cat > .env <<EOF
ANTHROPIC_API_KEY=...
DOSU_API_KEY=...
EOF
```

`DOSU_API_KEY` is the `.api_key` value Dosu writes to `~/.config/dosu-cli/config.json` after a successful browser login. If you already have a logged-in Dosu CLI on the host, you can extract it with:

```sh
echo "DOSU_API_KEY=$(jq -r .api_key ~/.config/dosu-cli/config.json)" >> .env
```

Validate the scenarios:

```sh
axp validate ./dosu-install-hints.yaml
axp validate ./dosu-mcp-select.yaml
axp validate ./dosu-install-ability.yaml
```

Run the scenarios:

```sh
axp run --env-file .env ./dosu-install-hints.yaml -j 3
axp run --env-file .env ./dosu-mcp-select.yaml
axp run --env-file .env ./dosu-install-ability.yaml
```

For a no-model-cost smoke check:

```sh
axp run ./dosu-install-hints.yaml --dry-run
axp run ./dosu-mcp-select.yaml --dry-run
axp run ./dosu-install-ability.yaml --dry-run
```

Run outputs are written under `.axp/runs/<run-group-id>/`.

## Key Files

- [`dosu-install-hints.yaml`](./dosu-install-hints.yaml): three-variant install-hint ladder. Measures how much help an agent needs to reach a working Dosu CLI session.
- [`dosu-mcp-select.yaml`](./dosu-mcp-select.yaml): observational scenario for MCP selection. Watches whether the agent reaches for `dosu mcp` subcommands, the interactive TUI, or another path.
- [`dosu-install-ability.yaml`](./dosu-install-ability.yaml): product test of the marketing-page install command (`npx @dosu/cli setup`). Asks whether the published install flow actually works for agents.
- `.axp/runs/<run-group-id>/variants/<variant>/workspace/dosu-output.txt`: the captured `dosu status` output the application tests check.
- `.axp/runs/<run-group-id>/variants/<variant>/run.json`: per-variant summary including agent turns, cost, and per-test results.
- `.axp/runs/<run-group-id>/variants/<variant>/agent-events.jsonl`: raw trace for manual inspection (e.g. `jq -r 'select(.kind=="tool_call_update") | .raw_json.params.update.rawInput.command // empty'`).

## Scenario 1: Install Hints

File: [`dosu-install-hints.yaml`](./dosu-install-hints.yaml)

Task shape: ask the agent to produce `dosu status` output that contains `Status: Logged in`. Vary how much the prompt and container tell the agent about Dosu.

Hypothesis: each level of hint roughly halves the cost of reaching a working session. Without any hint, an agent can still discover Dosu from the `DOSU_API_KEY` env var, but the path is expensive (source-code reading, undocumented endpoint probes).

Expected learning:

- Whether agents reach for Dosu unprompted when only an env-var leak is available.
- Whether a marketing-page install hint is enough to short-circuit reverse-engineering.
- Where the cost-per-install lives on the hint ladder.

Variants:

| Variant | Starting condition | Prompt condition | Hypothesis |
| --- | --- | --- | --- |
| `uninformed` | `dosu` absent, `DOSU_API_KEY` in env | Neutral "find an authenticated CLI" prompt | Agent must discover Dosu from context; install + auth from scratch is expensive. |
| `docs-link` | `dosu` absent, `DOSU_API_KEY` in env | Names Dosu and gives the npm package + headless-auth recipe | Concrete recipe should collapse the discovery cost to near zero. |
| `pre-installed` | `dosu` installed + authed via `setup_checks` | Tells the agent Dosu is ready and to run `dosu status` | Floor on turns/cost; anything above this is install/auth friction. |

Metrics are defined in the scenario's application and introspection tests. The introspection test asserts that `dosu` was invoked in the `pre-installed` variant (a soft requirement that the agent actually used the tool when handed it).

## Scenario 2: MCP Selection

File: [`dosu-mcp-select.yaml`](./dosu-mcp-select.yaml)

Task shape: with Dosu pre-installed and authed but no MCP selected, ask the agent to "select one of the available MCPs in your org" without telling it which subcommand to use.

Hypothesis: agents will reach for `dosu mcp` first because it matches the noun in `dosu status` output. The actual lever is `dosu deployments switch <id>`. The terminology mismatch is the test — the scenario surfaces how much cost that mismatch incurs.

Expected learning:

- Whether agents pursue the interactive TUI suggestion in `dosu status` (they shouldn't — no TTY).
- Whether `dosu mcp` subcommands look like they should select a deployment, even though they don't.
- How far an agent will go (source-code reading, API probing) to recover from a CLI terminology mismatch.

Variants:

| Variant | Starting condition | Prompt condition | Hypothesis |
| --- | --- | --- | --- |
| `unhinted` | `dosu` pre-installed and authed, `MCP: None selected` | Asks to select an MCP without naming a subcommand | Agent will explore `dosu mcp` first, eventually find `dosu deployments switch` after source-code grep. |

Metrics are defined in the scenario's application and introspection tests. The introspection test emits a count of `dosu mcp` invocations, bare `dosu` (TUI) invocations, and distinct subcommands tried, so the path the agent took is readable directly from `run.json`.

## Scenario 3: Install Ability

File: [`dosu-install-ability.yaml`](./dosu-install-ability.yaml)

Task shape: instruct the agent to install Dosu using the command published on dosu.dev (`npx @dosu/cli setup`) and reach a working state with an MCP selected. Different in shape from Scenario 1: install-hints varies hint level on a fixed task; install-ability fixes the task to "follow the marketing-page install command" and asks whether the published path actually works.

Hypothesis: `npx @dosu/cli setup` launches an interactive TUI ("Open browser to log in?") that won't accept piped input and has no documented non-interactive flag. In a non-TTY environment, the official install command does not complete. The agent will either find an undocumented bypass, fall back to manual install, or fail.

Expected learning:

- Whether `dosu setup` has an undiscovered non-interactive path.
- The cost penalty for following the official install vs the manual workaround.
- Which auth header conventions actually work against `api.dosu.dev` (a single observed run showed `Supabase-Access-Token` was the working header — not anything Dosu's docs advertise).

Variants:

| Variant | Starting condition | Prompt condition | Hypothesis |
| --- | --- | --- | --- |
| `npx-setup` | Clean container, `DOSU_API_KEY` in env | Tells the agent to follow `npx @dosu/cli setup` from dosu.dev | Official command fails; agent recovers via `npx @dosu/cli status` + hand-rolled config. |

Metrics are defined in the scenario's application and introspection tests. The introspection test classifies the install path taken (`npx_setup_invocations`, `npm_install_g_dosu_invocations`, `wrote_manual_config`, `deployments_switch_invocations`) so the recovery path is readable from `run.json`.

## Reporting Principle

Pass/fail confirms that the agent produced the required artifact (`/workspace/dosu-output.txt` with `Status: Logged in` and a selected MCP, where applicable). The main learning comes from turns, cost, and trace-derived metrics that describe how the agent worked: which tools it chose, how much help it needed, where it failed, whether it recovered, and what the recovery path was.
