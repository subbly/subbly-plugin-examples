---
name: install
description: Finish setting up the Sentry plugin after install. Use in the setup chat, or whenever the Sentry SDK wiring this plugin expects is missing from the project.
---

# Sentry setup

Goal: the site reports client and server errors to Sentry with readable stack traces, and preview noise stays apart from production events. Use your general knowledge of `@sentry/nextjs` and the Next.js App Router; this skill records the project conventions.

## 1. Connect

Check your tool catalog for the Sentry connector tools. When they are missing, ask the user to open project settings > Connectors and connect Sentry. Done when the tools are in the catalog.

## 2. Find the project and its DSN

When `NEXT_PUBLIC_SENTRY_DSN` and `SENTRY_AUTH_TOKEN` are both set in the env, go to step 5.

Ask the user one question: do they already have a Sentry project for this site?

- **Yes.** Find it with `find_organizations` and `find_projects`. With one match, confirm it. With several, ask which one.
- **No.** The connector cannot create projects. Walk the user through sentry.io > Projects > Create Project, platform Next.js. When they say it exists, find it as above.

Read the DSN with the meta-tool: `execute_sentry_tool` with `name: 'find_dsns'` and the arguments `organizationSlug` and `regionUrl` (both from `find_organizations`) and `projectSlug`. `find_dsns` is reachable only this way; `search_sentry_tools` gives its schema. Use the first client key's DSN. When the call errors, the user can copy it from Settings > Projects > their project > Client Keys (DSN).

Done when you hold the DSN, the org slug and the project slug. Step 6 writes the slugs as literals.

## 3. Explain the auth token

In one or two plain sentences, tell the user what the token buys. The live site's code is compressed; the token lets Sentry map each error back to the original line, so the user and the agent can find and fix it fast. It is optional: without it, errors still arrive, only harder to read.

The connector cannot create tokens. The user creates one at Sentry > Settings > Developer Settings > Organization Tokens > Create New Token. Its scopes are fixed and include Source Map Upload, so it needs only a name.

Done when the user knows what the token is for and where to create it.

## 4. Collect the config

Call `request_info` with `type: 'env-vars'` and the standard Sentry names, with no plugin prefix:

- `NEXT_PUBLIC_SENTRY_DSN`: the project's public client key, safe in the browser. Pre-fill it as `default` with the DSN from step 2, so the user only confirms it.
- `SENTRY_AUTH_TOKEN`: the token from step 3, marked optional, with where to create it.

The form is the only way to collect both values: it saves them straight into the env and syncs them into the sandbox. Refer to them by name from then on. Done when the user submits the form.

## 5. Wire the SDK

Run `pnpm add @sentry/nextjs@latest`. The project runs a current Next.js with Turbopack, which only recent SDK majors (v10+) support, so always install `@latest`. A peer dependency conflict, or a build that cannot find a Sentry export used below, means an outdated SDK: install `@latest` again.

Follow the official Next.js manual-setup layout: one init per runtime, a router instrumentation hook, a server error hook and a global error boundary.

```ts
// instrumentation-client.ts
import * as Sentry from '@sentry/nextjs'

Sentry.init({
  dsn: process.env.NEXT_PUBLIC_SENTRY_DSN,
  environment: process.env.NODE_ENV,
})

export const onRouterTransitionStart = Sentry.captureRouterTransitionStart
```

`sentry.server.config.ts` and `sentry.edge.config.ts` each hold the same `Sentry.init` call, without the router export.

```ts
// instrumentation.ts
import * as Sentry from '@sentry/nextjs'

export async function register() {
  if (process.env.NEXT_RUNTIME === 'nodejs') {
    await import('./sentry.server.config')
  }
  if (process.env.NEXT_RUNTIME === 'edge') {
    await import('./sentry.edge.config')
  }
}

// The site deploys to Netlify serverless functions, which can freeze the
// process right after the response. Without the flush, server events are
// captured but never delivered.
export async function onRequestError(...args: Parameters<typeof Sentry.captureRequestError>) {
  Sentry.captureRequestError(...args)
  await Sentry.flush(2000)
}
```

```tsx
// app/global-error.tsx
'use client'

import * as Sentry from '@sentry/nextjs'
import { useEffect } from 'react'

export default function GlobalError({ error }: { error: Error & { digest?: string } }) {
  useEffect(() => {
    Sentry.captureException(error)
  }, [error])

  return (
    <html>
      <body>Something went wrong.</body>
    </html>
  )
}
```

Done when the five files exist and the build passes.

## 6. Source maps

Wrap the Next.js config so every deploy uploads client and server source maps:

```ts
// next.config.ts
import { withSentryConfig } from '@sentry/nextjs'

const nextConfig = {
  // existing config stays as is
}

export default withSentryConfig(nextConfig, {
  org: '<org-slug>',
  project: '<project-slug>',
  silent: true,
  widenClientFileUpload: true,
})
```

- Write the org and project slugs from step 2 as literals; they are stable.
- Sentry reads `SENTRY_AUTH_TOKEN` from the env by itself, so the config has no `authToken` option. The token lives only in the env.
- Release tracking is automatic: the build runs in a git worktree, so Sentry names each release after the commit and tags every error with it. Leave `release.name` unset.
- Without a token, the build still passes: the wrapper logs a warning and skips the upload.

Done when the build passes with the wrapper.

## 7. Verify

Throw one test error from a server action or a temporary route. Ask the user to confirm it in Sentry, then remove the test code. Set up error reporting only; add tracing or replays when the user asks for them.

Done when the user has seen the event and the test code is gone.

## Reference

- `environment: process.env.NODE_ENV` keeps preview noise out of production triage: the builder preview reports as `development`, the deployed site as `production`. Keep the environment read from `NODE_ENV`.
- Source maps apply to production events only. Preview events show dev-server or minified frames by design. Tell the user this up front, and check the mapping only on an event from the published site.
- When the user says an event is missing or unmapped, first check which environment they filter on in Sentry: the event often sits under the other one.
- Server events that never arrive from the published site mean the serverless function ended before delivery. The `flush` in `onRequestError` is the fix.
- The DSN is a public identifier, safe in the browser. The auth token is a secret: it stays in the env, out of the code and out of the chat.
