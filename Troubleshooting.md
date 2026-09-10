# Troubleshooting

## "top_clients returns nothing" / an input runs without errors but a list is empty

**Most likely cause: Pi-hole's privacy level.** Under *Settings → Privacy*
in the Pi-hole UI:

- Level 2+ hides **domain** detail
- Level 3+ hides **client** identity

...on exactly the endpoints this TA calls (`/api/stats/top_domains`,
`/api/stats/top_clients`). A 200 response with zero rows is Pi-hole
*intentionally* withholding the data at that privacy level — not a bug in
this TA. Lower the privacy level if you want this data, or accept the
suppression if it's intentional for your environment.

The Top Domains/Clients input logs a warning whenever a requested list
returns zero rows, specifically to make this distinguishable from a silent
failure — check `_internal` for a line like:

```
top_domains returned zero rows for: top_clients. If this is unexpected, check
Pi-hole's privacy level (Settings > Privacy) - higher levels suppress
domain/client detail on these endpoints.
```

## A field I selected doesn't appear on events

- Confirm you're looking at the **live** picker (opened after selecting an
  Account), not a stale saved selection from before v1.1.0 — see
  [Changelog](Changelog) for the field-naming changes in that release. Old
  saved selections referencing pre-1.1.0 names (`client`, `reply`,
  `response_time`, `client_ip`/`client_name` on top-clients) won't match
  anything anymore; re-open the input and re-pick.
- Remember `id` (Query Log) and `account`/`rank`/`total_queries` (Top
  Domains/Clients) are **always** included and aren't toggleable — if you're
  looking for one of those in the picker and not finding it, that's
  expected.

## The Fields/Values dropdown is empty when I open it

1. Is an **Account** selected on the input form? The dropdown has nothing
   to query without one.
2. Is that account's Pi-hole reachable from wherever the input form is being
   rendered from (i.e. from Splunk's REST layer, not your browser)? Test the
   account's connectivity independently by editing and re-saving it — a
   failed live login test on save is a strong signal.
3. Check the internal log for `ta_pihole_field_options` — failures during
   discovery are logged there rather than surfaced as a form error (by
   design, so a discovery hiccup never blocks saving an input). See
   [Architecture](Architecture) for exactly what that endpoint does.
4. If the dataset genuinely has zero records right now (e.g. a fresh
   Pi-hole with no query history yet), there's nothing to discover fields
   from — this is expected, and the input will still ingest everything once
   data exists, since an empty selection means "ingest everything."

## Account save fails with a connection/auth error

The account save flow performs a real login test against the URL/password
you entered. Common causes:

- **Wrong URL format:** should be `https://pi.hole` or
  `https://192.168.1.10` — no trailing slash, no `/api` suffix.
- **Wrong password:** double check whether you're using your Pi-hole admin
  password or an application password, and that it hasn't been rotated.
- **Self-signed certificate:** either uncheck "Verify TLS certificate" on
  the account, or add the certificate to Splunk's trust store.
- **Pi-hole version too old:** this TA requires Pi-hole v6+'s session-based
  `/api/auth`. Static-API-token Pi-hole v5 and earlier are not supported.
- **Proxy misconfigured:** if a proxy is enabled under
  [Configuration → Proxy](Configuration#proxy), the login call goes through
  it too — verify proxy connectivity independently if you suspect this.

## Query Log input seems to skip or duplicate queries around collection boundaries

Expected, by design — see [Inputs Reference](Inputs-Reference) and
[Architecture](Architecture): a 5-second overlap window is used on every
run to avoid *missing* data at a boundary, which can occasionally cause a
query to appear twice instead. `id` is always present on every event
specifically so you can `dedup id` in SPL if this matters for your use case.

## Nothing is being ingested at all

1. Check *Settings → Data inputs → Pi-hole ...* in Splunk Web — is the input
   enabled?
2. Check the internal log for exceptions from the relevant helper module
   (`pihole_stats_summary_helper`, `pihole_queries_helper`,
   `pihole_top_lists_helper`) — turn [Logging](Configuration#logging) up to
   `DEBUG` for more detail.
3. Confirm the input's Index actually exists, and — critically for the
   Stats Summary input — is a **metrics** index, not a regular one. Writing
   log-to-metrics data to a non-metrics index silently fails to convert
   correctly.
4. Confirm this is running on an indexer or heavy forwarder — modular
   inputs do not run on universal forwarders.

## Where else to look

- [Live Field Discovery](Live-Field-Discovery) — full behavior/failure
  reference for the dynamic pickers.
- [Architecture](Architecture) — what each input actually does, end to end.
- [Changelog](Changelog) — check whether your issue matches a known
  breaking change between versions.
