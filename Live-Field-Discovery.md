# Live Field Discovery

Every Fields/Values picker in this TA (Stats Summary's **Values**, Query
Log's **Fields**, Top Domains/Clients' **Fields**) is populated by a real,
live call to your Pi-hole — not a hardcoded list baked into the TA.

## Why this exists

Earlier versions of this TA shipped a hardcoded picklist of field names for
the Query Log input, including `client`, `reply`, and `response_time`. Those
names looked reasonable based on Pi-hole's documentation, but didn't match
reality: Pi-hole's actual v6 API nests those values —

```json
{
  "client": {"ip": "10.0.0.5", "name": "laptop.lan"},
  "reply":  {"type": "NODATA", "time": 0.002}
}
```

— so after the TA flattens the record for indexing, the real field names are
`client_ip`, `client_name`, `reply_type`, `reply_time`. Selecting the old
`client`/`reply`/`response_time` options matched nothing, and that data was
silently dropped from every event.

Rather than trying to keep a hardcoded list in sync with Pi-hole's API by
hand (and risk this happening again on a future Pi-hole update), the picker
now asks the real server what fields it actually returns, every time you
open it.

## How it works

1. You select an **Account** on the input form.
2. Opening the Fields/Values dropdown triggers a call to a custom REST
   endpoint this TA registers: `ta_pihole_field_options`.
3. That endpoint (server-side, inside Splunk) logs into the selected
   account's Pi-hole, requests a **minimal one-record sample** from the
   relevant API endpoint, and flattens it using the exact same field-naming
   logic (`flatten()` in `pihole_common.py`) that the modular input itself
   uses when writing events.
4. The set of resulting field names is returned to the dropdown.

Because **discovery and ingestion share the same flattening code**, a field
name shown in the picker is guaranteed to be the exact key that will appear
on an actual event — there's no code path where these two can drift apart.

### What gets sampled, per input

| Input's picker | Dataset requested | Sample call | Notes |
|---|---|---|---|
| Stats Summary → Values | `summary` | `GET /api/stats/summary` | Only **numeric** fields are offered — a metric value must be numeric. Non-numeric fields (e.g. a status string) are filtered out of the picker automatically. |
| Query Log → Fields | `queries` | `GET /api/queries?length=1` | `id` is excluded from the picker — it's mandatory and always included regardless of selection. |
| Top Domains/Clients → Fields | `top_lists` | `GET /api/stats/top_domains?count=1` **and** `GET /api/stats/top_clients?count=1` | Field names from both calls are unioned, since one picker covers both list types. Synthesized fields the TA adds itself (`account`, `rank`, `total_queries`) are never offered here — they're not real API fields, and they're always kept regardless of selection anyway. |

## Behavior when discovery can't run

- **No account selected yet:** the dropdown is simply empty. Nothing is
  broken; there's nothing to discover yet.
- **Pi-hole is unreachable, or login fails:** the dropdown returns empty and
  a warning is logged server-side (see the endpoint's log line in
  `python.log` / `_internal`). The input itself is unaffected — you can
  still save it.
- **A dataset genuinely returns zero rows** (e.g. an empty query log on a
  brand-new Pi-hole): the picker will be empty for that dataset, same as
  above.

In every case, an empty/untouched selection falls back to **"ingest
everything"** at collection time (see [Inputs Reference](Inputs-Reference)),
so a failed or empty discovery call never results in silently losing data —
worst case, you just don't get the convenience of narrowing the field list
until discovery succeeds.

## Under the hood: the custom REST endpoint

For contributors: this feature is implemented as `ta_pihole_rh_field_options.py`,
a raw `splunk.admin.MConfigHandler` subclass (not UCC's usual
`AdminExternalHandler` wrapper, since there's no conf-file-backed schema to
read from — the "list" of options is computed live on each request).
Registered in `globalConfig.json` via `options.restHandlers`, which
generates the necessary `restmap.conf`/`web.conf` wiring at build time. See
[Architecture](Architecture) for the full request flow and
[Development](Development) for where the source lives.
