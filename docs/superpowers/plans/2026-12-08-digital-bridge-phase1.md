# The Digital Bridge, Phase 1 (Source and Sync) Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Create the `digital-bridge` repo. It should pull incidents from ServiceNow (a mock one, offline) into a local SQLite store, incrementally and with retries and a circuit breaker, and show them in a local console feed.

**Architecture:** A `ServiceNowSource` adapter calls the ServiceNow Table API, and a `SyncWorker` polls it from a stored cursor and upserts normalised `Incident`s into `BridgeStore` (SQLite, WAL mode). A FastAPI console reads the store. A FastAPI `mock_servicenow` app imitates the slice of the Table API the adapter uses, so tests, CI and the demo need no ServiceNow account. No MCP yet; that arrives in phase 2.

**Tech Stack:** Python 3.11+, FastAPI, uvicorn, httpx, Pydantic v2, SQLite (stdlib), pytest + pytest-asyncio, vanilla JS/CSS.

**Spec:** `docs/superpowers/specs/2026-12-08-digital-bridge-design.md`. It is in ops-bridge-mcp now; Task 1 copies it into the new repo.

## Global Constraints

- Repo at `/Users/ddalal/Desktop/projects/digital-bridge`, repo slug `digital-bridge`, Python package `digital_bridge`, display name "The Digital Bridge".
- `requires-python = ">=3.11"`. CI on 3.11 and 3.12.
- Runtime deps limited to `fastapi`, `uvicorn`, `httpx`, `pydantic`. Dev: `pytest`, `pytest-asyncio`. (`mcp` joins in phase 2.)
- Secrets only from env: `SNOW_INSTANCE_URL`, `SNOW_USERNAME`, `SNOW_PASSWORD`. No defaults anywhere in code; missing values fail closed. The embedded demo mock generates random credentials at startup with `secrets.token_urlsafe(16)`.
- ServiceNow datetimes are UTC strings `"%Y-%m-%d %H:%M:%S"`. Everything stored in the bridge is timezone-aware UTC.
- Audit lines are JSON, written to stderr and to `data/audit.jsonl`, never to stdout.
- The console binds `127.0.0.1` only and loads no external fonts, scripts or CDN assets.
- Defaults: poll interval 30 s, first-sync lookback 7 days, page size 50, breaker threshold 3 failures, breaker reset 15.0 s, REST timeout 3.0 s.

## Review Focus

1. **Many incidents share the same `sys_updated_on` second across a page boundary.** None should be skipped. *Task 5: `test_same_second_across_pages_not_skipped`.*
2. **ServiceNow sends `""` for empty fields and omits unset dot-walked references.** The model should map them to `None`, not crash or store `""`. *Task 2: `test_empty_strings_become_none`.*
3. **ServiceNow fails part-way through paging (503 on page 2 after retries).** The cursor must not advance, and the next run must fetch the whole window again. *Task 7: `test_failure_mid_paging_keeps_cursor`.*
4. **The bridge restarts.** The cursor persists, and nothing is re-inserted or double-counted. *Task 7: `test_restart_resumes_from_persisted_cursor`.*
5. **ServiceNow is down while the console is open.** The console still lists stored incidents and reports the breaker as open, rather than returning 500. *Task 8: `test_console_survives_servicenow_down`.*

---

### Task 1: Repo scaffold and settings

**Files:**
- Create: `pyproject.toml`, `.gitignore`, `README.md` (a three-line stub: name, one-sentence purpose, "see docs/"), `digital_bridge/__init__.py`, `digital_bridge/config.py`
- Create: `docs/superpowers/specs/2026-12-08-digital-bridge-design.md` (copied from ops-bridge-mcp), `docs/superpowers/plans/2026-12-08-digital-bridge-phase1.md` (copy of this file)
- Test: `tests/__init__.py`, `tests/test_config.py`

**Interfaces:**
- Produces: `Settings` (frozen dataclass) with fields `snow_instance_url: str`, `snow_username: str`, `snow_password: str`, `db_path: Path = Path("data/bridge.db")`, `audit_path: Path = Path("data/audit.jsonl")`, `poll_interval_seconds: float = 30.0`, `sync_lookback_days: int = 7`, `page_size: int = 50`. Plus `load_settings(env: Mapping[str, str] = os.environ) -> Settings` and `class ConfigError(RuntimeError)`.

- [ ] **Step 1: Create the repo**

```bash
mkdir -p /Users/ddalal/Desktop/projects/digital-bridge && cd /Users/ddalal/Desktop/projects/digital-bridge && git init -b main
```

Copy the spec and this plan into `docs/superpowers/...`. Write `pyproject.toml` (hatchling; packages `digital_bridge`, `mock_servicenow`; pytest `asyncio_mode = "auto"`, `pythonpath = ["."]`). `.gitignore` covers `.venv/`, `__pycache__/`, `data/*.db*`, `data/audit.jsonl`.

- [ ] **Step 2: Write the failing tests**

```python
def test_missing_credentials_fail_closed():
    with pytest.raises(ConfigError, match="SNOW_PASSWORD"):
        load_settings({"SNOW_INSTANCE_URL": "http://x", "SNOW_USERNAME": "u"})

def test_defaults():
    s = load_settings({"SNOW_INSTANCE_URL": "http://x/", "SNOW_USERNAME": "u", "SNOW_PASSWORD": "p"})
    assert s.snow_instance_url == "http://x"          # trailing slash stripped
    assert (s.poll_interval_seconds, s.sync_lookback_days, s.page_size) == (30.0, 7, 50)

def test_overrides_from_env():
    s = load_settings({..., "BRIDGE_POLL_INTERVAL_SECONDS": "5", "BRIDGE_DB_PATH": "/tmp/b.db"})
    assert s.poll_interval_seconds == 5.0 and s.db_path == Path("/tmp/b.db")
```

- [ ] **Step 3: Run `python -m venv .venv && source .venv/bin/activate && pip install -e ".[dev]" && pytest tests/test_config.py`.** Expected: FAIL (import error).
- [ ] **Step 4: Implement `load_settings` in `digital_bridge/config.py`.** The error message names every missing variable. Optional overrides: `BRIDGE_DB_PATH`, `BRIDGE_AUDIT_PATH`, `BRIDGE_POLL_INTERVAL_SECONDS`, `BRIDGE_SYNC_LOOKBACK_DAYS`, `BRIDGE_PAGE_SIZE`.
- [ ] **Step 5: Run `pytest tests/test_config.py`.** Expected: 3 passed.
- [ ] **Step 6: Commit:** `git add -A && git commit -m "chore: scaffold digital-bridge with env-only settings"`

---

### Task 2: Incident model

**Files:**
- Create: `digital_bridge/models.py`
- Test: `tests/test_models.py`

**Interfaces:**
- Produces:
  - `SNOW_DT_FORMAT = "%Y-%m-%d %H:%M:%S"`
  - `parse_snow_datetime(value: str) -> datetime` (aware UTC) and `format_snow_datetime(dt: datetime) -> str` (converts to UTC first)
  - `INCIDENT_STATES: dict[str, str]`, with these values: `{"1": "New", "2": "In Progress", "3": "On Hold", "6": "Resolved", "7": "Closed", "8": "Canceled"}`
  - `SNOW_INCIDENT_FIELDS: tuple[str, ...]`, with these values: `("sys_id", "number", "short_description", "description", "priority", "state", "category", "assignment_group.name", "cmdb_ci.name", "correlation_id", "active", "sys_updated_on")`
  - A Pydantic model `Incident` with fields `source: str`, `sys_id: str`, `number: str`, `short_description: str`, `description: str | None`, `priority: int | None`, `state: str`, `state_label: str`, `category: str | None`, `assignment_group: str | None`, `cmdb_ci: str | None`, `correlation_id: str | None`, `active: bool`, `updated_at: datetime`
  - `Incident.from_servicenow(record: dict[str, str]) -> Incident`, with `source="servicenow"`

Note: routing needs group and CI *names*, so the adapter asks for dot-walked fields `assignment_group.name` and `cmdb_ci.name` while keeping `sysparm_display_value=false`. This is a small refinement of spec §6.1.

- [ ] **Step 1: Write the failing tests**

```python
RECORD = {"sys_id": "a"*32, "number": "INC0010001", "short_description": "AV-RACK-1 blower tripped",
          "description": "", "priority": "1", "state": "2", "category": "manufacturing",
          "assignment_group.name": "Plant Operations", "cmdb_ci.name": "AV-BLOWER-400HZ",
          "correlation_id": "INC-2026-0891", "active": "true", "sys_updated_on": "2026-12-08 09:15:02"}

def test_normalises_servicenow_record():
    i = Incident.from_servicenow(RECORD)
    assert i.priority == 1 and i.state_label == "In Progress" and i.active is True
    assert i.assignment_group == "Plant Operations" and i.correlation_id == "INC-2026-0891"
    assert i.updated_at == datetime(2026, 12, 8, 9, 15, 2, tzinfo=timezone.utc)

def test_empty_strings_become_none():          # Review Focus 2
    r = {**RECORD, "description": "", "correlation_id": "", "priority": ""}
    del r["cmdb_ci.name"]
    i = Incident.from_servicenow(r)
    assert i.description is None and i.correlation_id is None and i.priority is None and i.cmdb_ci is None

def test_unknown_state_keeps_code():
    assert Incident.from_servicenow({**RECORD, "state": "42"}).state_label == "Unknown (42)"

def test_datetime_roundtrip_is_utc():
    cet = datetime(2026, 12, 8, 10, 15, 2, tzinfo=timezone(timedelta(hours=1)))
    assert format_snow_datetime(cet) == "2026-12-08 09:15:02"
```

- [ ] **Step 2: Run `pytest tests/test_models.py`.** Expected: FAIL.
- [ ] **Step 3: Implement `digital_bridge/models.py` with the interfaces above.** `from_servicenow` maps `"" → None` for every optional field.
- [ ] **Step 4: Run `pytest tests/test_models.py`.** Expected: 4 passed.
- [ ] **Step 5: Commit:** `git commit -am "feat: normalised Incident model from ServiceNow records"` (run `git add` on the new files first)

---

### Task 3: Mock ServiceNow

**Files:**
- Create: `mock_servicenow/__init__.py`, `mock_servicenow/server.py`, `mock_servicenow/seed.py`
- Test: `tests/test_mock_servicenow.py`

**Interfaces:**
- Consumes: `SNOW_DT_FORMAT`, `format_snow_datetime` (Task 2)
- Produces:
  - `create_app(username: str, password: str, seed: list[dict] | None = None, clock: Callable[[], datetime] = utcnow) -> FastAPI`. State lives on `app.state.snow`.
  - `DEMO_INCIDENTS: list[dict]` in `seed.py`
  - `__main__`: `python -m mock_servicenow --port 8410` reads `MOCK_SNOW_USERNAME`/`MOCK_SNOW_PASSWORD` from env and fails closed without them.

**Behaviour:**
- **Every route:** requires HTTP basic auth (401 `{"error": {"message": "User Not Authenticated"}}` otherwise). Responses use the envelope `{"result": ...}`, and all values are strings.
- **`GET /api/now/table/incident`:**
  - `sysparm_query`: `^`-separated terms. Supported terms are `sys_updated_on>=<dt>`, `sys_updated_on><dt>`, `active=true` and `ORDERBY<field>` (repeatable). Any other term returns 400.
  - `sysparm_fields`: a comma list, including the dot-walks `assignment_group.name` and `cmdb_ci.name`.
  - `sysparm_limit` (default 10000), `sysparm_offset` (default 0).
- **`GET /api/now/table/incident/{sys_id}`:** 404 when unknown.
- **`POST /api/now/table/incident`:** assigns `sys_id` (`uuid4().hex`) and `number` (`INC0010001`, then +1 each time), and sets `sys_created_on` and `sys_updated_on` from `clock()`. It accepts `assignment_group` / `cmdb_ci` as names and stores them as `{"sys_id", "name"}` records. Returns 201.
- **`PATCH /api/now/table/incident/{sys_id}`:** updates the given fields and bumps `sys_updated_on` to `clock()`.
- **`POST /admin/chaos`:** body `{"fail_next_429": int, "fail_next_503": int, "latency_ms": int, "hard_down": bool, "reset": bool}`. `hard_down` makes every table route return 503 until reset.
- **`DEMO_INCIDENTS`:** seven incidents.
  - Six mirror ops-bridge's plant incidents: `INC-2026-0891, -0904, -0912, -0915, -0840, -0920`. Each has `correlation_id` set to the plant id, `short_description` taken from ops-bridge's primary summary, `category="manufacturing"`, `assignment_group="Plant Operations"`, `cmdb_ci` set to the component code, and priority `SEV-1→"1"`, `SEV-2→"2"`, `SEV-3→"3"`.
  - One IT incident with no plant link: `"VPN concentrator dropping remote sessions"`, `category="network"`, `assignment_group="Network Operations"`, `priority="3"`, no `correlation_id`.

- [ ] **Step 1: Write the failing tests** (FastAPI `TestClient`, credentials `"t-user"`/`"t-pass"`, and a mutable fake clock)

```python
def test_requires_basic_auth(client_noauth): assert client_noauth.get("/api/now/table/incident").status_code == 401
def test_post_assigns_number_and_sys_id(client):
    r = client.post("/api/now/table/incident", json={"short_description": "x"}).json()["result"]
    assert r["number"] == "INC0010001" and len(r["sys_id"]) == 32
def test_query_filters_orders_pages_and_dotwalks(client, clock):  # 3 incidents at t0,t1,t2
    r = client.get("/api/now/table/incident", params={"sysparm_query": f"sys_updated_on>={T1}^ORDERBYsys_updated_on",
        "sysparm_fields": "number,assignment_group.name", "sysparm_limit": 1, "sysparm_offset": 1}).json()["result"]
    assert r == [{"number": "INC0010003", "assignment_group.name": "Plant Operations"}]
def test_patch_bumps_updated_on(client, clock): ...  # updated value == clock() after patch
def test_unsupported_query_term_is_400(client): assert client.get(..., params={"sysparm_query": "priority=1"}).status_code == 400
def test_chaos_429_then_recovers(client):           # fail_next_429=1 → 429 then 200
def test_hard_down_until_reset(client):              # 503, 503, reset → 200
def test_demo_seed_has_six_plant_and_one_it_incident():
    assert sum(1 for i in DEMO_INCIDENTS if i.get("correlation_id")) == 6 and len(DEMO_INCIDENTS) == 7
```

- [ ] **Step 2: Run `pytest tests/test_mock_servicenow.py`.** Expected: FAIL.
- [ ] **Step 3: Implement `create_app`, `DEMO_INCIDENTS` and `__main__` as specified.** Filtering compares parsed datetimes, not strings.
- [ ] **Step 4: Run `pytest tests/test_mock_servicenow.py`.** Expected: 8 passed.
- [ ] **Step 5: Commit:** `git commit -m "feat: mock ServiceNow Table API with chaos controls and demo seed"`

---

### Task 4: Resilience primitives

**Files:**
- Create: `digital_bridge/resilience.py` (adapted from `ops-bridge-mcp/src/resilience.py`; keep its behaviour, drop what phase 1 doesn't use)
- Test: `tests/test_resilience.py`

**Interfaces:**
- Produces:
  - `class TransientUpstreamError(RuntimeError)`, `class CircuitBreakerOpenError(RuntimeError)` with `retry_after_seconds: float`
  - `class CircuitBreaker(name: str, failure_threshold: int = 3, reset_timeout_seconds: float = 15.0, clock: Callable[[], float] = time.monotonic)`, with property `state -> Literal["CLOSED","OPEN","HALF_OPEN"]`, `async call(fn: Callable[[], Awaitable[T]]) -> T`, and `snapshot() -> dict` (`name`, `state`, `consecutive_failures`, `retry_after_seconds`)
  - `async retry_with_backoff(fn, *, attempts: int = 3, base_delay: float = 0.2, max_delay: float = 2.0, retry_on: tuple[type[BaseException], ...] = (TransientUpstreamError,)) -> T`, using full jitter

Only exceptions that are `TransientUpstreamError`, `httpx.TimeoutException` or `httpx.TransportError` count as breaker failures. Any other exception propagates without counting.

- [ ] **Step 1: Write the failing tests:** `test_opens_after_three_failures`, `test_half_open_after_reset_timeout_then_closes_on_success` (fake clock), `test_half_open_failure_reopens`, `test_non_transient_errors_do_not_count` (raise `ValueError` 5 times, then `state == "CLOSED"`), `test_retry_succeeds_on_third_attempt`, and `test_retry_gives_up_and_reraises` (monkeypatch `asyncio.sleep` to no-op).
- [ ] **Step 2: Run `pytest tests/test_resilience.py`.** Expected: FAIL.
- [ ] **Step 3: Implement `digital_bridge/resilience.py`.**
- [ ] **Step 4: Run `pytest tests/test_resilience.py`.** Expected: 6 passed.
- [ ] **Step 5: Commit:** `git commit -m "feat: circuit breaker and jittered retry"`

---

### Task 5: ServiceNow source adapter

**Files:**
- Create: `digital_bridge/sources/__init__.py`, `digital_bridge/sources/base.py`, `digital_bridge/sources/servicenow.py`
- Test: `tests/test_servicenow_source.py`

**Interfaces:**
- Consumes: `Incident`, `SNOW_INCIDENT_FIELDS`, `format_snow_datetime` (Task 2); `CircuitBreaker`, `retry_with_backoff`, `TransientUpstreamError`, `CircuitBreakerOpenError` (Task 4); `create_app`, `DEMO_INCIDENTS` (Task 3, tests only)
- Produces:
  - `base.py`: a `@dataclass SyncPage(incidents: list[Incident], next_cursor: datetime | None)` (when nothing came back, `next_cursor` is `None`).
  - `base.py`: a `Protocol IncidentSource` with `name: str`, `async list_changed_since(cursor: datetime) -> SyncPage`, `async get(number: str) -> Incident | None`, and `breaker_snapshot() -> dict`.
  - `servicenow.py`: `class ServiceNowAuthError(RuntimeError)`.
  - `servicenow.py`: `class ServiceNowSource(base_url: str, username: str, password: str, *, page_size: int = 50, timeout_seconds: float = 3.0, retry_base_delay: float = 0.2, client: httpx.AsyncClient | None = None, breaker: CircuitBreaker | None = None)` (tests pass `retry_base_delay=0`), implementing `IncidentSource` with `name = "servicenow"`. It also has `async create(fields: dict[str, str]) -> Incident` (used by demo tooling and tests) and `async aclose()`.

**Query (exact):**
- `sysparm_query = f"sys_updated_on>={format_snow_datetime(cursor)}^ORDERBYsys_updated_on^ORDERBYsys_id"`
- `sysparm_fields = ",".join(SNOW_INCIDENT_FIELDS)`
- `sysparm_display_value=false`, `sysparm_exclude_reference_link=true`, `sysparm_limit=page_size`, `sysparm_offset` advancing by `page_size` until a page comes back shorter than `page_size`.

The cursor uses `>=`, so the boundary second is fetched again on the next run. That's safe because the store's upsert is idempotent, and it's what makes Review Focus 1 hold. `next_cursor` is the maximum `updated_at` seen.

**Errors:**
- 429, 5xx, timeouts and transport errors: raise `TransientUpstreamError`, retried by `retry_with_backoff`, all inside `breaker.call`.
- 401/403: raise `ServiceNowAuthError`. Not retried, and not counted by the breaker.
- Any other 4xx: raise `httpx.HTTPStatusError`.

- [ ] **Step 1: Write the failing tests.** The source runs against `create_app(...)` through `httpx.AsyncClient(transport=httpx.ASGITransport(app), base_url="http://snow")`.

```python
async def test_pages_through_everything():            # 120 incidents, page_size=50
    page = await src.list_changed_since(T0)
    assert len(page.incidents) == 120 and len({i.sys_id for i in page.incidents}) == 120
    assert page.next_cursor == max(i.updated_at for i in page.incidents)

async def test_same_second_across_pages_not_skipped():  # Review Focus 1: 75 incidents, identical sys_updated_on, page_size=50
    assert len((await src.list_changed_since(T0)).incidents) == 75

async def test_cursor_filters_older(): ...              # incidents at T0 and T2; cursor T1 → only the T2 one
async def test_retries_through_two_429s(): ...          # chaos fail_next_429=2 → succeeds
async def test_hard_down_opens_breaker():
    for _ in range(3): with pytest.raises(TransientUpstreamError): await src.list_changed_since(T0)
    with pytest.raises(CircuitBreakerOpenError): await src.list_changed_since(T0)
async def test_bad_password_is_auth_error_and_breaker_stays_closed(): ...
async def test_get_by_number_and_missing_returns_none(): ...
```

- [ ] **Step 2: Run `pytest tests/test_servicenow_source.py`.** Expected: FAIL.
- [ ] **Step 3: Implement `base.py` and `servicenow.py` as specified.**
- [ ] **Step 4: Run `pytest tests/test_servicenow_source.py`.** Expected: 7 passed.
- [ ] **Step 5: Commit:** `git commit -m "feat: ServiceNow incident source with paging, retries and breaker"`

---

### Task 6: Bridge store

**Files:**
- Create: `digital_bridge/store.py`
- Test: `tests/test_store.py`

**Interfaces:**
- Consumes: `Incident` (Task 2)
- Produces:
  - `@dataclass UpsertResult(inserted: int, updated: int, unchanged: int)`
  - `class BridgeStore(db_path: Path)`. It creates the parent directory, opens with `PRAGMA journal_mode=WAL`, and creates tables idempotently. Methods:
    - `upsert_incidents(incidents: list[Incident]) -> UpsertResult`, which runs in one transaction
    - `get_cursor(source: str) -> datetime | None`
    - `set_cursor(source: str, cursor: datetime) -> None`
    - `list_incidents(limit: int = 100) -> list[StoredIncident]`, newest `updated_at` first
    - `get_incident(number: str) -> StoredIncident | None`
  - `class StoredIncident(Incident)`, which adds `pipeline_status: str`, `first_seen_at: datetime` and `last_synced_at: datetime`

**Schema:**
- `incidents(sys_id TEXT PRIMARY KEY, source TEXT NOT NULL, number TEXT NOT NULL, data_json TEXT NOT NULL, updated_at TEXT NOT NULL, pipeline_status TEXT NOT NULL DEFAULT 'new', first_seen_at TEXT NOT NULL, last_synced_at TEXT NOT NULL)`, plus `INDEX(number)`
- `sync_cursor(source TEXT PRIMARY KEY, cursor_utc TEXT NOT NULL)`

Datetimes are stored as ISO-8601 UTC. An upsert where the incoming `updated_at` equals the stored one counts as `unchanged`, touches only `last_synced_at`, and never changes `pipeline_status`. `pipeline_status` is created now and written by phase 2.

- [ ] **Step 1: Write the failing tests:**
  - `test_insert_then_unchanged_then_updated` (expect `UpsertResult(2,0,0)`, then `(0,0,2)`, then `(0,1,1)`)
  - `test_update_keeps_pipeline_status_and_first_seen`
  - `test_cursor_roundtrip_is_aware_utc`
  - `test_list_newest_first_and_get_by_number`
  - `test_wal_mode_enabled` (`PRAGMA journal_mode` returns `wal`)
- [ ] **Step 2: Run `pytest tests/test_store.py`.** Expected: FAIL.
- [ ] **Step 3: Implement `digital_bridge/store.py`.**
- [ ] **Step 4: Run `pytest tests/test_store.py`.** Expected: 5 passed.
- [ ] **Step 5: Commit:** `git commit -m "feat: SQLite bridge store with idempotent incident upsert and cursor"`

---

### Task 7: Audit log and sync worker

**Files:**
- Create: `digital_bridge/audit.py`, `digital_bridge/sync.py`
- Test: `tests/test_sync.py`

**Interfaces:**
- Consumes: `IncidentSource`, `SyncPage` (Task 5); `BridgeStore`, `UpsertResult` (Task 6); `CircuitBreakerOpenError` (Task 4)
- Produces:
  - `audit.py`: `class AuditLog(path: Path)` with `write(event: str, **fields) -> None`. It writes one JSON line containing `ts` (UTC ISO), `event` and the fields, to `sys.stderr` and appended to `path`.
  - `sync.py`: `@dataclass SyncReport(source: str, started_at: datetime, fetched: int, inserted: int, updated: int, unchanged: int, cursor: datetime | None, error: str | None, breaker: dict)`
  - `sync.py`: `class SyncWorker(source: IncidentSource, store: BridgeStore, audit: AuditLog, *, lookback_days: int = 7, clock: Callable[[], datetime] = utcnow)` with:
    - `async run_once() -> SyncReport`
    - `async run_forever(interval_seconds: float, stop: asyncio.Event) -> None`
    - `last_report: SyncReport | None`

**`run_once` rules:**
- The cursor is `store.get_cursor(source.name)`, or `clock() - timedelta(days=lookback_days)` when there is none.
- It upserts only after `list_changed_since` returns successfully, then calls `set_cursor` with `page.next_cursor` (when that isn't `None`).
- Any exception is caught: the report gets `error=f"{type(e).__name__}: {e}"`, nothing is stored, and the cursor is unchanged.
- It audits `sync.completed` or `sync.failed` with the report's counts.
- Calls are serialised with an `asyncio.Lock`, so the console's "Sync now" and the background loop never overlap.
- `run_forever` never raises; it waits `interval_seconds` between runs, or until `stop` is set.

- [ ] **Step 1: Write the failing tests** (real `ServiceNowSource` against the mock app, as in Task 5, and a `tmp_path` store)

```python
async def test_first_sync_uses_lookback():           # incidents at now-2d and now-30d
    r = await worker.run_once(); assert (r.inserted, r.error) == (1, None)
async def test_second_sync_is_incremental():
    await worker.run_once(); r = await worker.run_once()
    assert r.inserted == 0 and r.updated == 0      # only boundary-second rows refetched, counted unchanged
async def test_patched_incident_counts_as_updated(): ...   # PATCH via mock → next run updated == 1
async def test_failure_mid_paging_keeps_cursor():    # Review Focus 3: page_size=2, 5 incidents, hard_down after first page
    before = store.get_cursor("servicenow"); r = await worker.run_once()
    assert r.error and store.get_cursor("servicenow") == before and store.list_incidents() == []
async def test_restart_resumes_from_persisted_cursor():  # Review Focus 4: new SyncWorker + new BridgeStore on same db file
    r = await SyncWorker(src, BridgeStore(db), audit).run_once(); assert r.inserted == 0
async def test_audit_lines_written(tmp_path): ...    # audit.jsonl has sync.completed with inserted count
```

- [ ] **Step 2: Run `pytest tests/test_sync.py`.** Expected: FAIL.
- [ ] **Step 3: Implement `audit.py` and `sync.py`.** For the mid-paging test, the mock needs a hook to flip `hard_down` after N requests. Add `fail_after_requests: int` to the chaos body in `mock_servicenow/server.py`, with its own test in `tests/test_mock_servicenow.py`.
- [ ] **Step 4: Run `pytest`.** Expected: everything passes.
- [ ] **Step 5: Commit:** `git commit -m "feat: incremental sync worker with audit trail"`

---

### Task 8: Console feed and `serve` command

**Files:**
- Create: `digital_bridge/console/__init__.py`, `digital_bridge/console/app.py`, `digital_bridge/console/static/index.html`, `console.css`, `console.js`, `digital_bridge/__main__.py`
- Test: `tests/test_console.py`

**Interfaces:**
- Consumes: `BridgeStore` (Task 6), `SyncWorker`, `SyncReport` (Task 7), `IncidentSource.breaker_snapshot()` (Task 5), `create_app`, `DEMO_INCIDENTS` (Task 3), `load_settings` (Task 1)
- Produces:
  - `create_console_app(store: BridgeStore, worker: SyncWorker, source: IncidentSource, poll_interval_seconds: float) -> FastAPI`
  - CLI: `python -m digital_bridge serve [--host 127.0.0.1] [--port 8400] [--with-mock]`

**Routes:**
- `GET /api/incidents?limit=` returns the stored incidents as JSON.
- `GET /api/status` returns `{"source": name, "breaker": snapshot, "last_sync": last_report or null, "poll_interval_seconds": n}`.
- `POST /api/sync` runs `worker.run_once()` and returns the report.
- `GET /` serves the static feed.

**The page:**
- A status strip: last sync time and counts, the breaker state, and an error banner when `last_sync.error` is set.
- An incident table: number, priority, state label, short description, assignment group, plant link (`correlation_id`), and pipeline status.
- It polls `/api/status` and `/api/incidents` every 5 s, and has a "Sync now" button.
- Light, calm styling in the same visual language as the ops-bridge Ops Console. No external assets.

**`serve`:**
- It runs uvicorn on the console app and starts `worker.run_forever` as a lifespan background task.
- With `--with-mock`, it also starts the mock ServiceNow in-process on port 8410, seeded with `DEMO_INCIDENTS` dated over the last 48 h, using fresh `secrets.token_urlsafe(16)` credentials it then passes to the source. In that case it needs no `SNOW_*` env. Without `--with-mock`, it calls `load_settings()` and exits with code 2 and the `ConfigError` message when settings are missing.
- `--host` other than 127.0.0.1 prints a warning that the console has no authentication.

- [ ] **Step 1: Write the failing tests:**
  - `test_incidents_endpoint_lists_synced`
  - `test_sync_endpoint_runs_worker`
  - `test_status_reports_breaker_and_last_sync`
  - `test_console_survives_servicenow_down` (Review Focus 5: sync once, set the mock to `hard_down`, `POST /api/sync` four times, then `/api/incidents` is still 200 with the rows, and `/api/status` shows `breaker.state == "OPEN"` and `last_sync.error` set)
  - `test_index_has_no_external_assets` (the HTML has no `http://` or `https://` `src`/`href`)
  - `test_serve_without_env_exits_2` (`subprocess` runs `python -m digital_bridge serve` with `SNOW_*` removed from env, then `returncode == 2` and `"SNOW_INSTANCE_URL"` is in stderr)
- [ ] **Step 2: Run `pytest tests/test_console.py`.** Expected: FAIL.
- [ ] **Step 3: Implement the console app, the static files and `__main__.py`.**
- [ ] **Step 4: Run `pytest`.** Expected: all pass. Then smoke-test: `python -m digital_bridge serve --with-mock`, open http://127.0.0.1:8400, and confirm 7 incidents appear within one poll.
- [ ] **Step 5: Commit:** `git commit -m "feat: console incident feed and serve command with embedded mock"`

---

### Task 9: Live drill, CI and phase-1 README

**Files:**
- Create: `scripts/verify_live_stack.py`, `.github/workflows/ci.yml`, `CLAUDE.md`
- Modify: `README.md`

**Interfaces:**
- Consumes: everything above, through real processes and HTTP

**`verify_live_stack.py`:**
1. Pick a free port and generate random mock credentials.
2. Start `python -m mock_servicenow --port <p>` as a subprocess, with `MOCK_SNOW_USERNAME`/`MOCK_SNOW_PASSWORD` in its env.
3. Seed it through `ServiceNowSource.create` with `DEMO_INCIDENTS`.
4. Run a `SyncWorker` (temporary db) and assert 7 inserted.
5. Run again and assert 0 inserted.
6. PATCH one incident and assert 1 updated.
7. Set `hard_down` and run 4 times; assert the breaker is `OPEN` and the cursor is unchanged.
8. `reset`, wait for the breaker's `retry_after_seconds`, run, and assert recovery with no error.
9. Print one `PASS`/`FAIL` line per step. Exit non-zero on any failure, and always kill the subprocess.

The breaker reset is 15 s; the drill may build its source with `CircuitBreaker(reset_timeout_seconds=1.0)` to stay fast.

**CI:** on push and PR, Python 3.11 and 3.12: `pip install -e ".[dev]"`, then `pytest`, then `python scripts/verify_live_stack.py`.

**`CLAUDE.md`:** install with `python -m pip install -e ".[dev]"`; run `pytest`, then `python scripts/verify_live_stack.py`; never add default or hard-coded ServiceNow credentials or signing secrets, `SNOW_*` come from the environment only.

**README:** what The Digital Bridge is (two sentences from spec §1), how to run `serve --with-mock`, how to run the tests and the drill, and "Phase 1 of 4", with the phase list from spec §8. The full recruiter-facing README is phase 4.

- [ ] **Step 1: Write `scripts/verify_live_stack.py`, then run `python scripts/verify_live_stack.py`.** Expected: 6 `PASS` lines, exit 0. If any step fails, fix the code under test, not the drill.
- [ ] **Step 2: Write `ci.yml`, `CLAUDE.md` and the README.**
- [ ] **Step 3: Run `pytest && python scripts/verify_live_stack.py`.** Expected: all green.
- [ ] **Step 4: Commit:** `git commit -m "chore: live sync drill, CI and phase-1 README"`

---

## Phase 1 done when

- `python -m digital_bridge serve --with-mock` shows the 7 demo incidents in the console.
- A second sync inserts nothing.
- A PATCHed incident shows as updated.
- `pytest` and `scripts/verify_live_stack.py` pass locally and in CI.
