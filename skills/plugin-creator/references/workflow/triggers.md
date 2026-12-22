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
- Prefer an event trigger; otherwise, pick the slowest schedule that does the job.
- A scheduled sync reads only what changed since its last run: [memory.md](memory.md).
- A cron has no year: start a one-off with a `core.switch` on the year of `scheduled_at` in the schedule's timezone.
- Payload: `{ scheduled_at, fired_at, timezone, missed }`, both times in UTC.
- The first tick is the next occurrence after publish. A tick during a live run is skipped. Missed ticks collapse into one late tick, with `missed` counting them.

## core.webhook

`{ "type": "core.webhook", "input": { "verification": { "signature": { "in": { "header": "x-signature", "prefix": "sha256=" } }, "key": { "env": "PLUGIN_EXAMPLE__WEBHOOK_SECRET" } } }, "shape": { "type": "object" } }`

- Payload: `{ body, headers, query }`. `shape`, a JSON Schema of the request body, types `body`; without it, `body` is `unknown`.
- Each project gets its own capability URL at install, shown on the workflow page. A delivery to a disabled or unpublished workflow starts nothing and is counted as skipped.
- `input.bodyLimit`: the body cap in bytes, 1 MB by default, up to 10 MB.
- `input.verification` is exactly one of `signature` or `jwt`, plus `key`; without it, the capability URL is the only check. Copy the sender's scheme from its docs, and read every field with `npx subbly-plugins nodes show core.webhook`. A failed check starts no run and counts as skipped.
  - `signature`: `in` is the header or query parameter that holds it; `values` are the other parts the sender signs (a `timestamp` is checked for age, an `id` makes a resent delivery run once); `signs` is the signed text, such as `{timestamp}.{body}`.
  - `jwt`: a signed token in `in`. It must carry `exp`, and `claims` must match exactly.
  - Standard Webhooks, for a sender the user's own developer writes: `{ "signature": { "in": { "header": "webhook-signature", "prefix": "v1,", "separator": " " }, "values": { "id": { "header": "webhook-id" }, "timestamp": { "header": "webhook-timestamp" } }, "signs": "{id}.{timestamp}.{body}", "encoding": "base64" }, "key": { "credential": "orders_hook", "prefix": "whsec_", "encoding": "base64" } }`
- `input.verification.key` says where the key is, never the value. In a plugin workflow it is `{ "env": "PLUGIN_<SLUG>__<KEY>" }`, one of the plugin's own fields, or a field of the plugin's own connector: `{ "credential": "<plugin-slug>__<server>", "field": "WEBHOOK_SECRET" }`. With hooks, it can be a key the workflow owns, `{ "credential": "sender_key" }` with no field: `subscribe` or `handshake` fills it with the secret the sender issues.
- A webhook URL that a web page calls is public: check each id in its body against the shop before a write.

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
