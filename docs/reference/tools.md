# Tools reference

This page lists the tools the Incident Triage MCP server exposes. The definitions come from `tools-schema.json`.

## `get_active_incidents`

Retrieves currently open production incidents. Use this tool first when you ask about outages, latency spikes, or service health. Don't use it to query historical incidents closed more than 24 hours ago.

### Parameters

<!-- TODO(eng-review): `tools-schema.json` in v0.5.0 is not valid JSON (missing comma after `timeout_ms`, trailing comma after `severity`). Will clients fail to load the schema? Also, what does the server do when the timeout elapses (error code or message)? -->
| Name | Type | Required | Allowed values | Description |
|------|------|----------|----------------|-------------|
| `timeout_ms` | integer | No | — | Query timeout in milliseconds. Defaults to `5000`. |
| `service` | string | No | — | Exact microservice identifier, for example `auth-api` or `payment-worker`. Omit it to return all services. |
| `severity` | string | No | `P1`, `P2`, `P3` | Filters by severity level. Defaults to returning P1 and P2 only. |

<!-- TODO(eng-review): v0.4.0 removed the `limit` parameter (integer, default 10, range 1-50). Is the number of returned incidents now unbounded, or capped server-side? Is this a breaking change for clients that send `limit`? -->
The tool has no parameter to cap the number of returned incidents.

### Error handling

If the service name returns a 404, call `list_services` to retrieve valid service slugs instead of guessing.

<!-- TODO(eng-review): `list_services` is referenced in `errorGuidance` but isn't defined in `tools-schema.json`. Does this tool exist? -->
