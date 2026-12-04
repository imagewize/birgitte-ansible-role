# birgitte-ansible-role

Ansible role that installs [birgitte](https://github.com/jasperfrumau/birgitte) —
an AI sentry for nginx access logs — on Roots Trellis servers. Published to
Ansible Galaxy as **`imagewize.birgitte`** (repo: `imagewize/birgitte-ansible-role`).

The role creates an unprivileged `birgitte` user (in `adm` for log reads),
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
    version: v1.0.0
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

`group_vars/production/birgitte.yml` (secrets via `ansible-vault`):

```yaml
birgitte_enabled: true
birgitte_gateway_mode: local        # local | api | hybrid
birgitte_local_model: true          # install ollama + pull ministral-3:3b
birgitte_enforcement_mode: dry-run  # dry-run | live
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

`birgitte_allowlist_ips` defaults to Trellis' `ip_whitelist`, so operator IPs
are never blocked.

## Key variables

See `defaults/main.yml` — every `config.yaml` section is templated from a
`birgitte_*` var. Enforcement starts in `dry-run`; flip to `live` only after
the attack-replay verification in birgitte's `docs/ROADMAP.md` (Phase 4).

The birgitte package source defaults to the git repo
(`birgitte_pip_spec`); switch it to `birgitte` once the package is on PyPI.

## Verify after a run

```bash
trellis provision --tags birgitte production
systemctl status birgitte
journalctl -u birgitte -n 50
# seed an attack line, wait one triage window:
echo '198.51.100.99 - - [x] "GET /.env HTTP/1.1" 404 1 "-" "sqlmap/1.7.5"' >> /srv/www/example.com/logs/access.log
```

## License

MIT
