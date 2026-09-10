# Configuration

There are three configuration surfaces: **Account** (your Pi-hole
connection), **Proxy** (optional), and **Logging**. All three live under the
TA's *Configuration* tab in Splunk Web.

## Account

*Configuration → Account → Add*

| Field | Required | Description |
|---|---|---|
| Name | Yes | A unique name for this connection. Must start with a letter, alphanumeric + underscores only. |
| Pi-hole base URL | Yes | e.g. `https://pi.hole` or `https://192.168.1.10`. **No trailing slash, no `/api` suffix** — the TA appends API paths itself. |
| Password | Yes | Your Pi-hole admin password, or (recommended) an **application password**. Stored encrypted in Splunk's credential store. |
| Verify TLS certificate | No (default: checked) | Uncheck only if your Pi-hole uses a self-signed certificate you can't add to your trust store. Leaving this checked is strongly recommended. |

### Application passwords (recommended over your admin password)

In the Pi-hole web UI: **Settings → Web Interface / API → App password (2FA)
/ API**, generate a dedicated application password. Advantages over your
regular admin password:

- Independently revocable without changing your login password
- Scoped specifically to API access
- Easy to rotate

### What happens when you save an account

Saving a new account (or editing an existing one, when you actually change
the URL/password) triggers a **live login test**: the TA calls
`POST /api/auth` against the URL/password you entered and rejects the save
with an error message if authentication fails. This catches typos and wrong
credentials immediately, rather than waiting for the first scheduled input
run to fail.

> Editing an account without touching the password field (e.g. just fixing
> the account's display name) does not re-trigger the live test, since the
> password value isn't resent to the browser for security reasons.

## Proxy

*Configuration → Proxy*

Standard UCC proxy tab: enable/disable, proxy type (`http`/`socks4`/
`socks5`), host, port, optional username/password, and a DNS-resolution
toggle (relevant for `socks5` — enabling it resolves hostnames through the
proxy rather than locally). When enabled, **every** API call this TA makes
(including the login call) goes through the configured proxy.

## Logging

*Configuration → Logging*

Standard UCC logging tab — sets the log level (`DEBUG`/`INFO`/`WARN`/
`ERROR`) used by all three modular inputs. Internal logs land in
`index=_internal source=*ta_pihole*` (or via *Splunk Web → Settings →
Monitoring Console* if you have it configured). Turn this up to `DEBUG` when
troubleshooting a specific input — see [Troubleshooting](Troubleshooting).

## Next step: add inputs

Once you have at least one account saved, continue to
**[Inputs Reference](Inputs-Reference)** to configure the three data inputs.
