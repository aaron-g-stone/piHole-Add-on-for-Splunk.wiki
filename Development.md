# Development

This TA is built with Splunk's
[UCC framework](https://github.com/splunk/addonfactory-ucc-generator)
(`splunk-add-on-ucc-framework`).

## Repo layout

```
globalConfig.json        # UCC UI/config schema: account, proxy, 3 inputs, custom REST handler
package/
  app.manifest            # app metadata: version, author, description
  README.txt              # Splunk app-listing README (short; this wiki has the detail)
  bin/
    pihole_client.py                 # Pi-hole session-auth REST client (login/logout/retry)
    pihole_common.py                 # shared config readers + flatten() field-naming util
    pihole_stats_summary_helper.py   # metrics input
    pihole_queries_helper.py         # query-log input (KV Store checkpointed)
    pihole_top_lists_helper.py       # top-domains/top-clients input
    ta_pihole_rh_account.py          # account REST handler override (live connectivity test)
    ta_pihole_rh_field_options.py    # custom REST endpoint powering the live Fields/Values pickers
  default/
    props.conf, transforms.conf      # sourcetype config, log-to-metrics schema, CIM aliases
  lib/
    requirements.txt                 # solnlib pinned to 7.0.0 - see "Portability" below
  static/                            # app icons
```

## Build

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install splunk-add-on-ucc-framework

ucc-gen build \
  --source package \
  --config globalConfig.json \
  --ta-version <version> \
  -o output
```

## Portability (required before every package/release)

Splunk's bundled Python is 3.9+; the build must not introduce compiled
binaries or Python 3.10+-only dependencies. After every build:

```bash
rm -rf output/ta_pihole/lib/charset_normalizer output/ta_pihole/lib/*__mypyc*.so
```

This strips `requests`' default dependency `charset_normalizer` (ships a
compiled extension) — `chardet` is vendored in `requirements.txt` as the
pure-Python fallback, so `requests` keeps working without it.

Then verify (this project's build pipeline uses a `verify_portability.py`
helper; substitute your own portability check if working outside the
original build environment):

```bash
python3 verify_portability.py output/ta_pihole --target-python 3.9 --fix
```

Expected output: `OK: output/ta_pihole is portable (no binaries, deps satisfy
Python 3.9, no pycache).`

> **Why `solnlib` is pinned to `7.0.0`:** `solnlib>=8.0.0` added a hard
> dependency on `grpcio` + `opentelemetry-*`, which require Python 3.10+ and
> include compiled extensions — both fail the portability check. `7.0.0`
> has neither and still exposes every API this TA uses (`conf_manager`,
> `log`, `modular_input.checkpointer`). Don't bump `solnlib` past `7.x`
> without re-running the portability check.

## Package

```bash
ucc-gen package --path output/ta_pihole
```

Produces `ta_pihole-<version>.tar.gz`, ready to install (see
[Installation](Installation)) or submit for AppInspect vetting.

## Validate

```bash
ucc-gen validate --addon-path output/ta_pihole --included-tags cloud
```

or, for the full standalone CLI in precert mode:

```bash
splunk-appinspect inspect ta_pihole-<version>.tar.gz \
  --mode precert --included-tags cloud
```

As of the current release this passes with **0 errors / 0 failures /
0 future_failures** (13 informational warnings remain, all in UCC's own
generated frontend assets or vendored `solnlib` code — none in this TA's own
code).

If you have splunk.com credentials, dynamic cloud vetting via the
AppInspect API is also available (submits the package and polls for a
report) — see the `appinspect_api.py` helper if you're working from the
Claude Project this TA was originally built in, or submit manually via
[Splunkbase](https://splunkbase.splunk.com/) / the AppInspect API docs.

## Editing `globalConfig.json` fields you don't see reflected after a build

`ucc-gen build` **rewrites `globalConfig.json` in place** (e.g. bumping
`schemaVersion`) — always re-open/re-read the file after a build rather than
relying on your last-edited copy, and prefer programmatic (JSON-aware)
edits over text-based find/replace, since whitespace/formatting can shift
between builds.

## Testing without a live Splunk instance

Most of this TA's logic is plain Python and testable without Splunk:
`pihole_client.py`, `pihole_common.py`, and the three `*_helper.py`
modules' data-transformation functions (`_summary_to_metrics`,
`flatten`, `_filter_fields`, `_collect_top_domains`, etc.) have no
Splunk-specific imports at the top level and can be unit tested directly,
including against a mock HTTP server standing in for Pi-hole.

**Exception:** `ta_pihole_rh_account.py` and `ta_pihole_rh_field_options.py`
import `splunk`/`splunktaucclib` modules that only exist inside a running
splunkd's embedded Python — these can be syntax-checked
(`python3 -m py_compile`) and schema-validated, but not executed, outside a
real Splunk instance. Test these live after installing a build.

## Versioning

[Semantic Versioning](https://semver.org/): MAJOR for breaking config/
field/metric-name changes, MINOR for new features (new inputs, new pickers),
PATCH for bug fixes. See [Changelog](Changelog) for the full history and
what triggered each bump.
