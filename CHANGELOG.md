# Changelog

Role versions are git tags (`vX.Y.Z`); the agent package pin lives in
`defaults/main.yml` as `birgitte_pip_spec`.

## v1.8.0 — 2026-12-07

### Added

- `birgitte_alert_ip_cooldown_seconds` (default `86400`, `0` = off): renders
  `alerts.ip_cooldown_seconds`, so a scanner returning after its block expires
  does not re-alert for 24 h. Pins birgitte to v0.7.0.

## v1.7.1 — 2026-12-07

### Changed

- Pin birgitte to v0.6.2: one alert per incident. A verdict followed by enforcement
  is no longer emailed or sent to the webhook separately, so a block produces one
  email instead of two. No new role variables.

## v1.7.0 — 2026-12-06

### Added

- `birgitte_allowlist_self` (default `true`): the rendered allowlist now also holds
  this host's own non-loopback, non-link-local IPv4/IPv6 addresses, and the run
  prints which were added. birgitte only auto-protects loopback and private ranges,
  so on production the server's own IPv6 was flagged (tool UA, `.env`/`.git`) and
  would have been blocked from itself in live mode. Skipped when
  `birgitte_allowlist_ips` is a string; set `false` to opt out.

## v1.6.3 — 2026-12-06

### Changed

- Pins birgitte `v0.6.1`: alert emails are now a readable summary (headline,
  fact table, would-run command) with the raw event JSON kept at the bottom.

## v1.6.2 — 2026-12-05

### Fixed

- The nginx proxy block used a literal host in `proxy_pass`, which nginx resolves
  at startup. When DNS was down during a restart, nginx refused to start
  (`host not found in upstream "api.mistral.ai"`) and every site on the box went
  down (imagewize.com, 2026-12-05). The upstream is now set through a variable
  with a `resolver`, so it is looked up per request. New var
  `birgitte_nginx_resolver` (default `127.0.0.53 valid=30s ipv6=off`).

## v1.6.1 — 2026-12-05

### Fixed

- v1.6.0 put `diff: false` inside the `template` module's arguments, which
  Ansible rejects (`Unsupported parameters for (ansible.legacy.copy) module:
  diff`), so the config render task failed on every provision. It is now a task
  keyword, as intended. Skip v1.6.0.

## v1.6.0 — 2026-12-05

### Added

- Webhook alerting (birgitte >= 0.6.0; pins `v0.6.0`): `alerts.webhook.*` is
  rendered from new vars `birgitte_webhook_{enabled,kind,min_severity,chat_id,timeout_s}`.
  `birgitte_webhook_enabled` follows `birgitte_webhook_url`, so setting the vault
  URL turns Slack/Telegram/generic alerts on and an empty URL (the default)
  leaves them off. Production-only by convention; dev stays email to mailpit.

### Changed

- The config render task sets `diff: false` so `-v --diff` runs do not print the
  webhook URL (a secret; a Telegram bot token is in the path).
- Template header comment now says where the webhook URL actually lives
  (vault var rendered into the `root:birgitte 0640` config).

## v1.5.1 — 2026-12-05

### Fixed

- Pins birgitte `v0.5.4`. With 0.5.3 the documented dev override
  `birgitte_alert_email_sendmail_path: "{{ mailpit_install_dir }}/mailpit sendmail"`
  failed (`No such file or directory`) because the value was run as a single
  path, and mailpit's sendmail also rejects the `-oi` flag; no dev alert mail
  was delivered. birgitte 0.5.4 splits the value shell-style and omits `-oi`
  for mailpit. Production (`/usr/sbin/sendmail`) is unaffected. Dev needs
  >= 0.5.4 for the mailpit override to deliver.

## v1.5.0 — 2026-12-05

### Added

- `alerts.email.*` is rendered into the managed `config.yaml` (birgitte >= 0.5.3,
  Phase 5 email alerting): plain-text alerts (severity gate + rate limit) and
  the daily/weekly digest go through the server's own MTA via
  `birgitte_alert_email_sendmail_path` (default `/usr/sbin/sendmail` — on
  Trellis servers that is msmtp-mta from the msmtp role, relaying via
  `mail_smtp_server`). No external service, key, or account.
- Defaults follow the project's mail conventions: `birgitte_alert_email_to`
  defaults to `mail_admin`, `birgitte_alert_email_from` to
  `birgitte@{{ mail_hostname }}`, `min_severity: high`,
  `subject_prefix: "[birgitte]"`; rate limit `birgitte_alert_rate_limit_per_minute`,
  digest `birgitte_alert_digest: daily`. Dev environments override
  `birgitte_alert_email_sendmail_path` to mailpit's sendmail (see the site
  repo's `group_vars/development/birgitte.yml`) so dev alerts land in the
  local mailpit catcher, not the prod relay.
- Pins birgitte `v0.5.3`. Rendering the `alerts.email` block is safe even while
  an older birgitte is pinned: `birgitte check` accepts unknown keys, so the
  block is ignored until the pin moves.

## v1.4.2 — 2026-12-05

- Pins birgitte v0.5.2 (audit `ip_reasons` merged per signal; already-blocked
  IPs are not re-judged every window).

## v1.4.1 — 2026-12-05

- Pins birgitte v0.5.1 (`--version` read from package metadata, no drift).

## v1.4.0 — 2026-12-05

- Pins birgitte v0.5.0 (blocks drop web ports 80/443 only, so SSH stays
  reachable; `birgitte_triage_ignore_mild_paths`).

## v1.3.0 — 2026-12-04

- Pins birgitte v0.3.0 (runtime usage tracking, `birgitte usage`, spend-cap
  settings).

## v1.2.2 — 2026-12-04

- Restart birgitte when the installed package changes.
