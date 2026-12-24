# Secrets

A plugin workflow uses only what the plugin itself ships, because nothing else is sure to be in the shop. The node type decides where a key comes from:

| Node | Secret | How |
| --- | --- | --- |
| Package node | its package credential | The catalog names it under `credential`. Only the `subbly` credential exists in every project. |
| `core.http.request` | a connector of the plugin's own `mcp.json` | `"credential": "<plugin-slug>__<server>"` |
| `core.mcp` | the connector's own | Nothing to set. Use a connector of the plugin's own `mcp.json`. |
| Code node, webhook hook | a config field of the plugin | `ctx.env.PLUGIN_<SLUG>__<KEY>`, or the same `credential` |

- `env` holds only the plugin's own config fields, by their variable name: [config-fields.md](../config-fields.md). A key with no field in `plugin.json` fails the release.
- In a credential name, slug hyphens turn into underscores: plugin `acme-kit` with server `crm` is `acme_kit__crm`.
- A `credentials` block in `workflow.json` fails the release. It declares a key the merchant brings, and a plugin workflow has none.
- A webhook's key, in `input.verification.key`, is `{ "env": "PLUGIN_<SLUG>__<KEY>" }`, a field of the plugin's own connector, such as `{ "credential": "acme_kit__crm", "field": "WEBHOOK_SECRET" }`, or a secret the workflow owns, `{ "credential": "<name>" }` with no field. The `subscribe` or `handshake` hook can fill an owned secret with the key the sender issues: [triggers.md](triggers.md).

A value that a node logs, returns, or stores is kept as written. Log ids and statuses, and keep secret values inside the request that uses them.
