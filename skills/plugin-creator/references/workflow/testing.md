# Test

A test shows that the workflow does what the user asked, on data like a shop's. `pnpm lint` checks the format and the fixtures; it runs nothing. To run the workflow, install the plugin in a test shop, or build the workflow there with the builder's agent and copy its folder into the plugin. Read each node's output against the ask. A pinned node is not proven, so say so when you report.

## Fixtures

A fixture is `fixtures/<name>.json`: `{ "trigger": <payload>, "pins": { "<node id>": <output> } }`.

- Use `sample` for the main path, then one fixture for each edge case the ask implies (a customer with no email, an empty list), named for what it covers.
- **The trigger** payload of a core trigger is in [triggers.md](triggers.md). For a package trigger, take the sample that `npx subbly-plugins nodes show <type>` prints. It must match the trigger's shape.
- **A pin** replaces a node's run with the output you give; the node is recorded `ok` and does not execute. Copy a real output from an earlier run so the nodes after it see real data.
- Pin a loop with its whole output; a node inside a loop body cannot be pinned. Pin a paged node with its joined array.
