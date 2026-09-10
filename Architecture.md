# Architecture

This page is for contributors and anyone who wants to understand what
happens under the hood. See [Development](Development) for the actual repo
layout and build commands.

## Authentication

Pi-hole v6+ doesn't use a static API key. Instead:

1. `POST /api/auth` with `{"password": "..."}` returns a short-lived session:
   `{"session": {"sid": "...", "csrf": "...", "validity": 300, "valid": true}}`.
2. Every subsequent call sends the `sid` back as an `X-FTL-SID` header.
3. `DELETE /api/auth` logs the session out.

Sessions are capped concurrently on the Pi-hole side and expire on
inactivity, so this TA logs in, does its work, and logs out — it never holds
a session open between scheduled runs. This is implemented in
`pihole_client.py`'s `PiholeClient`, which supports use as a context
manager (`with PiholeClient(...) as client:`) to guarantee logout even if an
exception occurs mid-run.

`PiholeClient.get()` also handles:
- **429 (rate limited):** honors `Retry-After` if present, otherwise
  exponential backoff, up to 5 attempts.
- **401 mid-session:** assumes the session expired, re-authenticates once,
  and retries the call — this only happens once per call to avoid infinite
  loops.
- Transient network errors: retried with exponential backoff.

## The three modular inputs

Each input is a standard Splunk modular input (`splunklib.modularinput`)
with its own helper module (`pihole_*_helper.py`) implementing
`stream_events()`. All three:

1. Read the selected account's credentials via `pihole_common.get_account()`
   (decrypts via `solnlib.conf_manager`, using the standard
   `__REST_CREDENTIAL__#ta_pihole#configs/conf-ta_pihole_account` realm).
2. Read proxy settings via `pihole_common.get_proxy_settings()`.
3. Open a `PiholeClient` context, make the relevant API call(s).
4. Filter the result by the input's field/metric selection.
5. Write events/metrics via `EventWriter`.

### Stats Summary (metrics)

Single call to `/api/stats/summary` per run. The response is flattened with
`pihole_common.flatten()`, and one metric event is written per selected
**numeric** field, as
`{"metric_name": "pihole.<field>", "value": <n>, "account": "<name>"}`.

These land in a metrics index via Splunk's **log-to-metrics** feature:
`props.conf` sets `INDEXED_EXTRACTIONS = json` (so `metric_name`, `value`,
and `account` are extracted at index time) plus
`METRIC-SCHEMA-TRANSFORMS = metric-schema:pihole_stats_metrics`, which
(in `transforms.conf`) declares `METRIC-SCHEMA-MEASURES = value` — telling
Splunk which field is the numeric measure; every other extracted field
(`account`) becomes a dimension automatically.

### Query Log (events, incremental)

The more complex of the three:

- **Checkpointing:** `solnlib.modular_input.checkpointer.KVStoreCheckpointer`,
  collection `ta_pihole_checkpoints`, keyed by the input's normalized name.
  Stores the newest query timestamp seen.
- **Time window:** `from = last_checkpoint - 5s` (5-second overlap to avoid
  boundary gaps), `until = now`. First run on a new input looks back 900
  seconds since there's no checkpoint yet.
- **Pagination:** Pi-hole's `/api/queries` supports `length` (page size,
  fixed at 100 here) and a `cursor` for subsequent pages. The loop continues
  until a page returns no cursor or an unchanged cursor, capped at 500 pages
  per run as a safety limit.
- **Field handling:** each raw query record is flattened
  (`pihole_common.flatten()`), the timestamp is extracted for `_time`
  *before* field filtering runs (so deselecting `time` from the Fields list
  only removes it from the event body, not from `_time`), and `id` is force-
  included regardless of selection.
- The checkpoint only advances after the run completes successfully.

### Top Domains/Clients (events, snapshot)

Two independent calls (`/api/stats/top_domains`, `/api/stats/top_clients`),
gated by the input's Collections selection. Each raw row is flattened as-is
(no manual renaming — see [Live Field Discovery](Live-Field-Discovery) for
why that matters), then `rank`, `total_queries`, and `account` are added as
synthesized fields before the Fields selection filter runs (those three are
always kept). A warning is logged whenever a requested list returns zero
rows.

## The live field-discovery REST endpoint

`ta_pihole_rh_field_options.py` is registered in `globalConfig.json` via
`options.restHandlers` (`handlerType: EAI`, action `list`), which causes
`ucc-gen build` to generate the matching `restmap.conf`/`web.conf` stanzas
automatically — no hand-maintained `restmap.conf` required.

Unlike the account/settings/input REST handlers in this TA (which go through
splunktaucclib's `AdminExternalHandler`, built on top of a conf-file-backed
schema), this endpoint is a **raw `splunk.admin.MConfigHandler`** subclass.
There's no conf-file schema to back it — the "list" of results is computed
live on every request — so the lighter-weight raw handler is the right tool,
not the conf-CRUD-oriented `AdminExternalHandler`.

Request flow:

1. Front-end calls `GET .../ta_pihole_field_options?dataset=<...>&account=<...>`
   (`dataset` is a static query param baked into each entity's
   `options.endpointUrl` in `globalConfig.json`; `account` is injected
   automatically because the entity declares `"dependencies": ["account"]`).
2. `handleList()` reads `account`/`dataset` from `self.callerArgs.data`.
3. Resolves the account's credentials, opens a `PiholeClient`, requests a
   **minimal one-record sample** from the relevant dataset (`length=1` /
   `count=1`).
4. Flattens the sample with the exact same `flatten()` function the
   modular inputs use, so field names in the picker always match field
   names on real events.
5. Populates `confInfo` with one entry per field name; Splunk serializes
   this as the standard EAI `{"entry": [{"name": ..., "content": {...}}]}`
   JSON shape the UI's dropdown component expects.
6. Any failure (bad account, unreachable Pi-hole, auth failure) is logged
   and results in an empty option list rather than a form error — see
   [Live Field Discovery](Live-Field-Discovery) for the full behavior table.

## Portability

Splunk Cloud (and self-managed installs targeting older Python) requires
this TA to run on Python 3.9+ with no platform-specific compiled
dependencies. Two things needed active work here (see
[Development](Development) for the exact commands):

- `solnlib` is pinned to `7.0.0` — versions `8.0.0+` pull in `grpcio` and
  `opentelemetry-*`, which require Python 3.10+ and ship compiled
  extensions, both of which fail Splunk's portability requirements. `7.0.0`
  has none of that and still exposes every API this TA uses
  (`conf_manager`, `log`, `modular_input.checkpointer`).
- `requests`' default dependency `charset_normalizer` ships a compiled
  extension; it's stripped post-build, and `chardet` (pure Python) is
  vendored instead so `requests` still has a working fallback encoding
  detector.
