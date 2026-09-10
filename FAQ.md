# FAQ

**Does this work with Pi-hole v5?**
No. This TA relies on Pi-hole v6+'s session-based `/api/auth`. Pi-hole v5's
static API token model isn't supported.

**Can one Splunk input collect from multiple Pi-holes?**
Not a single input, but you can create multiple accounts (one per Pi-hole)
and one input per account per data type. Each metric/event carries an
`account` field so you can tell them apart in search.

**Does this run on a universal forwarder?**
No — modular inputs require an indexer or heavy forwarder.

**Why is the Fields/Values picker empty until I pick an account?**
It's a live query against your actual Pi-hole (see
[Live Field Discovery](Live-Field-Discovery)) — there's nothing to ask until
it knows which Pi-hole to ask.

**If I don't touch the Fields/Values picker at all, what happens?**
Everything available is ingested. An empty selection is treated as "no
filter," never as "nothing" — see [Inputs Reference](Inputs-Reference).

**Why do I need a metrics index for the Stats Summary input specifically?**
It uses Splunk's log-to-metrics conversion, which requires the destination
index to be `datatype = metric`. Writing to a regular events index will not
convert correctly. See [Architecture](Architecture) for how the conversion
works.

**Is my Pi-hole password stored in plaintext anywhere?**
No — it's stored using Splunk's encrypted credential storage (the standard
`__REST_CREDENTIAL__` realm mechanism), the same as any other Splunk TA
account/password field.

**Can I use my regular Pi-hole admin password instead of an application
password?**
Yes, either works. An application password (Pi-hole *Settings → Web
Interface/API*) is recommended because it's independently revocable without
having to change your actual login password.

**Why does `top_clients` (or `top_domains`) come back empty?**
Almost always Pi-hole's privacy level suppressing that data — see
[Troubleshooting](Troubleshooting) for the full explanation and how to
confirm it.

**Does upgrading this TA lose my configuration?**
No — accounts, inputs, and Query Log checkpoints all persist across
upgrades, since the app's internal REST root (`ta_pihole`) never changes.
The one thing that can go stale across an upgrade is a saved Fields/Values
*selection* if a release renamed the underlying fields — check
[Changelog](Changelog) for any release marked with breaking field/metric
name changes.

**Can I contribute or build this from source?**
Yes — see [Development](Development).
