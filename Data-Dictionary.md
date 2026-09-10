# Data Dictionary

## Sourcetypes

| Sourcetype | Kind | Index type | Written by |
|---|---|---|---|
| `pihole:stats:metrics` | metric | metrics | Pi-hole Stats Summary input |
| `pihole:dns:query` | event | events | Pi-hole Query Log input |
| `pihole:stats:top_domains` | event | events | Pi-hole Top Domains/Clients input |
| `pihole:stats:top_clients` | event | events | Pi-hole Top Domains/Clients input |

## `pihole:stats:metrics`

One metric per selected value, per collection run. Metric name is always
`pihole.<flattened_field_name>` — the flattened field name from
`/api/stats/summary` (dots between nesting levels become underscores). Since
this is fully dynamic (see [Live Field Discovery](Live-Field-Discovery)),
the exact set depends on what your Pi-hole version returns, but commonly
includes:

| Metric name | Meaning |
|---|---|
| `pihole.queries_total` | Total DNS queries |
| `pihole.queries_blocked` | Queries blocked by Pi-hole |
| `pihole.queries_percent_blocked` | Blocked percentage |
| `pihole.queries_unique_domains` | Unique domains queried |
| `pihole.queries_forwarded` | Queries forwarded upstream |
| `pihole.queries_cached` | Queries answered from cache |
| `pihole.clients_active` | Active clients |
| `pihole.clients_total` | Total known clients |
| `pihole.gravity_domains_being_blocked` | Domains on the blocklist |

Every metric event also carries an `account` dimension (the account name
used to collect it), so you can split by Pi-hole instance if you run
multiple.

> **Renamed in 1.1.0:** these were previously curated dotted names
> (`pihole.queries.total`). See [Changelog](Changelog).

## `pihole:dns:query`

One event per DNS query. Exact field set depends on your Pi-hole version and
your Fields selection (see [Inputs Reference](Inputs-Reference)), but
commonly includes:

| Field | Always present? | Description |
|---|---|---|
| `id` | **Always** (mandatory) | Pi-hole's internal query ID. |
| `time` | If selected | Pi-hole's query timestamp — also used as the event's `_time` regardless of selection. |
| `type` | If selected | DNS record type (A, AAAA, PTR, etc). |
| `domain` | If selected | Queried domain. |
| `client_ip` | If selected | Client IP (flattened from a nested `client` object). |
| `client_name` | If selected | Client hostname, if Pi-hole has one. |
| `status` | If selected | e.g. `GRAVITY`, `FORWARDED`, `CACHE`. |
| `dnssec` | If selected | DNSSEC validation status. |
| `reply_type` | If selected | Reply type (flattened from a nested `reply` object). |
| `reply_time` | If selected | Reply latency, in seconds (flattened from `reply.time`). |
| `upstream` | If selected | Upstream DNS server used. |

### CIM field aliases (Network Resolution)

| Pi-hole field | CIM alias |
|---|---|
| `domain` | `query` |
| `client_ip` | `src` |
| `type` | `record_type` |
| `upstream` | `dest` |

These aliases only resolve if the underlying field was included in your
Fields selection (or the selection was left empty, meaning everything is
included).

## `pihole:stats:top_domains`

One event per domain, per collection run.

| Field | Source | Description |
|---|---|---|
| `domain` | raw API field | The domain. |
| `count` | raw API field | Query count for that domain in the current period. |
| `rank` | synthesized, always present | 1-based rank within this run's result set. |
| `total_queries` | synthesized, always present | Total queries figure from the same API response. |
| `account` | synthesized, always present | Which account collected this record. |

## `pihole:stats:top_clients`

One event per client, per collection run.

| Field | Source | Description |
|---|---|---|
| `ip` | raw API field | Client IP address. |
| `name` | raw API field | Client hostname, if known. |
| `count` | raw API field | Query count for that client in the current period. |
| `rank` | synthesized, always present | 1-based rank within this run's result set. |
| `total_queries` | synthesized, always present | Total queries figure from the same API response. |
| `account` | synthesized, always present | Which account collected this record. |

CIM alias: `ip AS src`.

> **Renamed in 1.1.0:** the client fields were previously renamed to
> `client_ip`/`client_name`; they're now the raw API names `ip`/`name`. See
> [Changelog](Changelog).

---

## Example searches

```spl
# Recent blocked queries, most recent first
index=pihole sourcetype=pihole:dns:query status=GRAVITY
| table _time domain client_ip status
| sort -_time
```

```spl
# Block rate over time (metrics index)
| mstats avg(pihole.queries_percent_blocked) as pct_blocked
  WHERE index=pihole_metrics span=5m
```

```spl
# Top blocked domains, most recent snapshot
index=pihole sourcetype=pihole:stats:top_domains
| stats latest(_time) as _time latest(count) as count by domain
| sort -count
| head 10
```

```spl
# Query volume by client (CIM-aliased field)
index=pihole sourcetype=pihole:dns:query
| stats count by src
| sort -count
```

```spl
# Reply latency distribution
index=pihole sourcetype=pihole:dns:query reply_time=*
| stats avg(reply_time) as avg_latency, p95(reply_time) as p95_latency by record_type
```
