# Triggers

`trigger` in `workflow.json` is one entry with no `id`, and its output is `results.trigger`. The three core triggers are below. A package trigger comes from a package, such as `subbly`.

## core.manual

`{ "type": "core.manual", "shape": { "type": "object", "properties": { "code": { "type": "string" } }, "required": ["code"] } }`

- `shape` (required): a JSON Schema of the payload. `results.trigger` is the payload.
- Only the agent starts one; the user has no Run button.

## core.schedule

`{ "type": "core.schedule", "input": { "cron": "0 9 * * 1", "timezone": "Europe/London" } }`

- `input.cron`: a 5-field cron, or a list of them, with ticks at least 5 minutes apart. The extensions `L`, `W`, `#`, and `?` fail the release check.
- `input.timezone`: an IANA timezone, the shop's timezone by default.
- Payload: `{ scheduled_at, fired_at, timezone, missed }`.
- The first tick is the next occurrence after publish. A tick during a live run is skipped. Missed ticks collapse into one late tick, with `missed` counting them.

## core.webhook

`{ "type": "core.webhook", "input": { "verification": { "strategy": "standard_webhooks", "key": { "credential": "orders_hook" } } }, "shape": { "type": "object" } }`

- Payload: `{ body, headers, query }`. `shape`, a JSON Schema of the request body, types `body`; without it, `body` is `unknown`.
- Each project gets its own capability URL at install, shown on the workflow page. A delivery to a disabled or unpublished workflow starts nothing and is counted as skipped.
- `input.bodyLimit`: the body cap in bytes, 1 MB by default, up to 10 MB.
- `input.verification.strategy`:
  - `url`: the capability URL is the only check.
  - `standard_webhooks`: the Standard Webhooks headers. When the user's own developer writes the sender, use this one.
  - `hmac` or `ecdsa`: a signature in the header that `header` names. Optional: `algorithm` (`sha256` by default; `hmac` also takes `sha1` and `sha512`, `ecdsa` `sha384` and `sha512`), `encoding` (`hex` or `base64`; `hex` by default for `hmac`, `base64` for `ecdsa`), `prefix` (the text before the signature, such as `sha256=`), `payload` (the signed text, `{body}` by default, with `{timestamp}` for the timestamp), and `timestamp: { header, tolerance }` (the timestamp's header, and how many seconds off it can be, 300 by default).
- `input.verification.key`, on every strategy except `url`, says where the key is, never the value. In a plugin workflow it names a field of the plugin's own connector: `{ "credential": "<plugin-slug>__<server>", "field": "WEBHOOK_SECRET" }`. With hooks, it can be a key the workflow owns, `{ "credential": "sender_key" }` with no field: `subscribe` or `handshake` fills it with the secret the sender issues.

### Hooks

`trigger.hooks` registers the workflow's address with the sender, so the merchant pastes nothing. Each hook is a file `hooks/<name>.js` that exports `run(input, ctx)` and runs in an isolate.

1. Pick the hooks the sender needs. Use `subscribe` and `unsubscribe`, as a pair, when the sender has an API that creates and deletes webhook endpoints. Add `renew` when the endpoint expires. Add `handshake` when the sender sends a check request to the address before events.
2. Declare each hook under `trigger.hooks`: `hosts`, `env` and `credential` for the three API hooks, `when` for `handshake`.
3. Write `hooks/<name>.js` for each hook to the contract below. The step is done when each declared hook has its file and each file has its declaration.

```json
"hooks": {
  "subscribe":   { "hosts": ["api.example.com"], "env": ["PLUGIN_EXAMPLE__TOKEN"] },
  "unsubscribe": { "hosts": ["api.example.com"], "env": ["PLUGIN_EXAMPLE__TOKEN"] },
  "handshake":   { "when": { "query": "hub.challenge" } }
}
```

| Hook | Input | Returns | Runs |
| --- | --- | --- | --- |
| `subscribe` | `{ url, providerIds, secrets }` | `{ providerIds, secrets?, expiresAt? }` | When a project enables the workflow |
| `unsubscribe` | `{ providerIds }` | nothing | When the workflow is disabled, removed or uninstalled |
| `renew` | `{ url, providerIds, secrets }` | what `subscribe` returns | At half the time to `expiresAt`; without `renew`, `subscribe` runs in its place |
| `handshake` | `{ method, headers, query, body, secrets }` | `{ body, headers?, secrets? }` or `null` | When the sender checks the address |

- `providerIds` are the sender's ids for the endpoint. The workflow keeps them and passes them to the next hook.
- Make `subscribe` idempotent on `url`. A retry calls it again with the same `url` and the `providerIds` it holds: reuse and enable the endpoint they name, and create one only when the sender holds none of them.
- `unsubscribe` treats an id the sender no longer holds as removed and returns normally.
- `subscribe`, `unsubscribe` and `renew` take `hosts`, `env` and `credential` as a code node does, and finish within 15 seconds. Throw `RetryableError` when a retry can fix the failure.
- `handshake` answers from its input alone, within 3 seconds: it has no `fetch`, `hosts`, `env` or `credential`. `when` names the request it answers: a `query` parameter, a `header`, a top-level `body` field of a JSON body under 16 KB, or `{ "method": "HEAD" }`. In the declaration, `headers` lists the `x-` reply headers it may set. A string `body` goes out as `text/plain`, any other value as JSON. Return `null` to pass the request on as an event.
- The `secrets` that `subscribe` or `handshake` returns fill the workflow's key (see `input.verification.key`). `handshake` secrets count only while the workflow registers.

## Package triggers

A package trigger, such as `subbly.subscription.paused`, takes the input and gives the payload that the package declares. Enabling the workflow subscribes it at the app, so there is no URL to paste. A field the API returns only with `expand` arrives as `null`; fetch it with the subject's `get` node and `expand`.
