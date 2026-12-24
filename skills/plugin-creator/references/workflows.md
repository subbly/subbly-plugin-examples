# Workflows

## The goal

A merchant wants a result without doing the work: the report is there on Monday, a paused subscriber gets a note, the CRM knows about each new order. A workflow delivers it while nobody is watching. A plugin ships it to shops you never see, so aim for one that still delivers in three months, in a large shop, on a day when a vendor is down.

## How it works

One trigger starts a run: a schedule, a webhook, an event in the shop or a connected service, or the agent. Nodes joined by edges do the work. Each node does one thing and its output is recorded, so later nodes read it as `results.<id>`, and a failed run shows where it stopped and can continue from there.

Package nodes are typed, retried calls to a service; the shop itself is the package `subbly`. Core nodes route, join, loop, wait, call HTTP, and send email. Code nodes shape data. Chat nodes hand a step to an agent when it needs a language model or changes the site. Prefer them in that order.

A plugin ships a workflow as a folder, with a `workflow.json` and a file per code node. `pnpm lint` checks it (the check, in the references), and the release runs the same check. The agent in the builder writes the same format for a merchant, so a workflow you built and tested there can move into a plugin as it is.

## What a good workflow looks like

- **It does what the user asked and nothing else.** Times are in the merchant's timezone, and a one-off checks the year, because a cron has none.
- **It is as small as the job.** Each node that succeeds in production costs the shop one action, per page of a list and per element of a loop; loop, switch, merge, and wait nodes are free. An event beats a schedule, and a slow schedule beats a fast one. A run with nothing to do ends before it reads a large list, and a list is filtered before the loop. A chat gets only the input it needs and stays out of loops.
- **It is safe to run twice.** Retries, reruns, and the next run all meet the work of the last one, so a side effect checks for a marker first and leaves one behind. The same marker stops a workflow whose own write triggers it again.
- **It fits the real numbers.** Any shop that installs the plugin can turn it on, so take a large shop's records, compare them with the limits, and leave a third to spare. A time window, page limit, or cap that leaves records out still looks like success.
- **It tells someone when it breaks**: `onFailure` when there are side effects, and a report of the elements a loop skipped. A record it cannot handle, such as an order with no email, fails the run with an error that names the record: a quiet skip looks like success. Skip quietly only what needs no work, such as a repeat.
- **It is careful with people and access.** Marketing mail follows consent, a public webhook checks the ids it receives against the shop, and keys stay in config fields and connectors.

## Getting there

Start from the result: what starts a run, and what each run changes. Fill small gaps in the ask with sensible defaults.

Take the building blocks from the builder's catalog, because types and fields written from memory tend to be wrong. `npx subbly-plugins packages` lists the packages, `npx subbly-plugins nodes search <words>` finds a node, such as `nodes search subscription cancel`, and `npx subbly-plugins nodes show <type>` prints its input, its output and, for a trigger, the payload with a sample.

Build in small steps and run `pnpm lint` often: it runs the same check as the release. Then run the workflow in a test shop, on data like a large shop's and with the awkward cases the ask implies, and read what each node returned.

When the workflow sends, writes, loops, uses a chat, takes a webhook, or runs more than once a day, have a subagent review it before that run. Give it this page, the workflow's folder, the user's ask, and the volume of a large shop. Ask it for two separate lists, read only:

- **The ask**: what the user asked for that is missing or wrong, and what the workflow does that nobody asked for, quoting the ask.
- **Production**: assume the workflow fails in production and find how, against "What a good workflow looks like", with the node and the proof.

A violation breaks a run, a limit, or the ask; the rest are judgement calls, marked as such. The report skips what `pnpm lint` checks and what is fine, and has 300 words at most in all, worst first, one line per problem. Fix the violations.

Close with one message: what the workflow does and when, the defaults you chose, the actions per run and per day in a large shop, what the test did not prove, and the review findings you left.

## Where care matters most

- A test runs live: orders really change, and outside services really get the call. Pin every node with a side effect until the user says yes to it, also when its key is still missing.
- One error in one workflow fails the release of every plugin in the marketplace. An unknown type or field is such an error. The message names the file, line and column.
- A plugin workflow has only the keys the plugin ships: [workflow/secrets.md](workflow/secrets.md).

## The folder

`co.subbly.builder/workflows/<slug>/`, one folder per workflow. `npx subbly-plugins add workflow <plugin> <slug>` writes it.

```
workflows/<slug>/
   workflow.json           the graph
   nodes/<id>.js           one file per code node
   hooks/<name>.js         optional, the webhook hooks of a core.webhook trigger
   fixtures/<name>.json    optional, sample trigger payloads
```

A small one, with a schedule, a code node, and a config field of the plugin:

```json
{
  "name": "Hourly greeting",
  "trigger": { "type": "core.schedule", "input": { "cron": "0 * * * *" } },
  "nodes": [{ "id": "greeting", "type": "code", "env": ["PLUGIN_EXAMPLE__GREETING"] }],
  "edges": [{ "from": "trigger", "to": "greeting" }]
}
```

```js
// nodes/greeting.js
export const run = async (results, ctx) => {
  return { text: `${ctx.env.PLUGIN_EXAMPLE__GREETING} at ${results.trigger.scheduled_at}` }
}
```

- The folder is the declaration. `plugin.json` lists nothing about workflows, and a `workflows` key there fails the release.
- The folder name is the slug: 1-64 lowercase alphanumerics with single `-` separators.
- The builder stores the workflow as `<plugin-slug>__<slug>`. That full slug is at most 64 characters.
- A file directly inside `workflows/` fails the release. So does a `package.json` in a workflow folder: code nodes use `fetch` and the platform libraries only.

## What a project gets

- At install, each project gets each workflow, switched off. The merchant turns it on in the install dialog or on the Workflows page.
- The agent can read and run a plugin workflow. It cannot edit one.
- A new release moves each project to the new version of each workflow. An unchanged workflow is not touched. A changed one keeps its switch, its runs and its webhook address. A new one arrives switched off.
- When a release drops a workflow, the project keeps the row and its runs, but nothing can start it.
- When the merchant removes the plugin, its workflows and their runs go with it.

## Look it up

| For | Read |
| --- | --- |
| Files, edges, `onFailure`, package pins | [workflow/workflow-json.md](workflow/workflow-json.md) |
| Triggers and webhook verification | [workflow/triggers.md](workflow/triggers.md) |
| Core nodes | [workflow/core-nodes.md](workflow/core-nodes.md) |
| Code nodes | [workflow/code-nodes.md](workflow/code-nodes.md) |
| Chat nodes | [workflow/chat-nodes.md](workflow/chat-nodes.md), and [writing-for-the-agent.md](writing-for-the-agent.md) for any text an agent runs |
| Expressions | [workflow/cel.md](workflow/cel.md) |
| Every page of a list | [workflow/pages.md](workflow/pages.md) |
| Limits, rate limits, retries | [workflow/limits.md](workflow/limits.md) |
| State between runs, markers | [workflow/memory.md](workflow/memory.md) |
| Any email | [workflow/emails.md](workflow/emails.md) |
| Keys and credentials | [workflow/secrets.md](workflow/secrets.md) |
| Fixtures, pins | [workflow/testing.md](workflow/testing.md) |
