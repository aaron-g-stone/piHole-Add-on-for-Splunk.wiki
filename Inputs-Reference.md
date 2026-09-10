# Inputs Reference

*Inputs → Create New Input*, then choose one of the three input types below.
You can create multiple inputs of the same type (e.g. against different
accounts), each with its own name, schedule, and field selection.

Every input type shares this field order: **Input Name → Account → Index →
Interval →** (type-specific fields).

---

## Pi-hole Stats Summary (metrics)

Polls `GET /api/stats/summary` — a single lightweight call per run — and
writes the numeric fields it returns as **metrics** (log-to-metrics) to a
metrics index. Sourcetype: `pihole:stats:metrics`.

| Field | Type | Default | Required | Description |
|---|---|---|---|---|
| Input Name | text | — | Yes | Unique name; letters/digits/underscore, must start with a letter. |
| Account | dropdown | — | Yes | Which saved [Account](Configuration#account) to use. |
| Index | index picker | — | Yes | **Must be a metrics index** (`datatype = metric`). |
| Interval | number (seconds) | `60` | Yes | Range 30–86400. |
| Values | live multiselect | *(none → all)* | No | Which numeric summary fields to write as metrics. See [Live Field Discovery](Live-Field-Discovery). Leaving this empty ingests every numeric field returned. |

Each selected value becomes one metric named `pihole.<flattened_field_name>`
— e.g. `pihole.queries_total`, `pihole.clients_active`. See
[Data Dictionary](Data-Dictionary) for the full field list and example
searches.

---

## Pi-hole Query Log (events)

Polls `GET /api/queries` and writes one event per DNS query. Incremental —
uses a KV Store checkpoint per input (safe for Splunk Cloud / search head
clustering) so each run only fetches queries since the last checkpoint, with
a small overlap window to avoid boundary gaps. Sourcetype:
`pihole:dns:query`.

| Field | Type | Default | Required | Description |
|---|---|---|---|---|
| Input Name | text | — | Yes | Unique name. |
| Account | dropdown | — | Yes | Which saved account to use. |
| Index | index picker | — | Yes | A regular events index. |
| Interval | number (seconds) | `300` | Yes | Range 60–86400. Query volume can be high on busy networks — avoid setting this too low. |
| Fields | live multiselect | *(none → all)* | No | Which fields of each query record to keep in the event body. **`id` is always included regardless of selection** — it's mandatory, not offered as a toggle. The event's `_time` is always taken from Pi-hole's own query timestamp, even if `time` itself isn't selected. |

### How incremental collection works

- First run on a brand-new input looks back 15 minutes (`from = now - 900s`).
- Every subsequent run starts from the last checkpointed timestamp, minus a
  5-second overlap (to avoid missing a query that landed exactly on a
  boundary — this can occasionally cause a query to appear twice at the
  edge of a window; dedupe on `id` in SPL if that matters for your use case).
- Pagination via Pi-hole's `cursor` parameter, capped at 500 pages per run as
  a safety limit against runaway loops.
- The checkpoint is only advanced after a run completes, keyed by the
  input's normalized name in a KV Store collection scoped to this TA.

---

## Pi-hole Top Domains/Clients (events)

Polls `GET /api/stats/top_domains` and/or `GET /api/stats/top_clients` for a
periodic top-N snapshot. Sourcetypes: `pihole:stats:top_domains` and
`pihole:stats:top_clients`.

| Field | Type | Default | Required | Description |
|---|---|---|---|---|
| Input Name | text | — | Yes | Unique name. |
| Account | dropdown | — | Yes | Which saved account to use. |
| Index | index picker | — | Yes | A regular events index. |
| Interval | number (seconds) | `300` | Yes | Range 60–86400. |
| Collections | multiselect | `top_domains, top_clients` (both) | Yes | Which of the two lists to collect this run. |
| Count | number | `25` | No | Range 1–500. Maps to Pi-hole's `count` query parameter — how many top entries to request per list. |
| Fields | live multiselect | *(none → all)* | No | Which raw fields to keep per record. See [Live Field Discovery](Live-Field-Discovery). `account`, `rank`, and `total_queries` are synthesized by this TA (not real Pi-hole fields) and are **always kept** regardless of selection. |

Each run writes one event per domain/client returned, tagged with its `rank`
(1-based, in the order Pi-hole returned it) and the `total_queries` figure
from the response.

> If a Collections list returns zero rows, a warning is logged rather than
> failing silently — see [Troubleshooting](Troubleshooting) for the most
> common cause (Pi-hole's privacy level).

---

## General notes that apply to all three inputs

- **Field/metric pickers are live**, not hardcoded — see
  [Live Field Discovery](Live-Field-Discovery) for exactly how and why.
- **An empty selection means "everything," not "nothing."** This is a
  deliberate safety default: an input saved without ever touching the
  Fields/Values dropdown still ingests all available data.
- All three inputs honor the TA-wide [Proxy](Configuration#proxy) and
  [Logging](Configuration#logging) settings automatically.
