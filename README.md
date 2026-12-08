# Birgitte Ansible role

[![Release](https://img.shields.io/github/v/release/imagewize/birgitte-ansible-role)](https://github.com/imagewize/birgitte-ansible-role/releases/latest)
[![Birgitte](https://img.shields.io/github/v/release/imagewize/birgitte?label=birgitte)](https://github.com/imagewize/birgitte/releases/latest)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE.md)

> **Status: archived (December 2026) — no further releases planned.**
> A four-day review on the imagewize.com Trellis stack (birgitte 0.7.0, live
> mode, Mistral Small 4) found nothing the existing layers did not already
> stop. It blocked 132 times, 76 distinct IPs. Every block was a
> sensitive-file sweep (`.env`, `.git`, `wp-config`) or `xmlrpc.php` repeats,
> all of which nginx already refused (403/444) or served as harmless
> responses. No sensitive file was ever served, and the 44 IPs that
> fail2ban never banned got no sensitive content back (their only
> probe-path 200s were an empty `wp-config.php` response and login pages).
> It also blocks late (after roughly 60 requests) and adds an LLM
> dependency, a service and a `CAP_NET_ADMIN` nftables table.
>
> **Use instead:** static nginx rules plus a fail2ban jail on 403/444
> refusals — see the Trellis `nginx-includes/all/block-sensitive-files.conf.j2`
> pattern (`return 444` for `wp-config*`, `debug.log` and dump/backup
> extensions, on top of h5bp's `protect-system-files.conf`) and a jail with
> `maxretry` ≈ 10 per 10 minutes on `(403|444)` responses.
>
> **Retiring it on a server:** set `birgitte_enabled: false` in group_vars
> (that only stops the role from running), then on the host
> `systemctl disable --now birgitte` and `nft delete table inet birgitte`
> (stop the service first; deleting the table lifts every active block).
> The role stays installable at its last tag for anyone who wants it.

Ansible role that installs [Birgitte](https://github.com/imagewize/birgitte) —
an AI sentry for nginx access logs — on **Roots Trellis** servers. Published to
Ansible Galaxy as **`imagewize.birgitte`** (repo: `imagewize/birgitte-ansible-role`).

> **Scope:** built for Roots Trellis servers (Ubuntu 24.04, per-site nginx logs
> under `{{ www_root }}/<site>/logs/`, ferm firewall, `ip_whitelist`). On
> other hosts it may not work out of the box — the Birgitte agent itself is
> generic, but this role's defaults (log-path derivation, allowlist, nftables
> coexistence with ferm) assume a Trellis layout.

The role creates an unprivileged `birgitte` user (in `adm` + the web group
`www-data`, so it can read both `/var/log/nginx` and per-site
`/srv/www/<site>/logs/access.log` at 0640),
installs the birgitte package via pip, renders `/etc/birgitte/config.yaml`,
creates the HMAC key (`0600`), installs the systemd unit, and enables + starts
the service. Optionally installs Ollama + `ministral-3:3b` for on-box verdicts
(`birgitte_local_model`), or a LiteLLM proxy running as a separate
`birgitte-proxy` user for api/hybrid modes so the agent can never read the
upstream API key.

By default it tails one `access.log` per Trellis site
(`{{ www_root }}/<site>/logs/access.log`, derived from `wordpress_sites`).

## Usage in Trellis

`galaxy.yml` in your Trellis directory (pinned `src:` + `version:` tag, so it
installs with or without the Galaxy index):

```yaml
roles:
  - name: imagewize.birgitte
    src: https://github.com/imagewize/birgitte-ansible-role
    version: <release tag>   # latest: see the Release badge above
```

```bash
ansible-galaxy install -r galaxy.yml
```

`server.yml`:

```yaml
  roles:
    # ... existing Trellis roles ...
    - { role: imagewize.birgitte, when: birgitte_enabled | default(false), tags: [birgitte] }
```

`group_vars/production/birgitte.yml` (secrets via `ansible-vault`) — minimal;
the role defaults handle log paths (per-site from `wordpress_sites`), the
allowlist (`ip_whitelist`), local Ollama verdict model, and dry-run nftables:

```yaml
birgitte_enabled: true
birgitte_hmac_key: !vault |
  $ANSIBLE_VAULT;...
birgitte_webhook_url: !vault |
  $ANSIBLE_VAULT;...
# api/hybrid only:
# birgitte_gateway_mode: hybrid
# birgitte_install_proxy: true
# birgitte_proxy_api_key: !vault |
#   $ANSIBLE_VAULT;...
```

## Choosing the verdict model

Two ways to run the verdict model; the agent talks to a localhost URL either
way and the sanitizer runs in both (hashed IPs, no cookies, bodies or queries).

| | Local model (default) | Mistral API (lightweight server) |
|---|---|---|
| Use when | the box has 4 GB+ **free** RAM | small box, or you want RAM left for PHP/MariaDB |
| Extra RAM | ~2.5-3 GB while the model is loaded (Ollama unloads it after 5 min idle, but on a busy site it is resident most of the time) | none (agent < 300 MB + a small proxy) |
| Key | none | Mistral API key, held only by the `birgitte-proxy` user (0600) |
| Data leaves the box | no | sanitized batches only |

**Local** (needs role >= v1.0.0; this is the default, nothing to set):

```yaml
birgitte_enabled: true
birgitte_gateway_mode: local
birgitte_local_model: true        # installs Ollama + pulls ministral-3:3b
```

**Mistral API** (needs role >= v1.2.0):

```yaml
birgitte_enabled: true
birgitte_gateway_mode: api
birgitte_local_model: false       # no Ollama, no model pull
birgitte_install_proxy: true      # LiteLLM proxy; the agent never sees the key
birgitte_api_model: ministral-8b                   # alias the agent sends
birgitte_proxy_upstream_model: mistral/ministral-8b-latest   # check Mistral's current model list
birgitte_proxy_upstream_base: ""                   # empty = Mistral's own endpoint
birgitte_proxy_api_key: !vault |
  $ANSIBLE_VAULT;...
birgitte_api_price_per_million_tokens: <price>     # from Mistral's pricing page, for the cost report
birgitte_spend_cap_usd_monthly: 10
birgitte_spend_cap_action: warn                    # or fail-open: stop api calls once the cap is passed
```

The agent counts its own tokens and estimated cost (`birgitte usage --config
/etc/birgitte/config.yaml`, totals in `birgitte_usage_file`). These are
estimates; the provider key's own limit stays the hard cap.

> **On Trellis, prefer the nginx proxy** ([below](#lighter-proxy-nginx-instead-of-litellm)).
> The LiteLLM proxy is pip-installed into the system Python, and on Ubuntu/Debian
> `litellm[proxy]` needs a newer PyYAML than the apt-managed `python3-yaml`, so the
> install fails with `Cannot uninstall PyYAML ... The package was installed by
> debian` (seen on Trellis, Ubuntu 24.04). The nginx proxy needs no pip install,
> no extra service and no extra RAM, and Trellis already runs nginx. Use LiteLLM
> only if you need model aliasing or a non-OpenAI-compatible provider.

Put the Mistral recipe in `group_vars/production/birgitte.yml` for small
servers and keep the local one for boxes with headroom; the two can differ per
environment. `birgitte_gateway_mode: hybrid` (local first, API for uncertain
batches) needs both the model and the proxy, so it only suits larger boxes.
The provision stops if `birgitte_install_proxy` is true and
`birgitte_proxy_api_key` is empty.

### Lighter proxy: nginx instead of LiteLLM

nginx is already on every Trellis server, so it can do the proxy's one job
(add the `Authorization` header) without another Python service:

```yaml
birgitte_install_proxy: true
birgitte_proxy_type: nginx
birgitte_api_model: ministral-8b-latest   # the provider's real model id, no alias
birgitte_nginx_upstream: https://api.mistral.ai   # default; any OpenAI-compatible origin
birgitte_proxy_api_key: !vault |
  $ANSIBLE_VAULT;...
```

Define `birgitte_proxy_api_key` from a **top-level** vault variable in
`group_vars/<env>/vault.yml`, e.g. `vault_birgitte_proxy_api_key` referenced as
`birgitte_proxy_api_key: "{{ vault_birgitte_proxy_api_key }}"`. Do not nest it
under `vault_wordpress_sites.<site>.env` next to the other keys: it then resolves
to empty (the provision stops with the hidden "refuse an API proxy without an
upstream key" assertion) and Trellis would also write it into the site's `.env`.

The role writes `sites-enabled/birgitte-proxy.conf` (root, 0600): a server block
on `127.0.0.1:4000` that accepts only `POST /chat/completions`, forwards it to
`<upstream>/v1/chat/completions` with TLS verification on, replaces any
client-supplied `Authorization` header, and returns 404 for everything else.
It runs `nginx -t` and removes the file again if the test fails, so a bad
render never breaks the next nginx reload. Trade-offs: no model aliasing or
provider translation (OpenAI-compatible APIs only, such as Mistral), and
`nginx -T` prints the key, so treat its output as secret. Use `litellm` (the
default) if you need those.

**Check the proxy after provisioning.** Send one tiny request through the
loopback listener on the server (about 20 tokens of upstream quota); the proxy
adds the key, so the request carries none:

```bash
ssh web@<host> "curl -s -m 30 -w '\nHTTP %{http_code}\n' -X POST \
  http://127.0.0.1:4000/chat/completions -H 'Content-Type: application/json' \
  -d '{\"model\":\"<birgitte_api_model>\",\"messages\":[{\"role\":\"user\",\"content\":\"ping\"}],\"max_tokens\":5}'"
```

`HTTP 200` with a completion means the key and model id work. `401` means the
key is wrong or empty; `404` or a model error means `birgitte_api_model` is not
a real id for the upstream. With `litellm` the same call works, using the alias
in `birgitte_api_model`.

### Checking the agent

```bash
# Is it running? Works as the Trellis `web` user, no sudo needed.
ssh web@<host> 'systemctl status birgitte --no-pager'

# What is it doing? The journal needs a user in `adm` or `systemd-journal`,
# or sudo. The `web` user sees "-- No entries --" here even when the agent is
# logging, so a blank result does not mean it is quiet.
ssh <sudo-user>@<host> 'sudo journalctl -u birgitte -n 50 --no-pager'
ssh <sudo-user>@<host> 'sudo journalctl -u birgitte -f'
```

`active (running)` with a stable start time and a small memory figure (around
13 MB when idle) is healthy; a start time that keeps resetting means a restart
loop, and the journal says why. `/etc/birgitte` and `/var/lib/birgitte` are
`0750` and not readable by `web`, so inspect config and state with sudo.
`birgitte --help` lists the CLI (`check`, `replay`, `score`, `judge`, `enforce`,
`tail`); `birgitte check --config /etc/birgitte/config.yaml` validates the
rendered config. While `birgitte_enforcement_mode` is `dry-run` the agent logs
verdicts but blocks nothing.

**Prove the whole pipeline once after provisioning** (safe in `dry-run`). Follow
the verdict and enforcement events on the server, keeping the noisy per-request
lines out:

```bash
sudo journalctl -u birgitte -f | grep -E '"type":"(verdict|enforcement)"'
```

Then, from another machine, send five scanner-looking requests (use your site):

```bash
for p in "/admin/config.php?id=1'%20OR%20'1'='1" "/wp-login.php?x=1%20UNION%20SELECT%201,2,3" \
         "/phpmyadmin/index.php" "/.env" "/admin/config.php?id=2'%20AND%20SLEEP(5)--"; do
  curl -s -o /dev/null -A 'sqlmap/1.7.5' "https://<site>$p"
done
```

About a minute later (the triage window) the journal should show a `verdict`
(`"verdict":"block"`) and an `enforcement` event with `"mode":"dry-run"` and a
`would_run` nftables command, and `sudo tail /var/lib/birgitte/audit.log` should
hold the same entry. `birgitte enforce --action list` reports "no firewall
state" in dry-run; that is expected. Offenders in the verdict are hashed
(`h:...`); the enforcement event carries the real address. On a dual-stack
client curl may use IPv6 while "what is my IP" reports IPv4, so read the address
from the logged request lines. If your address is on `ip_whitelist` it is
spared and you will see no enforcement. Details, expected output and
troubleshooting: [OPERATIONS.md](https://github.com/imagewize/birgitte/blob/main/docs/OPERATIONS.md)
in the agent repo.

### Tuning triage: skip signals fail2ban already covers

On Trellis, fail2ban bans wp-login brute force at six hits and nginx returns 444
on xmlrpc. Birgitte would still flag three wp-login hits (and spend a verdict
call on them), so you can tell it to ignore those mild signals (needs birgitte
>= 0.5.0):

```yaml
birgitte_triage_ignore_mild_paths: [wp-login, xmlrpc]
```

Names: `wp-login`, `xmlrpc`, `phpmyadmin`, `admin-probe`, `php-probe`,
`injection`. Critical paths (`.env`, `.git`, `wp-config`, ...) are never
ignored. Default is empty (unchanged behaviour).

### Securing the proxy

- The agent only talks to a loopback URL and sends no auth header, so the
  proxy has no master key (adding one would force the agent to hold a secret).
  Instead the proxy binds to `birgitte_proxy_bind` (default `127.0.0.1`;
  LiteLLM would otherwise listen on all interfaces) and the role refuses any
  non-loopback value.
- The upstream key sits in `/etc/birgitte/litellm.yaml`, mode 0600, owned by
  the `birgitte-proxy` user; the `birgitte` agent user cannot read it.
- (LiteLLM) The proxy unit runs with `NoNewPrivileges`, `ProtectSystem=full`,
  `ProtectHome`, `PrivateDevices` and restricted address families.
- Anything else running on the same host as a local user can still call the
  proxy on loopback. Keep untrusted code off the box, and keep the provider-side
  spend limit and `birgitte_spend_cap_usd_monthly` as the backstop.
- Check after provisioning: `ss -ltnp | grep 4000` must show `127.0.0.1:4000`.

## Allowlist and this server's own IPs

`birgitte_allowlist_ips` (default: Trellis `ip_whitelist`) lists addresses that are
never blocked. birgitte itself only protects loopback and private ranges, so in
**live** mode a server that requests `.env`/`.git` over its own public address
(a health check, a self-scan) would block itself for the TTL. Since v1.7.0 the role
adds the host's own IPv4/IPv6 addresses (Ansible facts) to the rendered allowlist and
prints which ones in the run output. Set `birgitte_allowlist_self: false` to opt out.
Add your own home or VPN IPs to `birgitte_allowlist_ips` yourself; the role cannot
know them.

## Key variables

See `defaults/main.yml` — every `config.yaml` section is templated from a
`birgitte_*` var. Enforcement starts in `dry-run`; flip to `live` only after
the attack-replay verification in birgitte's `docs/ROADMAP.md` (Phase 4).

The birgitte package source defaults to the git repo **pinned to a release tag**
(`birgitte_pip_spec`, see `defaults/main.yml`); switch it to `birgitte==<version>`
once the package is on PyPI. The rendered config is validated with
`birgitte check` before it replaces the live one, so a bad value fails the
provision instead of crash-looping the service.

### Email alerts (birgitte >= 0.5.3)

Alerts and the daily/weekly digest are emailed through the server's own MTA —
no external service, key, or account. On Trellis servers the `msmtp` role
installs `msmtp-mta`, so `/usr/sbin/sendmail` already relays via
`mail_smtp_server`; the role therefore defaults `birgitte_alert_email_to` to
`mail_admin` and `birgitte_alert_email_from` to `birgitte@<mail_hostname>`
(msmtp's `allow_from_override` carries the From). Severity gate:
`birgitte_alert_email_min_severity` (default `high`); rate limit:
`birgitte_alert_rate_limit_per_minute`; digest: `birgitte_alert_digest`.

```yaml
# group_vars/production/birgitte.yml — nothing needed beyond defaults on a
# stock Trellis server (mail_admin + msmtp are already set in mail.yml)
# group_vars/development/birgitte.yml — dev uses the mailpit catcher instead
# of the prod relay:
birgitte_alert_email_sendmail_path: "{{ mailpit_install_dir | default('/opt/mailpit') }}/mailpit sendmail"
# then read the mail at http://<dev-vm>:8025 (needs birgitte >= 0.5.4: earlier
# versions cannot run a sendmail_path that carries arguments)
```

### Webhook alerts (birgitte >= 0.6.0)

Slack, Telegram or a generic JSON endpoint get the same severity-gated,
rate-limited events as email. Setting the vault var `birgitte_webhook_url`
turns it on (`birgitte_webhook_enabled` follows it); the URL must be https and
is never logged by birgitte.

```yaml
birgitte_webhook_url: !vault |        # Slack incoming webhook, or for Telegram
  $ANSIBLE_VAULT;...                  # https://api.telegram.org/bot<TOKEN>/sendMessage
birgitte_webhook_kind: slack          # slack | telegram | generic
birgitte_webhook_min_severity: high
# birgitte_webhook_chat_id: "123456"  # telegram only, required for that kind
```

The text carries the one-line event summary, which for enforcement events
includes the offending IP. Leave dev without a URL (the default): dev alerts go
to mailpit by email only.

### Upgrading from role v1.0.0 (birgitte 0.1 → 0.2)

- Delete `birgitte_strip_cookies`, `birgitte_drop_bodies`, `birgitte_fail_open`
  and `birgitte_onnx_model_path` from your group_vars — the role now stops with
  an explanation if they are still set.
- New optional vars: `birgitte_protect_private_ranges` (true),
  `birgitte_min_confidence` (0.7), `birgitte_fallback_min_ip_score` (1.5).
- Gateway URLs must be loopback (`127.0.0.1`/`localhost`); a remote model goes
  behind the local proxy.

## Verify after a run

```bash
# note: this trellis CLI wants options BEFORE the environment argument
trellis provision --tags birgitte production
systemctl status birgitte
journalctl -u birgitte -n 50
# seed an attack line, wait one triage window, then check the audit log:
echo '198.51.100.99 - - [x] "GET /.env HTTP/1.1" 404 1 "-" "sqlmap/1.7.5"' >> /srv/www/example.com/logs/access.log
```

## License

MIT
