# baton-mcp

Open-source MCP server exposing Baton answers to an owner's agent. It is a
**thin client of the Baton HTTP API** — it never reads the database and imports
nothing from `baton-console` — the same as any customer integration.

Ships the initial four metrics tools (one per catalog answer-type), ported from
the console's metrics MCP adapter; the tool surface is identical, the data
plane is the public `/v0/metrics` JSON API.

- **Transport:** MCP over Streamable HTTP (remote-first; no local transports).
- **Auth:** the workspace credential travels in the transport headers —
  `Authorization: Bearer <workspace API key>` + `X-Baton-Tenant-Id` — never in
  the tool schema. The token is passed through to the Baton API untouched.

## Tools

| Tool | Facets |
| --- | --- |
| `top_friction_by_tool` | `vendor_id`, `window_days?`, `signal_type?` |
| `top_gaps_clustered` | `vendor_id`, `window_days?` |
| `failure_modes_for_tool` | `vendor_id`, `tool_name`, `window_days?` |
| `demand_intents` | `vendor_id`, `window_days?` |
| `list_issues` | `server`. The server's issues, most sessions first, each with whether its best fix is settings or code |
| `get_experiment` | `experiment_id`, `server`. An Autopilot experiment's state, verdict, ranked issues or fix result |
| `get_issue` | `issue`, `server`. Any issue kind (error, empty, huge, wrong answer): example calls with reply, goal and Baton's read, the tool as served, the fix in force, and fixes ranked best first |
| `get_readiness` | `server`. Which SDK the server runs, and whether it can take a settings fix and run a test |
| `get_surface` | `server`. The server's tools and parameters as agents see them now, and the kinds of change a fix can make |
| `propose_fix` | `issue`, `server`, `actions`, `note`. Saves a settings fix on the issue, waiting on its page; one waiting fix per issue |
| `push_fix` | `change_id`, `server`. Pushes a waiting fix to every caller; eval-run servers only, and only when the developer asks |
| `record_code_fix` | `issue`, `server`, `pr_url`, `shipped_at?`. Records the PR that fixes an issue in code; the next good runs after `shipped_at` judge it |
| `start_autopilot` | `vendor_id`, `issue?`. Returns the steps to list or find a server's issues, write the best fix for one, and test it with [baton-eval](https://www.npmjs.com/package/baton-eval) on the developer's machine |

## Configuration

| Env | Default | Meaning |
| --- | --- | --- |
| `BATON_API_BASE_URL` | `https://baton.goodtiming.ai` | Baton API origin |
| `BATON_MCP_HOST` / `BATON_MCP_PORT` | `0.0.0.0` / `PORT`, else `8000` | Listen address. The image sets `PORT=8080` and runs stateless (`FASTMCP_STATELESS_HTTP=true`) for Cloud Run |
| `BATON_DSN` | unset | Where baton-mcp sends its own telemetry and reads its capture settings. Unset, events go to stdout |
| `BATON_MCP_LABELS` | unset | Capture-settings labels per caller workspace (`X-Baton-Tenant-Id`), as `ten_a:internal,ten_b:beta` |

## Running

```sh
make install
uv run baton-mcp   # serves MCP on http://0.0.0.0:8000/mcp/
```

Two HTTP surfaces on one port:

- `/mcp` — the MCP Streamable HTTP endpoint (the path is fastmcp's default,
  not defined in this repo).
- `/health` — liveness probe: `{"status": "ok", "version": ...}`. It does
  **not** ping the Baton API, on purpose: a probe that fans out an upstream
  call per poll turns a console blip into this service flapping too.

Point a client at it:


```sh
claude mcp add --transport http baton https://mcp.goodtiming.ai/mcp \
  --header "Authorization: Bearer $BATON_API_KEY" \
  --header "X-Baton-Tenant-Id: $BATON_TENANT_ID"
```

## Development

Needs [uv](https://docs.astral.sh/uv/) — it builds the venv from the committed
`uv.lock` and supplies the interpreter, so a system Python is not a prerequisite.

```sh
make install    # installs in .venv, from uv.lock
make test       # pytest
make ci         # lint + format-check + typecheck + test + spec freshness
make dev        # local dev: serve on :8010, MCP tools call local baton-console
make live-dev   # dev with live prod data, MCP tools call prod API
```

After changing a dependency, run `uv lock` here and commit the lock.

## License

Apache-2.0 — see [LICENSE](LICENSE).
