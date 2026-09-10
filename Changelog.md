# Changelog

## 1.1.1 — bug fix

- Fixed stale CIM field aliases in `props.conf` left over from the 1.1.0
  field-naming changes: `pihole:dns:query`'s alias pointed at `client`
  (no longer exists — it's `client_ip` since 1.1.0's flattening change), and
  `pihole:stats:top_clients`'s alias pointed at `client_ip` (no longer
  exists — it's the raw `ip` field since 1.1.0 stopped renaming top-client
  fields). Both now correctly resolve to `src`.

## 1.1.0 — live field discovery, bug fixes ⚠️ breaking field/metric names

**New**

- All three inputs' Fields/Values pickers are now populated by a **live call
  to your Pi-hole** rather than a hardcoded list — see
  [Live Field Discovery](Live-Field-Discovery). Backed by a new custom REST
  endpoint (`ta_pihole_rh_field_options.py`, registered via
  `options.restHandlers`).
- `id` is now mandatory on the Query Log input — always included, no longer
  a togglable field.
- Top Domains/Clients logs a warning whenever a requested list returns zero
  rows (commonly caused by Pi-hole's privacy level — see
  [Troubleshooting](Troubleshooting)).

**Fixed**

- Root cause of `client`, `reply`, and `response_time` silently not
  appearing on Query Log events: Pi-hole's real API nests these
  (`client.ip`/`client.name`, `reply.type`/`reply.time`); the old hardcoded
  picklist offered the pre-flattening names, which never matched anything
  after flattening.

**⚠️ Breaking changes**

- Stats Summary metric names changed from curated dotted names
  (`pihole.queries.total`) to fully dynamic underscored names
  (`pihole.queries_total`) derived directly from the live API response.
- Top Domains/Clients field names changed from renamed
  `client_ip`/`client_name` to the raw Pi-hole field names `ip`/`name`.
- Any input saved before this version, with a Fields/Values selection
  referencing the old names, will fall back to "ingest everything" after
  upgrading (safe default — see [Inputs Reference](Inputs-Reference)) rather
  than erroring, but won't reflect your originally intended narrower
  selection. Re-open each input and re-pick from the refreshed live
  dropdown.
- Update any saved searches/dashboards referencing the old metric or field
  names.

## 1.0.0 — first stable release

- Reordered input fields to a consistent Input Name → Account → Index →
  Interval → (type-specific) order across all three inputs.
- Relabeled fields for clarity: `Name` → `Input Name`, `Fields to ingest` →
  `Fields`, `Lists to collect` → `Collections`, `Metrics to ingest` →
  `Values`, `Metrics index` → `Index`.
- Set app author to Aaron Stone.

## 0.0.2 — field/metric selection

- Added multiselect Fields/Values pickers to all three inputs (initially
  backed by a hardcoded list of assumed field names — later found to be
  inaccurate and replaced with live discovery in 1.1.0).

## 0.0.1 — initial release

- Three inputs: Stats Summary (metrics), Query Log (events, KV Store
  checkpointed), Top Domains/Clients (events).
- Session-based Pi-hole v6+ authentication with live connectivity check on
  account save.
- Portability fixes for Splunk's bundled Python 3.9 (`solnlib` pinned to
  `7.0.0`; `charset_normalizer` stripped post-build).
- AppInspect: 0 errors / 0 failures with cloud tags.
