---
name: lucen-api
description: >-
  Read and change a Lucen organization through the Lucen REST API (or its SDKs,
  heylucen for Python and @heylucen/sdk for TypeScript): sources and accounts
  that need attention, data loading, sync history and schedules, table
  freshness, dashboards, alerts, brands and budgets, e-commerce and the
  workspace. Use when code or an agent must check, monitor or manage the Lucen
  setup with a service key. For questions about the data
  itself (spend, conversions, revenue) use the Lucen MCP server (lucen-data).
---

# Lucen API

Base URL `https://lucen-api.blumie.io/v1`. Machine reference:
`https://lucen-api.blumie.io/v1/openapi.json` (read it for exact fields);
people's reference: `https://lucen-api.blumie.io/v1/docs`.

**API or MCP?** The MCP server answers questions about the data in the
warehouse ("what did we spend on Meta last week"). The API reads the setup and
its status ("which sources need reconnecting", "when does the history finish
loading", "did last night's sync fail"). Use both when a task needs both.

## Auth

Every call sends `Authorization: Bearer <service key>` (`lucen_sk_...`). Read
the key from the `LUCEN_API_KEY` environment variable; never print it, never
put it in a file you commit or in a browser. A key belongs to one organization
and has permissions:

| Area | Covers |
|---|---|
| `sources` | connectors, connections, account status, data loading, datasets, destinations, transfers, syncs, tables, sync schedules, Sync now |
| `dashboards` | Blocks dashboards, folders, sharing, saved queries |
| `alerts` | alerts, watches, reports, budget pacing |
| `brands` | brands, budgets, campaigns and creatives |
| `audiences` | conversions per brand |
| `ecommerce` | the E-commerce pages: orders, sales, customers, costs |
| `workspace` | organization settings, members, Slack, tickets, the metric catalog, the plan and usage |

Each area is `<area>:read` (GET) and `<area>:write` (changes; it includes the
read). A few POSTs only read (render a dashboard, run a saved query, preview an
alert) and need only the read. A few reads show what the portal shows only to
owners (e-commerce costs and Finance, the Slack channel list, team usage) and
need the write. The document names each operation's permission in
`x-required-permission`. Older keys show their permissions under these names
in `GET /me`.

## Changes

Send an `Idempotency-Key` header (a UUID) on every `POST`, `PUT`, `PATCH` and
`DELETE`. The same request with the same key within 24 hours answers what it
answered the first time (`Idempotent-Replayed: true`) and does not run again.
Neither SDK retries a change on its own: retry with the same key. A change made
with a key shows as made by `Lucen API`.

## First three calls

1. `GET /me`: the organization, the key's `permissions` and `limits`. Do not
   call an operation whose permission is missing: it answers 403.
2. `GET /account-status/summary` (or `GET /connections`): what needs someone
   to act (`action_required`, `reason_code`).
3. `GET /data-loading`: whether the first sync and the history are still
   loading, with an estimate.

Python:

```python
from heylucen import Lucen          # pip install heylucen (not lucen, not lucen-sdk)

lucen = Lucen()                      # reads LUCEN_API_KEY
me = lucen.me()
for connection in lucen.connections.iterate():
    if connection.action_required:
        print(connection.label, connection.reason_code, connection.reason)
print(lucen.status.get_data_loading())
```

Every operation is `lucen.<tag>.<operationId>(...)`; the tags are the groups
of the document (`GET /openapi.json`). TypeScript (`npm install @heylucen/sdk`):
`new Lucen()` reads `LUCEN_API_KEY` and methods are camelCase
(`lucen.syncs.listTables()`).

## Pagination

Lists answer `{"data": [...], "next_cursor": ..., "has_more": ...}`. Send
`limit` (1 to 100) and `cursor=<next_cursor>` until `has_more` is false. A
cursor is valid only for the same list and filters. In Python,
`iterate()` / `iterate_<noun>()` do this.

## Errors

Every error is `{detail, code, params, request_id, hint}`. Follow `hint`;
report `request_id` to people when it fails. Main codes:

- 401 `invalid_key`, `key_expired`, `key_revoked`: the key does not work; a
  person must create a new one. Do not retry.
- 403 `insufficient_scope`: `params.required_scope` names the missing
  permission; tell the person. `api_not_enabled`, `keys_disabled`,
  `org_not_active`: contact Lucen support. `feature_not_available`: the
  feature (Sync now, sync times) is not open to this organization yet; tell
  the person, do not retry.
- 404 `not_found`: no such id in this organization.
- 422 `invalid_request`: `params.errors` lists `{field, message}`.
- 422 `oauth_requires_browser`: `create_connection` only takes connectors
  whose `auth_method` is `paste`; a person signs in once in the portal, then
  the key can `list_connection_accounts` and `select_connection_accounts`.
- 429 `rate_limited`: wait `Retry-After` seconds. `params.scope` says which limit: `key` (60 calls per minute per key), `org` (300 per minute for all keys of the organization), `heavy` (20 per minute per organization for the operations that read the warehouse, marked `x-warehouse-read`: renders, saved question runs, e-commerce and Finance, brand pacing and performance, metric alerts; cache their answers and space them out) or `heavy_daily` (2,000 per UTC day per organization for the same operations: `Retry-After` runs until 00:00 UTC, so stop calling them and tell the person instead of waiting). `GET /v1/me` `limits` has the values. With `params.refused_code` the key itself is refused (revoked, expired, turned off): fix the key, do not retry.
- 409 `plan_limit_reached`: the plan's limit is reached (`params.limit`,
  `params.used`); tell the person. `idempotency_key_in_progress`: the first
  request with that key is still running; retry after `Retry-After`.
- 422 `idempotency_key_reused`: the key was used for a different change; use a
  new key.
- 500 `internal_error`, 503 `service_unavailable`: retry later.

Fields described as "New values can appear" may hold values you have not
seen: handle them, do not fail.
