# The Digital Bridge: design

*Status: approved by the owner, 2026-12-08. Named by the owner: **The Digital Bridge** (repo `digital-bridge`, Python package `digital_bridge`). This doc lives in ops-bridge-mcp for now and moves into the new repo once that repo exists.*

## 1. Intent

A new repo, next to `ops-bridge-mcp`, that connects the systems where incidents are raised (ServiceNow first) to specialist modules that can investigate them. The bridge pulls an incident, sends it to the right module, and writes what the module found back onto the ticket. `ops-bridge-mcp` is the first module.

**Why it exists.** It is a portfolio piece for recruiters (Forward Deployed Engineer roles) and a side project the owner will keep extending. It should show integrating with a real enterprise system, composing MCP servers, and acting safely on production tickets, and it should demo well in a few minutes.

**What it is not.** It is a bridge, not another ServiceNow. ServiceNow stays the system of record for incidents, assignment, SLAs and lifecycle.

## 2. Goals, non-goals, anti-goals

**Goals (v1)**
- Pull new and updated incidents from ServiceNow through the Table API.
- Route each incident to a module with simple, readable rules.
- Call modules over MCP (each module is its own MCP server process). `ops-bridge-mcp` runs **unchanged**.
- Write the module's findings back to the ServiceNow incident as a work note, exactly once.
- Expose the bridge itself as an MCP server ("gateway"), so an AI assistant such as Claude Desktop can work across ServiceNow and every module under one permission model.
- A web console to watch incidents flow through, see module health, approve sensitive actions, and break things on purpose.
- Run the whole demo and CI offline against a mock ServiceNow. A real ServiceNow developer instance is optional.

**Non-goals (v1)**
- A second incident source (Jira Service Management, PagerDuty). The adapter interface allows for it; it is built later.
- The bridge calling an LLM itself. The AI comes in through the gateway (the assistant is the MCP client). An optional agent mode is a later phase.
- Inbound webhooks from ServiceNow. Polling only in v1 (see constraints).
- Extracting shared code (retries, circuit breaker, outbox) into a package both repos import.

**Anti-goals: failure even if it technically works**
- The bridge grows its own incident lifecycle, assignment or SLA logic, and becomes a second system of record.
- The bridge changes a ServiceNow incident's state, priority or assignment without a human approving it.
- The same work note is posted twice because of a retry, a restart or an outage.
- The demo needs a cloud account, an API key or internet access to run.
- Any credential or signing secret has a default value in code.

## 3. Constraints

- **Stack:** Python 3.11+, the MCP Python SDK, FastAPI, httpx, Pydantic, SQLite, pytest, and vanilla JS/CSS for the console. Same stack as ops-bridge, so the two repos read as a pair.
- **Separate repos:** the bridge reaches ops-bridge only through MCP over stdio, launched from config (command, args, env), the way `mcp_config.example.json` launches it today. ops-bridge's package is named `src`, so importing it is ruled out anyway.
- **ServiceNow developer instances** (free, from developer.servicenow.com) hibernate when idle and cannot reach a laptop's localhost. That is why inbound is polling. The owner has to create the instance; the bridge can't do it for them.
- **The ServiceNow Table API has no idempotency key.** De-duplicating write-backs is the bridge's job (see §6.5).
- **Secrets come only from the environment:** `SNOW_INSTANCE_URL`, `SNOW_USERNAME`/`SNOW_PASSWORD` (or `SNOW_CLIENT_ID`/`SNOW_CLIENT_SECRET` for OAuth), `BRIDGE_JWT_SECRET`. No defaults; a missing secret makes the bridge fail closed. This mirrors ops-bridge's `OPS_JWT_SECRET` rule.
- **CI** checks out `ops-bridge-mcp` as a sibling, installs both, seeds ops-bridge's database, and runs the bridge's tests and live drill against the mock ServiceNow.

## 4. Approaches considered

| | Approach | Trade-off | Decision |
|---|---|---|---|
| A | **Bridge talks to modules over MCP.** Each module is its own MCP server; the bridge is an MCP client to them and an MCP server (gateway) to assistants. | Two or more processes. Resilience code is copied rather than shared. In return, modules stay independent, any MCP server can become a module, and composing MCP servers is the thing recruiters should see. | **Chosen by the owner.** |
| B | Bridge imports ops-bridge as a Python library. | One process and direct reuse, but ops-bridge would need its `src` package renamed and a stable API, and the repos would be tightly coupled. | Rejected. |
| C | One repo containing both. | Simplest to build, but the owner wants the repos kept separate. | Rejected. |

## 5. Architecture

```text
            ServiceNow (developer instance)  or  mock_servicenow (offline)
                     ^  GET incidents                 |  PATCH work_notes
                     |  (poll every N s)              v
+--------------------+--------------------------------------------------+
|                         digital-bridge                                |
|                                                                       |
|  sources/servicenow.py ──> sync worker ──> store (SQLite bridge.db)   |
|        (IncidentSource)          │                                    |
|                                  v                                    |
|                         router (routes.yaml)                          |
|                                  │                                    |
|                                  v                                    |
|        modules/registry.py ── MCP client sessions (stdio) ────────────┼──> ops-bridge-mcp
|                                  │                                    |       (unchanged)
|                                  v                                    |
|        write-back (formatter + de-duplication ledger + outbox)        |
|                                                                       |
|  gateway/server.py  (MCP server for Claude Desktop etc.)              |
|  console/  (FastAPI + vanilla JS)        audit.jsonl  (stderr + file) |
|  resilience.py (timeouts, backoff, circuit breaker per upstream)      |
+-----------------------------------------------------------------------+
```

**Pipeline for one incident:** `new` → `routed` (or `unrouted`) → `triaging` → `triaged` → `noted`. Any step can end in `failed`; a write-back waiting in the outbox is `queued`. An incident runs through the pipeline once. Later updates in ServiceNow refresh the stored snapshot but don't start another triage; only a manual re-run (from the console or the gateway) does.

**Two entry points, one store.** Claude Desktop launches the gateway as its own stdio process, so the bridge runs as two kinds of process that share `data/bridge.db` (SQLite in WAL mode):
- `python -m digital_bridge serve` runs the sync worker, the pipeline and the console.
- `python -m digital_bridge.gateway` runs the MCP server for assistants.

Each process opens its own module sessions. The write-back ledger's key is `UNIQUE`, and approvals and runs go to the shared tables, so the two processes can't post the same note twice and they see each other's work.

**First sync:** with no stored cursor, the worker starts from now minus a configurable lookback (default 7 days) rather than the whole incident table.

## 6. Components

### 6.1 Incident source adapter
An `IncidentSource` protocol: `list_changed_since(cursor) -> (incidents, next_cursor)`, `get(external_id)`, `add_work_note(sys_id, text)`, `list_work_notes(sys_id)`, `update_fields(sys_id, fields)`.

The ServiceNow implementation:
- **Read:** `GET /api/now/table/incident` with `sysparm_query=sys_updated_on>{cursor}^ORDERBYsys_updated_on`, `sysparm_limit=50`, `sysparm_fields=` an explicit list, and `sysparm_display_value=false`.
- **Write:** `PATCH /api/now/table/incident/{sys_id}` with `{"work_notes": "..."}`.
- **Read back notes:** `GET /api/now/table/sys_journal_field?element_id={sys_id}&element=work_notes`.
- **Auth:** basic auth or OAuth (password or client-credentials grant), with token refresh on 401, like ops-bridge's `OAuthTokenManager`.

The adapter normalises each record into an `Incident` model: `source`, `sys_id`, `number`, `short_description`, `description`, `priority` (1–5), `state`, `category`, `assignment_group`, `cmdb_ci`, `correlation_id`, `updated_at` (UTC).

### 6.2 Linking a ServiceNow incident to a plant incident
The ServiceNow incident's `correlation_id` holds the ops-bridge incident id (for example `INC-2026-0891`). A seed script creates matching incidents in the mock ServiceNow and, optionally, in a real developer instance, using the incidents ops-bridge seeds.

### 6.3 Router
`routes.yaml`: an ordered list of rules. Each rule matches incident fields (equality, `in`, or regex on `category`, `assignment_group`, `cmdb_ci` or `short_description`) and names a module, a tool, and how to map arguments. The first match wins. No match means `unrouted`: shown in the console, nothing written back.

```yaml
- name: plant-ops
  match: { category: manufacturing }
  module: ops-bridge
  tool: diagnose_and_triage_incident
  args: { incident_id: "{correlation_id}", symptom_query: "{short_description}" }
  require: [correlation_id]        # skipped with a clear reason if missing
```

### 6.4 Module registry and MCP client
`modules.yaml` lists modules: `name`, `command`, `args`, `env`, and `max_role` (the role the module process is started with). At startup the bridge opens one stdio `ClientSession` per module, lists its tools, and tracks health (session alive, last call ok, its own circuit breaker). A module that crashes is restarted with backoff.

**Roles across the boundary:** ops-bridge reads its trusted role from `X_OPERATOR_ROLE` when the process starts, and a per-call `operator_role` can only narrow it. The bridge starts ops-bridge with the module's `max_role` and passes `operator_role` on every call, set to the lower of the caller's role and the module's `max_role`. The automatic pipeline always calls as `field_viewer`, which is read-only, so it can triage but can never mutate anything in the plant.

### 6.5 Write-back, exactly once
- **Formatting:** the module result becomes a ServiceNow work note. It includes a short summary, any sensors outside their limits, SOP citations with section and line numbers, any degraded-source warning, the module and tool used, and the trace id. It ends with a marker line `[digital-bridge:<key8>]`.
- **Key:** `sha256(f"{sys_id}:{module}:{tool}:{run_no}")`. `run_no` starts at 1 and goes up only when a person asks for a re-run.
- **De-duplication:** before posting, the bridge checks its local ledger. If the ledger has no record of the key (for example after a crash between the PATCH and the ledger write), it reads the incident's work notes back and looks for the marker. It posts only if neither has it.
- **Outbox:** while ServiceNow's circuit breaker is open, write-backs go into a persistent SQLite outbox. They are replayed after recovery with the same de-duplication. After N attempts an item is moved to a dead-letter list.

### 6.6 Gateway MCP server
This is the bridge's own MCP server, run over stdio and pointed at by Claude Desktop.

- **Tools:** `list_incidents(filter)`, `get_incident(number)`, `triage_incident(number)` (runs routing now and returns the result without writing), `add_work_note(number, text)`, `request_state_change(number, state, reason)` (creates an approval and changes nothing yet), `list_modules()`.
- **Pass-through:** module tools are exposed as `{module}__{tool}` (for example `ops_bridge__search_runbooks`). Bridge permissions are checked first, then the call goes through with the narrowed `operator_role`.
- **Resources:** `bridge://incidents/open`, `bridge://modules`, `bridge://audit/recent`.
- **Roles:** the trusted role comes from a signed JWT or env; a per-call role can only narrow it.

| Role | Read incidents and triage | Read-only module tools | `add_work_note` | Mutating module tools | `request_state_change` | Approve in console |
|---|:-:|:-:|:-:|:-:|:-:|:-:|
| `viewer` | ✓ | ✓ | | | | |
| `responder` | ✓ | ✓ | ✓ | ✓ (within the module's max role) | ✓ | |
| `commander` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |

### 6.7 Approvals
v1 has one kind of approval: a ServiceNow state change. It is created by `request_state_change` (from the gateway or the console), shown in the console queue, and applied by a `commander`. It is audited both when requested and when decided. Nothing changes state automatically.

### 6.8 Console
FastAPI with vanilla JS and no CDN assets, bound to 127.0.0.1, in the same visual language as the Ops Console. It shows:
- an incident feed with pipeline status and the route taken
- the incident detail, with the work note as posted
- module health, the outbox and dead-letter counts
- the approval queue and a live audit log
- a role switcher (a demo control, as in ops-bridge)
- chaos buttons for the mock ServiceNow

### 6.9 Mock ServiceNow
A FastAPI app that implements only what the bridge uses:
- `GET`/`PATCH /api/now/table/incident`
- `GET /api/now/table/sys_journal_field`
- the `sysparm_query` subset the adapter sends (`sys_updated_on>`, `active=true`, `ORDERBY`)
- basic auth and an OAuth token endpoint

It also has an `/admin/chaos` endpoint (429, 503, latency, forced 401, hard down), modelled on `mock_itsm_api`. Its responses use ServiceNow's real shapes (a `{"result": ...}` envelope, string-typed fields, `sys_id`), so switching to a real instance changes only the URL and credentials.

### 6.10 Storage and audit
`data/bridge.db` (SQLite) holds these tables: `incidents` (latest normalised snapshot), `sync_cursor`, `runs` (incident, module, tool, status, result_json, trace_id, timings), `writeback_ledger`, `outbox`, and `approvals`. Audit records are JSON lines written to stderr and to `data/audit.jsonl`, never to stdout, because stdout carries the MCP stdio transport.

### 6.11 How ops-bridge's own ticketing tools fit
ops-bridge already creates work orders and line-stoppage escalations in its mock ticketing system. In the combined story, that system is the **plant's maintenance system** (SAP PM-style work orders), and ServiceNow is the **corporate incident desk**. Both are legitimate. v1 leaves ops-bridge's tools exactly as they are. The gateway exposes them as module tools under the role rules above.

## 7. Testing

- **Unit:** incident normalisation and query building, router matching and argument mapping, the role ceiling and narrowing, the de-duplication ledger plus marker check, outbox replay and dead-lettering, circuit breaker per upstream.
- **Integration:** mock ServiceNow plus a real ops-bridge subprocess. Sync, route, triage, and check that exactly one note is posted.
- **Live drill** (`scripts/verify_live_stack.py`, like ops-bridge's):
  1. Seed the mock.
  2. Sync, and check notes were posted.
  3. Restart the bridge and re-sync, and check there are no duplicate notes.
  4. Make the mock fail hard, then raise a new incident, and check the note is queued.
  5. Recover, and check it is replayed exactly once.
  6. Call a gateway tool as `viewer` that needs `responder`, and check it is denied.
- **CI:** GitHub Actions on Python 3.11 and 3.12. ops-bridge is checked out as a sibling.

## 8. Phases

1. **Source and sync:** the mock ServiceNow, the adapter, the sync worker, the store, and a console incident feed. *Done when* seeded mock incidents show up in the console and re-syncs are incremental.
2. **Modules and write-back:** the registry and MCP client, the router, ops-bridge triage, work-note write-back with de-duplication, and the outbox. *Done when* the live drill's write-back and outage steps pass.
3. **Gateway and approvals:** the gateway MCP server, roles, pass-through module tools, and the approval queue. *Done when* Claude Desktop can triage an incident and request a state change, and a `commander` can approve it in the console.
4. **Real ServiceNow and the pitch:** a seed script for a real developer instance, a recruiter-facing README in the same style as ops-bridge's, a screenshot or GIF, and CI badges.

**Later:** a second source (Jira Service Management or PagerDuty), an optional agent mode where the bridge calls Claude to write the work note, inbound webhooks, and extracting a shared resilience package.

## 9. Decided by the owner
- The audience is recruiters, and it is also an ongoing side project.
- It is a separate repo beside ops-bridge-mcp.
- It is a bridge, not a ServiceNow replacement.
- Approach A: modules are reached over MCP.
- The name: The Digital Bridge.

## 10. Calls made by Claude (open to change)
- The repo slug `digital-bridge` and package name `digital_bridge`, derived from the owner's name "The Digital Bridge".
- Polling instead of webhooks in v1, because a developer instance can't reach localhost.
- The gateway MCP server is in v1, because it is where the AI acts; the bridge calling an LLM itself is deferred.
- ServiceNow writes in v1 are limited to work notes, plus state changes only through approval.
- The `correlation_id` links a ServiceNow incident to a plant incident.
- The automatic pipeline calls modules as the read-only `field_viewer` role.
- ops-bridge's ticketing tools are reframed as the plant maintenance system, unchanged.
- Resilience code is copied from ops-bridge rather than shared in v1.
- Each incident is triaged once. Updates don't re-trigger triage; only a manual re-run does.
- The worker and console run in one process and the gateway in another, sharing one SQLite store. The first sync looks back 7 days.

## 11. Left to the builder
- The default poll interval (around 30 s) and page size.
- The YAML library, and the exact work-note wording and layout.
- The console layout within the existing Ops Console style.
- The module-restart backoff values and the dead-letter attempt limit.
- The exact role names, if clearer ones fit the IT setting.
