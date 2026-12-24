# Triggers

`trigger` in `workflow.json` is one entry with no `id`, and its output is `results.trigger`. The three core triggers are below. A package trigger, such as one of `subbly`, comes from the catalog.

## core.manual

`{ "type": "core.manual", "shape": { "type": "object", "properties": { "code": { "type": "string" } }, "required": ["code"] } }`

- `shape` (required): a JSON Schema of the payload. `results.trigger` is the payload.
- Only the agent starts one in production; the user has no Run button.

## core.schedule

`{ "type": "core.schedule", "input": { "cron": "0 9 * * 1", "timezone": "Europe/London" } }`

- `input.cron`: a 5-field cron, or a list of them, with ticks at least 5 minutes apart. The extensions `L`, `W`, `#`, and `?` fail the check.
- `input.timezone`: an IANA timezone, the shop's timezone by default.
- Prefer an event trigger; otherwise, pick the slowest schedule that does the job.
- A scheduled sync reads only what changed since its last run: [memory.md](memory.md).
- A cron has no year: start a one-off with a `core.switch` on the year of `scheduled_at` in the schedule's timezone.
- Payload: `{ scheduled_at, fired_at, timezone, missed }`, both times in UTC.
- The first tick is the next occurrence after publish. A tick during a live run is skipped. Missed ticks collapse into one late tick, with `missed` counting them.

## core.webhook

`{ "type": "core.webhook", "input": { "verification": { "signature": { "in": { "header": "x-signature", "prefix": "sha256=" } }, "key": { "credential": "orders_hook" } } }, "shape": { "type": "object" } }`

- Payload: `{ body, headers, query }`. `shape`, a JSON Schema of the request body, types `body`; without it, `body` is `unknown`.
- Each project has its own capability URL for the workflow, shown on the workflow's page. A delivery to a workflow that is off or unpublished starts nothing and is counted as skipped.
- `input.bodyLimit`: the body cap in bytes, 1 MB by default, up to 10 MB.
- `subject`: a CEL expression over `results.trigger` that names the record a delivery is about, such as `{ "expression": "string(results.trigger.body.data.id)" }`. Set it whenever the workflow writes to the provider it listens to: the write can send the webhook again, and the workflow starts itself on the same record. The check covers the fields it reads.
- A webhook URL that a web page calls is public: check each id in its body against the shop before a write.
- For a webhook from another service, ask which service sends it, and take the signature header and format from its docs. Do not invent them.
- `input.verification` is exactly one of `signature` or `jwt`, plus `key`; without it, the capability URL is the only check. Copy the sender's scheme from its docs, and read every field of `core.webhook` in the catalog. A delivery that fails the verification starts no run and counts as skipped.
  - `signature`: `in` is the header or query parameter that holds it; `values` are the other parts the sender signs (a `timestamp` is checked for age, an `id` makes a resent delivery run once); `signs` is the signed text, such as `{timestamp}.{body}`.
  - `jwt`: a signed token in `in`. It must carry `exp`, and `claims` must match exactly.
  - Standard Webhooks, for a sender the user's own developer writes: `{ "signature": { "in": { "header": "webhook-signature", "prefix": "v1,", "separator": " " }, "values": { "id": { "header": "webhook-id" }, "timestamp": { "header": "webhook-timestamp" } }, "signs": "{id}.{timestamp}.{body}", "encoding": "base64" }, "key": { "credential": "orders_hook", "prefix": "whsec_", "encoding": "base64" } }`
- `input.verification.key` says where the key is, not its value: `{ "credential": "orders_hook" }` is a secret this workflow owns, `{ "credential": "shop__stripe", "field": "WEBHOOK_SECRET" }` is a field of a connection, and `{ "env": "SENDER_SECRET" }` is an environment variable. Which of them you can use, and who sets the value: [secrets.md](secrets.md).

### Hooks

When the sender has an API that registers webhooks, or checks the address first, add `trigger.hooks` so the user pastes nothing. Each hook is `hooks/<name>.js`, exports `run(input, ctx)` and runs in an isolate. Take the sender's endpoints and fields from its docs. Do not invent them. Declare only the hooks the sender needs: `renew` when the endpoint expires, `handshake` when it checks the address before it sends events.

```json
"hooks": {
  "subscribe":   { "hosts": ["api.example.com"], "env": ["EXAMPLE_TOKEN"] },
  "unsubscribe": { "hosts": ["api.example.com"], "env": ["EXAMPLE_TOKEN"] },
  "renew":       { "hosts": ["api.example.com"], "env": ["EXAMPLE_TOKEN"] },
  "handshake":   { "when": { "query": "hub.challenge" } }
}
```

| Hook | Input | Returns | Runs |
| --- | --- | --- | --- |
| `subscribe` | `{ url, providerIds, secrets }` | `{ providerIds, secrets?, expiresAt? }` | When the workflow goes live |
| `unsubscribe` | `{ providerIds }` | nothing | When it stops: turned off or removed |
| `renew` | `{ url, providerIds, secrets }` | what `subscribe` returns | At half the time to `expiresAt` |
| `handshake` | `{ method, headers, query, body, secrets }` | `{ body, headers?, secrets? }` or `null` | When the sender checks the address |

- `subscribe` and `unsubscribe` come as a pair. `renew` needs `subscribe`. Without `renew`, `subscribe` runs again with the ids it holds.
- `subscribe` is called again with the same `url` on a retry: reuse and enable the endpoint that `providerIds` names, and create one only when the sender holds none of them.
- `providerIds` are the sender's ids for the endpoint, kept and passed to the next hook. In `unsubscribe`, an id the sender no longer holds counts as removed: return normally.
- `subscribe`, `unsubscribe` and `renew` take `hosts`, `env` and `credential`, as a code node does, and finish within 15 seconds. Throw `RetryableError` for a failure that a retry can fix.
- `handshake` takes no `hosts`, `env` or `credential` and has no `fetch`. It finishes within 3 seconds. `when` marks the request: a `query` parameter, a `header`, a top-level `body` field of a JSON body under 16 KB, or `{ "method": "HEAD" }`. `headers` lists the `x-` reply headers it may set. A string `body` goes out as `text/plain`, any other value as JSON. Return `null` to treat the request as an event.
- Secrets that `subscribe` or `handshake` returns become the workflow's own key, so `key` is `{ "credential": "<name>" }` with no field. `handshake` keeps them only while the workflow registers.
- A failed `subscribe` shows on the workflow and does not stop a publish.

## Package triggers

A package trigger, such as `subbly.subscription.paused`, takes the input and gives the payload that the catalog declares. It is subscribed at the app when the workflow goes live, so there is no URL to paste. The package names the subject of each event itself. A field the API returns only with `expand` arrives as `null`; fetch it with the subject's `get` node and `expand`.
