# workflow.json

## The folder

| File | Role |
| --- | --- |
| `workflow.json` | The definition: name, trigger, nodes, edges, package pins, `onFailure`, and keys: [secrets.md](secrets.md). |
| `nodes/<id>.js` | One code node each: [code-nodes.md](code-nodes.md). |
| `hooks/<name>.js` | Optional, the hooks of a webhook trigger: [triggers.md](triggers.md). |
| `fixtures/<name>.json` | Test input: [testing.md](testing.md). |

Nothing else in the folder is read.

## The definition

The smallest valid one:

```json
{ "name": "My workflow", "trigger": { "type": "core.manual", "shape": { "type": "object" } }, "nodes": [], "edges": [] }
```

Write a core entry as [core-nodes.md](core-nodes.md) or [triggers.md](triggers.md) gives it, and a package entry as the catalog declares it. There, `Node` is the entry to write, `Output` is what `results.<id>` holds, a trigger's `Payload` is what `results.trigger` holds, and `T` in `Payload<T>` or `Output<T>` is what you write in `shape`.

- `name` is what the merchant sees.
- Node ids are snake_case, start with a letter, and are unique. The trigger is node `trigger`, and its output is `results.trigger`.
- An edge is `{ "from", "to" }`, plus `"output"` naming the case it leaves a `core.switch` on. Several edges out of one node run in parallel.
- `shape` is a JSON Schema for what the catalog cannot know, such as a webhook body.
- `"onFailure": "<node id>"` names a node with no edges that runs once, without retries, when the run fails. Set it when the workflow has side effects, so someone learns which record failed. It sees only part of the failed run:
  - A code node sees `results.error` (`{ reason, node_key, message }`) and `results.run_id`. Everything else, `results.trigger` included, is `undefined`, and the check does not warn. Put the record's id in every error your nodes throw, so the message names it.
  - An email node sees `results.trigger` but not the error. Point `onFailure` at the send node itself and name the record from the trigger.
- Its message asks for a check, not a rerun: a rerun repeats every side effect.
- `packages` holds one caret range per package; `core` takes none. The check adds a missing pin.

## Expressions

A field takes a literal or `{ "expression": "<CEL>" }`. How to write CEL: [cel.md](cel.md).
