---
name: plugin-creator
description: Create and change Subbly marketplace plugins. Use when the user asks to start a marketplace or create a plugin; when you add a skill, agent, workflow, connector, script, setup step or config field; when you edit plugin.json, mcp.json or marketplace.json; when you release; or when a merged change did not reach the builder.
---

# Plugin Creator

A plugin is a directory in `plugins/<slug>/`. It gives the builder skills, agents, tools, scripts, workflows and config fields. `marketplace.json` lists each plugin, and an unlisted plugin never ships. Working examples of each content type are in the [subbly-plugin-examples](https://github.com/subbly/subbly-plugin-examples) repo.

The builder reads all plugins in one refresh, all-or-nothing. One error in one plugin stops the release of all plugins. `pnpm lint` runs the same check.

Write plugin files with `subbly-plugins` or by editing the file itself. Write no helper scripts to generate or patch them.

## Set up the repo

- **No `marketplace.json` yet:** run `npx @subbly/plugins-cli init`, then `pnpm install`. This makes the marketplace and its git repo.
- **A marketplace without the CLI:** run `pnpm add -D @subbly/plugins-cli`.

Done when `pnpm lint` runs.

## Create a plugin

1. **Choose a slug.** Lowercase letters, digits and single `-`. The platform claims a slug once, so put the vendor in front of a generic name. Done when the user confirms the slug: it is permanent once released.
2. **Scaffold the plugin:** `npx subbly-plugins new <slug> --name "<name shown in the UI>" --description "<what it does for the user>"`. It writes `plugins/<slug>/plugin.json` and a first skill, named after the last word of the slug, and lists the plugin in `marketplace.json`. Pass `--no-skill` when the plugin holds no skill. Done when `pnpm lint` shows 0 errors.
3. **Add content:** `npx subbly-plugins add <type> <slug> ...`. `npx subbly-plugins help` lists the types and their options. Pick the type by the job (see Content types) and read its reference before you write it. Done when each file exists where the CLI put it.
4. **Write the text.** Replace each TODO the CLI wrote, following [writing-for-the-agent.md](references/writing-for-the-agent.md). Done when `pnpm lint` shows no `content/todo` warning.
5. **Run `pnpm lint`.** Done at 0 errors. A warning means content that is dead or broken at runtime: remove the cause, or write down why you keep it.
6. **Release**, as below.

When the CLI cannot run, write the two files by hand. `plugins/<slug>/plugin.json`, with the keys from The manifest below:

```json
{
  "$schema": "https://agent-plugins.org/schemas/1.0.0/plugin.schema.json",
  "name": "<slug>",
  "description": "<what the plugin does for the user>",
  "extensions": { "co.subbly.builder": { "displayName": "<name shown in the UI>" } }
}
```

And its entry in the `plugins` array of `marketplace.json`:

```json
{ "slug": "<slug>", "source": { "type": "local", "path": "plugins/<slug>" } }
```

## Update a plugin

Change the files at their paths, then do steps 4 to 6 of Create a plugin. Before you remove a config field, search the scripts and `mcp.json` for its variable.

Keep each released name. A renamed plugin slug drops every installation, and a renamed connector drops every user's credentials. Change `displayName` instead. Details: [names-and-collisions.md](references/names-and-collisions.md).

## Release

Run `npx subbly-plugins release` (a patch bump; or `minor`, `major`, an exact `X.Y.Z`) and merge to `main`. The version bump in `marketplace.json` is the only release trigger, and it releases every plugin in the repo. Content merged without a bump changes nothing. Keep `main` append-only: released commits are pinned by sha.

## Content types

Pick the type by the job.

**Skill** teaches a procedure, an API or a convention. The main agent loads it by itself when a task matches its description, so the description decides whether it ever fires. It costs nothing until then.

**Agent** runs noisy, self-contained work in a fresh context and returns only its final message. It starts knowing nothing about the shop, the stack or the conventions. Knowledge the main agent can read is a skill, not an agent.

**Instructions** hold a rule on every turn of every chat. The file goes verbatim into each prompt of each project that installs the plugin, so keep it to a few lines and move all conditional content to a skill. The release never validates it, and it costs context on each turn, forever.

**Setup** is a guided chat that runs once, right after the user installs the plugin. Use it when the install is not complete until someone edits the project or answers a question.

**Script** is fixed code the plugin ships, run in the project sandbox. Use it when fixed code beats the model: a health check, a data pull, a fixed transform.

**Workflow** is work the builder runs on its own, with no user present: a schedule, a webhook or the agent starts it, and a graph of nodes carries it out. Each project gets it switched off and the merchant turns it on.

**Connector** brings a remote MCP server the agent sees as tools, with an API key or OAuth.

**Generated secret** is a variable the builder fills with a random value at install, declared in `secrets`. Use it for a value nobody should type, such as a session signing secret.

**Config field** collects a per-shop value at install, such as a key, a URL or a toggle, and hands it to the project as an environment variable. The variable name lands in the project's git-committed `example.env`.

| Type | Reference |
| --- | --- |
| Skill | [skills.md](references/skills.md) |
| Agent | [agents.md](references/agents.md) |
| Instructions | [writing-for-the-agent.md](references/writing-for-the-agent.md) |
| Setup | [setup.md](references/setup.md) |
| Script | [scripts.md](references/scripts.md) |
| Workflow | [workflows.md](references/workflows.md) |
| Connector | [connectors.md](references/connectors.md) |
| Config field, generated secret | [config-fields.md](references/config-fields.md) |
| Any rename | [names-and-collisions.md](references/names-and-collisions.md) |

## The manifest

`plugin.json` follows the [Agent Plugins](https://agent-plugins.org) standard 1.0.0. Every Subbly-only key sits under `extensions["co.subbly.builder"]`, so a client that knows nothing about Subbly skips it.

- `$schema` is exactly `https://agent-plugins.org/schemas/1.0.0/plugin.schema.json`. `name` is the slug. `description` is required, up to 500 characters: say what the plugin does for the user.
- `displayName` is what the UI shows, never `name`. `image` adds a cover. `default: true` installs into every project with no user present.
- Leave `version` out: the builder discards it. `author` (`name`, `email`, `url`), `homepage`, `repository`, `license` and up to 20 `keywords` are accepted.
- An unknown key at the root or inside the namespace fails the release. Each content type adds its own keys; its reference names them.

Standard content (`plugin.json`, `mcp.json`, `skills/`) is at the plugin root. Subbly-only content is in `co.subbly.builder/`. The builder ignores builder content at the plugin root, and the release still succeeds, so a misplaced file fails silently.

```
plugins/<slug>/
   plugin.json                    manifest
   mcp.json                       optional, remote MCP servers
   skills/<name>/SKILL.md         skills
   skills/install/SKILL.md        required when the manifest sets setup: true
   co.subbly.builder/             builder-only content
      agents/<name>/AGENT.md
      workflows/<slug>/workflow.json
      scripts/
      instructions.md
```

**Cover.** Commit a PNG, JPEG or WebP of at most 1 MB in the plugin and set `image` to its path from the plugin root, for example `"image": "cover.webp"`. The UI shows it as a wide banner, so a landscape image such as 1536x1024 works. The builder checks the bytes, not the extension, and refuses SVG. The path is plain segments (letters, digits, `.`, `_`, `-`) with no leading slash, no `..` and no dotfiles. A value that starts with `http://` or `https://` is a remote URL and is never checked. A missing, oversized or wrong-type file fails the release of all plugins, and `pnpm lint` checks only the string, not the file.

## A merged change did not arrive

1. Did you bump `version` in `marketplace.json`?
2. Did the refresh fail? One bad plugin blocks all. The call that starts the refresh still reports success, so read the marketplace's recorded refresh error.
3. Is the content in `co.subbly.builder/`, not at the plugin root?
4. Does a required config field with no value hold the installation on an old version?

## What the linter cannot check

PR review is the security gate. Prompt-injection surface in instructions and skills, agent tool lists, whether a field must be `secret`, and the size of `instructions.md` have no mechanical check.
