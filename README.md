# fern-editor-e2e-fixtures-beta

**Beta/dev** docs-site fixtures for Fern Editor e2e tests. Connected to the `fern-editor-smoke-test-beta`
org on `dashboard-dev.buildwithfern.com` and published to `fern-editor-smoke-test-beta.docs.dev.buildwithfern.com`.

One repo per environment (prod lives in `fern-demo/fern-editor-e2e-fixtures`), so each repo maps 1:1 to
one org/site and editor sessions don't collide. This is test scaffolding, not real content.

## Pages

| Slug | File | Covers |
|---|---|---|
| `unknown-mdx` | `fern/pages/unknown-mdx.mdx` | FERN-307 UC-01..04 — unknown tag renders as a locked source block |
| `runnable-endpoint` | `fern/pages/runnable-endpoint.mdx` | FERN-307 UC-05 — `RunnableEndpoint` page shows no "Unsupported" message |
| `faq-snippet` | `fern/pages/faq-snippet.mdx` | FERN-307 FS-01 — a Help Center FAQ snippet link stays a link when edited |
| `hidden-page` | `fern/pages/hidden-page.mdx` | FERN-307 FS-04/05 — a `hidden: true` page opens with no "Something went wrong" |
| `long-page` | `fern/pages/long-page.mdx` | FERN-308 LP — typing latency / scroll stability on a long page |
| `xss-payload` | `fern/pages/xss-payload.mdx` | FERN-310 XS-01 — script payloads stay inert |

## Publish

Beta is the dev backend, so it needs a **dev** `FERN_TOKEN` (not the prod one):

```bash
fern beta login            # logs into dashboard-dev, writes a dev token
fern beta docs check
fern beta docs publish --force
# or: FERN_TOKEN=<dev-token> fern beta docs publish --force
```

Or just connect this repo in `dashboard-dev.buildwithfern.com` and publish from the UI.

## e2e wiring

Specs read the site + page slug via env (per environment):

```
EDITOR_FIXTURES_DOCS_URL=fern-editor-smoke-test-beta.docs.dev.buildwithfern.com
EDITOR_UNKNOWN_TAG_PAGE_SLUG=unknown-mdx
EDITOR_RUNNABLE_ENDPOINT_PAGE_SLUG=runnable-endpoint
```
