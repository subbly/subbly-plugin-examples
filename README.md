# subbly-plugin-examples

Subbly Builder is the AI agent that works inside a Subbly shop's project. A plugin is a package a shop installs into that project to extend the agent: knowledge, tools, scheduled work, a setup chat and per-shop settings. Plugins ship through a marketplace, a git repo with a `marketplace.json` that lists them.

This repo is a working marketplace of examples. Each plugin is a complete, lint-clean [Agent Plugins v1.0.0](https://agent-plugins.org) package you can copy to start your own. The standard covers the manifest and the skills, so other agent clients can read those parts. Everything Subbly-specific sits in one namespace and other clients ignore it.

## Quick start

```bash
npx @subbly/plugins-cli init acme-market   # a new git repo with the marketplace skeleton
cd acme-market
pnpm install                               # tooling, plus the pre-commit lint hook
pnpm skill                                 # the plugin-creator skill for your coding agent
```

Then ask your agent for a plugin, or run `pnpm plugins new <slug>` yourself. When the first plugin is ready, push the repo to a remote and point Subbly at it. [Start your own marketplace](#start-your-own-marketplace) has each step in detail.

## What a plugin can contain

- **Skill**: a procedure or reference the agent loads by itself when a task matches the skill's description.
- **Agent**: a subagent that runs a self-contained job in a fresh context and returns only its result.
- **Instructions**: a few lines the agent sees on every turn of every chat.
- **Setup**: a guided chat that runs once, right after the shop installs the plugin.
- **Script**: fixed code the plugin ships, run in the project sandbox.
- **Workflow**: a graph of steps the builder runs with no user present, started by a schedule, a webhook or the agent.
- **Connector**: a remote MCP server the agent sees as tools, with an API key or OAuth.
- **Config field**: a per-shop value asked at install and handed to the project as an environment variable.

## Examples

| Plugin | Shows |
| --- | --- |
| `plugins/example-notes` | The smallest valid plugin: one skill, nothing else. |
| `plugins/example-automations` | A script with dependencies and a committed lockfile, config fields (text, secret, select), a scheduled workflow with a code node that reads the config fields, always-on instructions, and a skill that calls the script. |
| `plugins/example-agent` | A subagent with a narrow tool allowlist, and a skill that tells the main agent when to spawn it. |
| `plugins/example-sentry` | Setup: `"setup": true` plus an `install` skill that walks the user through wiring the Sentry SDK in the setup chat, with an OAuth connector and a cover image. |
| `plugins/example-contentful` | A connector: a remote MCP server with OAuth, a tool allowlist, plus instructions for its tools. |

## Layout

`marketplace.json` lists every plugin by slug; each plugin lives at `plugins/<slug>/`:

- `plugin.json`: the manifest. `name` must equal the marketplace slug. Subbly's data (display name, config fields, connector auth and tool allowlists) sits under `extensions["co.subbly.builder"]`.
- `skills/<name>/SKILL.md` and optional `mcp.json`: defined by the Agent Plugins standard, at the plugin root.
- `co.subbly.builder/`: builder-only content, ignored by other clients: `agents/<name>/AGENT.md`, `workflows/<slug>/`, `scripts/`, `instructions.md`.

## Start your own marketplace

You need Node 22 or later and pnpm. A marketplace is a git repo that Subbly reads, so push it to a remote Subbly can reach.

### 1. Create the repo

The [`@subbly/plugins-cli`](https://www.npmjs.com/package/@subbly/plugins-cli) package starts a git repo on `main` and writes an empty marketplace with the tooling already wired:

```bash
npx @subbly/plugins-cli init acme-market
cd acme-market
pnpm install
```

`init` writes:

| File | Job |
| --- | --- |
| `marketplace.json` | Lists your plugins and carries the release version. |
| `package.json` | The CLI, ESLint and the `pnpm` scripts below. |
| `eslint.config.mjs`, `.vscode/` | The release gate inline in the editor. |
| `.githooks/pre-commit` | Blocks a commit that fails the gate. `pnpm install` turns it on. |
| `.github/workflows/lint.yml` | Runs the gate on each pull request. |
| `AGENTS.md`, `CLAUDE.md` | Tell your coding agent to use the CLI and the `plugin-creator` skill. |

The marketplace slug comes from the directory name. Pass `--slug <slug>` to choose another, or `--no-git-init` to skip git. To add the skeleton to a repo you already have, run `npx @subbly/plugins-cli init` inside it. It keeps the files that exist.

### 2. Install the plugin-creator skill

```bash
pnpm skill
```

This installs the `plugin-creator` skill. See [The plugin-creator skill](#the-plugin-creator-skill) below.

### 3. Add a plugin

```bash
pnpm plugins new acme-notes --name "Acme notes"
```

This creates `plugins/acme-notes/` with a `plugin.json` and one skill, and lists the plugin in `marketplace.json`. Slugs are claimed once for the whole platform, so put your company in front of a generic name, never ship `example-*`, and never rename a released plugin.

### 4. Add content

```bash
pnpm plugins add skill acme-notes summarize
pnpm plugins add connector acme-notes acme --url https://mcp.acme.com/mcp --oauth
```

`pnpm plugins help` lists every content type and its options. Each command writes the files at the paths the builder reads and edits `plugin.json` and `mcp.json` for you. It refuses what the release would reject and never overwrites a file.

Each placeholder in the new files says TODO. Replace them all with real text. The examples in this repo show what good content looks like.

### 5. Check

```bash
pnpm lint          # zero errors is the release gate
pnpm lint:strict   # warnings fail too, and so does each TODO that is left
```

### 6. Release

```bash
pnpm plugins release   # patch; or minor, major, or an exact X.Y.Z
```

Commit the bump and merge to `main`. The bump in `marketplace.json` is the only release trigger, and it releases every plugin in the repo. A `version` inside `plugin.json` is ignored.

### Or fork this repo

To start from the examples instead, fork this repo, then remove the `example-*` plugins you do not need from `plugins/` and from `marketplace.json`. Copy the closest example to `plugins/<your-slug>/` and set `name` in its `plugin.json` to the same slug. The CLI works here too: `npx subbly-plugins new <slug>`.

### The plugin-creator skill

The skill in `skills/plugin-creator/` is the full guide: every entity, every manifest key, the naming rules and the traps the linter cannot catch. Install it into your agent with the [skills](https://skills.sh) CLI (`pnpm skill` in a marketplace made by `init` runs the same command):

```bash
npx skills add subbly/subbly-plugin-examples --skill plugin-creator
```

Add `-a claude-code -a cursor -a codex` to pick agents, or `-g` to install it globally. A plain git URL works too, so a self-hosted remote is fine.

## Update the CLI

`@subbly/plugins-cli` holds the linter, the scaffold and the marketplace schema. Run `pnpm update @subbly/plugins-cli` to get new rules and templates.

It was `@subbly/plugin-lint`. To move an older marketplace:

1. In `package.json`, replace `@subbly/plugin-lint` with `@subbly/plugins-cli`.
2. In `eslint.config.mjs`, import from `@subbly/plugins-cli/eslint`.
3. Run `pnpm install`.

The `subbly-plugin-lint` command still works. It runs `subbly-plugins lint`.
