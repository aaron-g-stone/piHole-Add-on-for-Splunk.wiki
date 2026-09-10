# Installation

## Requirements

- Splunk Enterprise or Splunk Cloud (Victoria experience), running Python
  3.9 or later.
- A reachable Pi-hole **v6 or later** instance — this TA relies on Pi-hole's
  session-based `/api/auth` endpoint introduced in v6. Pi-hole v5 and earlier
  (static API token in the URL) are **not supported**.
- Network line-of-sight from the Splunk instance that will run this TA
  (indexer or heavy forwarder — modular inputs don't run on universal
  forwarders) to your Pi-hole's web interface port, typically 80/443.

## 1. Get the package

Download the packaged `ta_pihole-<version>.tar.gz` from your release
artifacts, or build it yourself from source — see
[Development](Development) if you want to build from the repo instead of
using a prebuilt package.

## 2. Install into Splunk

**Option A — Splunk Web**

1. *Apps → Manage Apps → Install app from file*
2. Upload `ta_pihole-<version>.tar.gz`
3. Restart Splunk if prompted

**Option B — manual**

```bash
tar -xzf ta_pihole-<version>.tar.gz -C $SPLUNK_HOME/etc/apps/
$SPLUNK_HOME/bin/splunk restart
```

If you're deploying via a deployment server / cluster bundle push instead of
installing directly on a single instance, push `ta_pihole` like any other
UCC-based TA — there's nothing add-on-specific about the deployment
mechanism itself.

## 3. Create indexes

This TA writes to **two different kinds of index**, and you'll want both
created before you configure inputs:

| Index type | Used by | Notes |
|---|---|---|
| Metrics (`datatype = metric`) | Pi-hole Stats Summary input | e.g. `pihole_metrics` |
| Events (regular) | Query Log and Top Domains/Clients inputs | e.g. `pihole` |

You can use one shared events index for both events-producing inputs, or
split them — nothing in the TA assumes a specific index name; you choose the
index per-input at configuration time.

Example `indexes.conf` if you're provisioning by hand:

```ini
[pihole]
homePath   = $SPLUNK_DB/pihole/db
coldPath   = $SPLUNK_DB/pihole/colddb
thawedPath = $SPLUNK_DB/pihole/thaweddb

[pihole_metrics]
datatype   = metric
homePath   = $SPLUNK_DB/pihole_metrics/db
coldPath   = $SPLUNK_DB/pihole_metrics/colddb
thawedPath = $SPLUNK_DB/pihole_metrics/thaweddb
```

## 4. Continue to Configuration

Once installed and the indexes exist, head to
**[Configuration](Configuration)** to create a Pi-hole account and add
inputs.

## Upgrading

This TA's `meta.restRoot` (`ta_pihole`) never changes across versions, so
installing a newer package over an existing install is a normal in-place
upgrade — accounts, saved inputs, and KV Store checkpoints (used by the
Query Log input) all carry over.

**Exception:** if a release note in the [Changelog](Changelog) calls out a
breaking field/metric rename (this has happened — see 1.1.0), any saved
Fields/Values selections referencing the old names will simply fall back to
"ingest everything" rather than error, but you'll want to re-open each input
and re-pick from the refreshed live dropdown to get your intended selection
back.
