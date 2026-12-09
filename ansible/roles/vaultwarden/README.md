# Vaultwarden

Self-hosted, hardened [Vaultwarden](https://github.com/dani-garcia/vaultwarden) instance at `vault.svsticky.nl` (staging: `vault.dev.svsticky.nl`).

Runs as a pinned non-root Docker container backed by host PostgreSQL under `/var/lib/vaultwarden` (outside `/var/www`). `/admin` is protected by `oauth2-proxy-admin`, an Argon2id `ADMIN_TOKEN`, Nginx rate limiting, and Fail2ban; encrypted `age` backups run every 6 hours to S3 in production.

## Before deploying

1. Configure Keycloak OIDC (`vaultwarden` confidential client + `oauth2_proxy` redirect URI).
2. Add the `secret_vaultwarden` item to the `staging` / `production` Bitwarden folder.
3. Add the `backup-vaultwarden.service` check in Healthchecks.io (production).
4. On a fresh instance, temporarily set `vaultwarden_config.org_creation_users` to a Board email so the Board can create the **Study Association Sticky** Organization, then revert it to `"none"`.

See [`docs/vaultwarden.md`](../../../docs/vaultwarden.md) for the full setup checklist, backup/restore and upgrade runbooks, and Tavern integration details.
