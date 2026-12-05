# AGENTS.md — Birgitte Ansible role (`imagewize.birgitte`)

House rules for working on this role. The role installs the `birgitte` agent
(github.com/imagewize/birgitte) onto Trellis-managed servers: unprivileged
user in `adm`, pip install of the package, HMAC key at 0600, config +
systemd unit, and either an Ollama local model or a LiteLLM proxy for
api/hybrid gateway modes. It is consumed through the Trellis `galaxy.yml`
(pinned `src:` + `version:`) — never vendored into a Trellis repo.

## Layout

```
meta/        role_name birgitte, namespace imagewize, MIT
defaults/    every config var; log paths default to per-site
             {{ www_root }}/<site>/logs/access.log from wordpress_sites;
             allowlist defaults to ip_whitelist
tasks/       user/dirs/pip/key/config/unit/enable + local_model.yml +
             proxy.yml (LiteLLM) + nginx_proxy.yml (birgitte_proxy_type: nginx)
templates/   config.yaml.j2, birgitte.service.j2, litellm proxy unit+config,
             nginx-proxy.conf.j2
handlers/    restart birgitte, restart litellm proxy, reload nginx for birgitte
```

## Rules

- Secrets only via vault vars (`birgitte_hmac_key`, `birgitte_webhook_url`,
  `birgitte_proxy_api_key`) — never in defaults or templates; defaults stay
  `""` (empty HMAC key = the role generates and persists one at 0600).
- The verdict proxy (LiteLLM or nginx) must listen on loopback only: the agent
  sends no auth header, so exposing it lets anyone reach the upstream quota.
  `birgitte_proxy_bind` is asserted loopback; the nginx block binds 127.0.0.1.
- Keep Trellis conventions: email alerting reuses the project's mail setup —
  `birgitte_alert_email_to` defaults to `mail_admin`, `from` to
  `birgitte@<mail_hostname>`, and `sendmail_path` to `/usr/sbin/sendmail`
  (msmtp-mta from the msmtp role relays via `mail_smtp_server`). Per-env
  override for dev: mailpit's sendmail. Never add a second mail relay config.
- Keep Trellis conventions: derive log paths from `wordpress_sites` when
  `birgitte_log_paths` is empty; allowlist from `ip_whitelist`.
- The systemd unit stays hardened (`NoNewPrivileges`, `ProtectSystem=strict`,
  read-only FS except the state dir). The only capability granted is
  `CAP_NET_ADMIN` (ambient + bounding set) so live mode can manage the
  agent's own `inet birgitte` nftables table.
- `birgitte_enforcement_mode` ships as `dry-run`; flipping a server to `live`
  is a per-environment group_vars decision, only after the on-server attack
  replay passes.
- Every variable in `defaults/main.yml` must map to a key the agent actually
  reads (see birgitte's `tests/test_config_keys.py`); the rendered config is
  checked with `birgitte check` via `validate:`. `birgitte_pip_spec` pins a
  release tag, never `main`.
- The role installs the `nftables` package when
  `birgitte_enforcement_target == 'nftables'`.

## Testing

Render check (no server needed): render `templates/config.yaml.j2` and
`templates/birgitte.service.j2` with jinja2, `yaml.safe_load` the config.

Real test: in a Trellis project on a feature branch (on this machine:
`~/code/imagewize.com`, trellis dir on `main`; wiring merged in imagewize.com#410), wire
`galaxy.yml` (pinned entry) + a guarded role line in BOTH `server.yml` and
`dev.yml` (`when: birgitte_enabled | default(false)`, tags `[birgitte]`) +
`group_vars/all/birgitte.yml` (vault placeholders) and enable it for the
environment you test. Then, from the trellis dir:

```
trellis provision --tags birgitte development   # options BEFORE the env arg
```

The trellis CLI rejects `provision development --tags …` with "too many
arguments". The same CLI takes no positional env on `vault` either — edit the
vault file by path: `trellis vault edit -f group_vars/production/vault.yml`
(e.g. to add `vault_birgitte_proxy_api_key` for api mode). It installs the
galaxy roles into `vendor/roles` itself (`trellis galaxy install` refreshes
them; a stale vendored copy is how old role vars go missing), and with Lima
it generates the inventory at `.trellis/lima/inventory` — don't hand-edit
`hosts/development` for Lima VMs.

Verify in the VM (`trellis vm shell <project>` from the site dir):
`systemctl status birgitte`, `journalctl -u birgitte --no-pager | tail`, seed
an attack line into a site `access.log`, then check `/var/lib/birgitte/audit.log`
for the dry-run enforcement action.

## Publishing

Push `main` + tag (e.g. `v1.0.0`), then import on galaxy.ansible.com →
Galaxy role `imagewize.birgitte`. Afterwards Trellis `galaxy.yml` entries can
use `src: imagewize.birgitte` instead of the git URL.

GitHub releases: the release title is always the tag itself (`v1.2.0`, not
"v1.2.0: summary"); put the summary in the release notes. The README install
example uses a `<release tag>` placeholder and badges, so a release needs no README bump.
