# agent-harness

[Traditional Chinese](./README.zh-TW.md)

Model-routed multi-agent sprints for Claude Code: a Planner decomposes your
spec, Generators implement tasks in parallel (up to 16 concurrent agents
inside a background dynamic workflow), and an Evaluator verifies against
acceptance criteria — iterating up to 3 times until it passes.

The plugin is a **harness**, not a workflow: the durable parts are the
model + effort routing config, the Planner → Generator → Evaluator role
contracts, and the sprint artifacts. The execution backend (Claude Code's
dynamic Workflow runtime, with an Agent-tool fallback) is a swappable
engine underneath. A separate [Codex adapter](#codex-support) ships in the
same package.

## Install

```bash
# Via the bouob-plugins marketplace (recommended)
/plugin marketplace add bouob/claude-plugins
/plugin install agent-harness@bouob-plugins

# Or directly from this repo
/plugin marketplace add bouob/agent-harness
/plugin install agent-harness@agent-harness

# Or load directly during development
claude --plugin-dir ./agent-harness
```

## Quick Start

After install, run the wizard once to set up model routing for the Claude
models you can actually use:

```bash
/agent-harness:init
```

Then run an autonomous sprint:

```bash
/sprint build a login page with email/password and Google OAuth
```

If you skip the wizard, `/sprint` uses an all-Sonnet safe default so it works
on any subscription tier or API plan without model-access errors.

## How It Works

```text
/sprint <spec>
  -> Resolve model + effort routing (from the /agent-harness:init config;
     safe all-Sonnet defaults if you never ran it)
  -> Initialize workspace (.sprint/<timestamp>/)
  -> Plan workflow (Claude Code >= 2.1.154):
       Planner (model from your config) writes sprint-plan.md
  -> PLAN CHECKPOINT (main session): review interpretation, tasks, and
     acceptance criteria -> approve / edit the plan file / replan with
     feedback / abort. `/sprint auto <spec>` skips this gate.
  -> Exec workflow:
       Generators implement tasks in parallel (up to 16 concurrent)
       Aggregate progress files
       Evaluator (model from your config) writes sprint-eval.md
       Retry failed tasks (up to 3 iterations) inside the run
  -> Main session receives only the final verdict and reports
```

Every subagent spawn carries an **explicit** `model` argument resolved from
your config — nothing relies on Claude Code's default behavior of inheriting
the session model, and no model ever "decides for itself". Intermediate
results stay inside the workflow runs; the main session's context holds only
the plan (deliberately surfaced at the checkpoint, so a wrong direction dies
before any Generator writes a file) and the final report. When dynamic
workflows are unavailable (older Claude Code, or disabled), `/sprint` falls
back to orchestrating the same phases turn-by-turn with the `Agent` tool —
the checkpoint applies on both backends.

## Skills & Commands

| Name | Usage |
|------|-------|
| `/sprint <spec>` | Autonomous multi-agent sprint: decompose -> plan checkpoint (approve / edit / replan; `auto` skips) -> implement in parallel -> evaluate -> iterate, producing `.sprint/<ts>/` artifacts |
| `/harness-engineering [task\|question]` | Multi-agent harness framework: plan, execute, design-review, route, or diagnose harness failures |
| `/agent-harness:init` | Interactive wizard that asks which Claude models you can use and writes `~/.claude/agent-harness.json` so `/sprint` knows how to route Planner / Evaluator / Generator |

While a sprint is running, a plugin hook blocks `git push` in that project,
including from subagents. If an old, unfinished sprint still blocks you, set
`status` to `"blocked"` in its `.sprint/<ts>/sprint-meta.json`.

## Configuration

Without a config file, `/sprint` uses Sonnet at `medium` effort for every
reasoning role (and `low` for `collect`), which is a safe default across
subscription tiers and API plans. The wizard lets users with Opus access
upgrade Planner quality (Opus at `xhigh` effort) or choose lower-cost routing.

Config files (first existing file wins per field):

1. `./.claude/agent-harness.local.json` — project-level override
2. `~/.claude/agent-harness.json` — user-level

Each role accepts a `model` (`fable` / `mythos` / `opus` / `sonnet` / `haiku`)
and an `effort` (`low` / `medium` / `high` / `xhigh` / `max`). On the workflow
backend, effort is passed as a native `effort` opt on `agent()`. The
Agent-tool fallback backend puts a phrase (`Think.`, `Think hard.`, `Think
harder.`, `Ultrathink.`) at the top of the subagent prompt instead; `low` and
`haiku` get none. Claude Code reads phrases like `Think hard.` as ordinary
text, so effort is mostly a hint on that backend.

Effort range is **per-model**: `sonnet` / `opus` / `fable` / `mythos` accept
the full ladder (Sonnet gained `xhigh` with Sonnet 5). `/sprint` never sends
effort to `haiku`, even on versions that support it. An out-of-range value is
clamped down to the model's nearest valid level.
`ultracode` is not an effort level (it is the Workflow opt-in keyword); `max` is
the ceiling.

Model notes:

- **`fable`**: lists at about twice the price of Opus
  ([pricing](https://platform.claude.com/docs/en/about-claude/pricing)).
  Requests flagged by its safety classifiers, most often cybersecurity or
  biology, can
  [re-run on another model](https://code.claude.com/docs/en/model-config#automatic-model-fallback).
- **`mythos`**: limited availability, and not one of Claude Code's documented
  subagent model aliases (`sonnet` / `opus` / `haiku` / `fable`) — without access the spawn
  may be rejected at parameter validation.
- **Scope**: the config routes subagents only — the orchestrator (main
  session) model is whatever you pick via `/model`.
- **`CLAUDE_CODE_SUBAGENT_MODEL`**: on Claude Code v2.1.251+ this env var is
  only a default, so the routed models win. Adding
  `CLAUDE_CODE_SUBAGENT_MODEL_FORCE=1` (v2.1.257+) forces one model onto
  every subagent and disables the routing. Before v2.1.251 the first variable alone did
  that.

Schema: `skills/sprint/references/config-schema.md`.

## Model Routing

Default routing uses Sonnet at `medium` effort for every reasoning role
(and `low` for `collect`) for compatibility. The recommended `full-access`
preset puts the foundation roles on Opus and every reasoning Generator on
Sonnet at `high`:

| Role | Recommended Route |
|------|-------------------|
| Planner | `opus` + `xhigh` |
| Evaluator | `opus` + `high` |
| Generator code | `sonnet` + `high` |
| Generator write | `sonnet` + `high` |
| Generator research | `sonnet` + `high` |
| Generator collect | `haiku` (no effort) |

The Planner is the single highest-leverage call, so it gets the strongest
model + effort; Generators are the volume, so they get a capable model at a
high reasoning level (this is the dominant cost driver — drop `write` to
`medium` for prose-heavy sprints to save). Users with Claude Fable access can
pick the `frontier` preset, which routes the Planner to `fable` + `high`
(about twice the Opus planner's list price) and keeps every other role
identical to `full-access`.

## Requirements

- Claude Code on any subscription tier or API plan
- Claude Code v2.1.154+ with dynamic workflows enabled for parallel execution
  (the legacy `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` path works as fallback)
- Playwright MCP (optional) for live UI verification in the Evaluator phase

## Recommended Workflow

For non-trivial specs:

1. Enter plan mode first to clarify the spec, surface ambiguities, and agree on scope.
2. Exit plan mode and run `/sprint <spec>` so the Planner starts from sharper context.
3. Review the plan at the built-in checkpoint — the Interpretation section is
   where the Planner's assumptions live; veto a wrong direction there, before
   any Generator runs.

Skip step 1 only when the spec is already concrete and low-risk. Use
`/sprint auto <spec>` to also skip step 3 for specs you have run before and
trust end-to-end.

## Codex Support

The package ships a separate Codex adapter: plan-first sprints with explicit
subagent delegation, optional per-role routing, and Codex lifecycle hooks.
It keeps its own config files, skills, and hooks — it never reads or writes
Claude Code's `.claude/agent-harness*.json`.

### Install

```bash
# From the parent directory that contains agent-harness
codex plugin marketplace add ./agent-harness

# Or, from inside this repository
codex plugin marketplace add .
```

Restart Codex, open `/plugins`, choose the `Agent Harness` marketplace, and
install `agent-harness`. See `docs/codex-install.md` for details.

### Quick Start

Initialize Codex-only model routing:

```text
$agent-harness:agent-harness-init
```

The built-in Codex default keeps every role on `mode: "inherit"`, so Planner,
Evaluator, and Generator subagents inherit the current Codex session model and
reasoning settings. Codex config can also switch any role to explicit routing
with a `model` and optional `reasoning_effort`.

Plan first:

```text
$agent-harness:agent-harness-sprint-plan build a login page with email/password and Google OAuth
```

Then execute an approved plan:

```text
$agent-harness:agent-harness-sprint run the approved plan. Spawn parallel subagents only for disjoint tasks.
```

Codex only spawns subagents when explicitly asked. The Codex skills therefore
name which tasks may run in parallel, which must stay sequential, and which
roles should inherit versus use explicit model or reasoning overrides.

### Skills

| Skill | Usage |
|-------|-------|
| `agent-harness-init` | Initialize Codex-only model routing under `.codex` or `~/.codex` |
| `agent-harness-sprint-plan` | Read-first sprint planning without implementation |
| `agent-harness-sprint` | Execute an approved sprint with explicit subagent delegation |

### Configuration

Codex uses its own config files:

- Project override: `./.codex/agent-harness.local.json`
- User default: `~/.codex/agent-harness.json`

Codex schema v2 supports two route shapes for each role:

- `{"mode": "inherit"}` - use the current Codex session model and reasoning
- `{"mode": "explicit", "model": "...", "reasoning_effort": "..."}` - pass explicit overrides

`reasoning_effort` is optional. If omitted, the role overrides only the model.

Schema: `codex/references/codex-config-schema.md`.

### How It Works

```text
$agent-harness:agent-harness-init
  -> Write Codex-only config under .codex or ~/.codex
  -> Each role uses inherit or explicit model/reasoning routing

$agent-harness:agent-harness-sprint-plan <spec>
  -> Read-only repo exploration
  -> Sprint plan with acceptance criteria, ownership boundaries, and routing notes
  -> User-reviewed plan

$agent-harness:agent-harness-sprint <approved plan>
  -> Initialize .sprint/<timestamp>/ artifacts
  -> Delegate disjoint tasks to parallel subagents when explicitly requested
  -> Pass per-role model and optional reasoning overrides when configured
  -> Run shared-file or dependent tasks sequentially
  -> Evaluate acceptance criteria with concrete evidence
  -> Summarize changes, verification, risks, and any routing fallbacks
```

### Model Routing

The built-in default remains all-inherit. The recommended `balanced` preset is:

| Role | Recommended Route |
|------|-------------------|
| Planner | `gpt-5.5` + `high` |
| Evaluator | `gpt-5.4` + `medium` |
| Generator code | `gpt-5.4` + `high` |
| Generator write | `gpt-5.4` + `medium` |
| Generator research | `gpt-5.4-mini` + `low` |
| Generator collect | `gpt-5.4-mini` + `low` |

If an explicit route is malformed or Codex rejects a configured model or
reasoning override at runtime, that role should warn and fall back to
inherit-mode routing for the current run.

### Requirements

- Codex with plugin support
- Subagent workflows enabled
- Plugin hooks enabled if you want the optional sprint push guard

## Version History

See [CHANGELOG.md](./CHANGELOG.md) and the
[releases](https://github.com/bouob/agent-harness/releases).

Codex support is intentionally separate from the Claude `/sprint` runtime. The
Codex adapter keeps its own config files, skills, and hooks rather than mixing
Claude and Codex engine routing into one schema.

## License

MIT
