# piHole Add-on for Splunk

Welcome to the wiki for **ta_pihole**, a Splunk Technology Add-on (TA) that
collects DNS query statistics, query logs, and top domains/clients from a
[Pi-hole](https://pi-hole.net/) instance via its REST API.

**Current version:** 1.1.0 · **Author:** Aaron Stone
**Splunk compatibility:** Enterprise & Cloud · **Python:** 3.9+ (forward-compatible with 3.13)
**Pi-hole compatibility:** v6+ only (session-based `/api/auth`)

## What this TA does

Three modular inputs, one Pi-hole account model:

| Input | Type | Source endpoint | What it writes |
|---|---|---|---|
| Pi-hole Stats Summary | metrics | `GET /api/stats/summary` | query totals, blocked %, client counts, etc. |
| Pi-hole Query Log | events | `GET /api/queries` | one event per DNS query, incrementally checkpointed |
| Pi-hole Top Domains/Clients | events | `GET /api/stats/top_domains`, `GET /api/stats/top_clients` | periodic top-N snapshots |

Every input has a **live-populated** field picker: rather than a hardcoded
list of field names, opening the Fields/Values dropdown calls your actual
Pi-hole and shows you what it really returns. See
[Live Field Discovery](Live-Field-Discovery) for how and why.

## Where to start

- New to this TA? Start with **[Installation](Installation)**, then
  **[Configuration](Configuration)**.
- Setting up a specific input? See **[Inputs Reference](Inputs-Reference)**
  for every field, default, and validator.
- Writing searches/dashboards? See **[Data Dictionary](Data-Dictionary)**
  for sourcetypes, fields, and example SPL.
- Something not working? See **[Troubleshooting](Troubleshooting)** first —
  most reported issues (especially "top_clients returns nothing") have a
  known, non-bug explanation.
- Contributing or building from source? See **[Development](Development)**.
- Curious how it works under the hood (auth flow, checkpointing, the custom
  REST endpoint)? See **[Architecture](Architecture)**.
- Upgrading from an older version? See **[Changelog](Changelog)** for
  breaking changes between releases.

## Design principles this TA follows

1. **Never guess field names.** Earlier versions hardcoded assumed API field
   names into the config UI; several of them (`client`, `reply`,
   `response_time`) turned out not to match Pi-hole's real nested response
   shape, silently dropping data. Every field/metric picker is now backed by
   a live call to the real server instead — see
   [Live Field Discovery](Live-Field-Discovery).
2. **A blank selection never means "nothing."** Every Fields/Values picker
   falls back to "ingest everything" if left empty, so an input saved before
   the picker was ever opened still collects all available data.
3. **Fail loud, not silent.** Zero-row API responses (e.g. `top_clients`
   suppressed by Pi-hole's privacy level) are logged as warnings rather than
   passing through as an unexplained empty result.
4. **Portable by construction.** The build pipeline pins dependencies and
   strips compiled binaries so the TA runs on Splunk's bundled Python 3.9+
   without platform-specific wheels. See [Development](Development).
