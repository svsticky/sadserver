# Vaultwarden

Self-hosted, security-hardened [Vaultwarden](https://github.com/dani-garcia/vaultwarden) password manager for Sticky, hosted at `vault.svsticky.nl` (staging: `vault.dev.svsticky.nl`).

## Purpose

This Vaultwarden instance is Sticky's central platform for **securely sharing association credentials with active members**—specifically **committees**, **workgroups**, and the **Board**—driven by Sticky's **Tavern (Koala)** member management system and **Keycloak** SSO:

- **Committee & Workgroup Access (Annual Rotation)**: Each active committee or workgroup maps to a dedicated Vaultwarden **Group** and **Collection** with access permissions configured in Tavern (`readOnly`, `hidePasswords`, `manage`). Members gain access for the duration of their committee year (~1 year) and are automatically offboarded when the next year's committees take over.
- **Board as Vault Owners**: Current Board members in Tavern are automatically assigned the Vaultwarden Organization **Owner** role and rotated automatically during the annual Board handover.
- **Strictly Closed System**: Public self-registration (`SIGNUPS_ALLOWED=false`) and unsolicited SSO self-registration (`SSO_SIGNUPS_ALLOWED=false`) are disabled. Only explicitly invited/provisioned committee, workgroup, and board members can obtain an account.
- **Automated Onboarding**: Designed to support automated onboarding from Tavern (Invite -> Keycloak SSO login + Master Password setup -> automated `bw confirm org-member` cryptographic confirmation so new committee members immediately receive access to their committee's collection).

## Security & Operations Highlights

- **Defense-in-Depth `/admin`**: Protected by Sticky's `oauth2-proxy-admin` (Keycloak `is_admin=true`) **plus** an Argon2id `ADMIN_TOKEN`, Nginx rate limiting, and Fail2ban.
- **Hardened Container**: Pinned image, non-root execution, read-only root filesystem, `cap_drop: ALL`, `no-new-privileges`, and `127.0.0.1`-only port binding (never bypassing UFW).
- **Zero-Trust Encrypted Backups**: Automated every 6 hours to AWS S3 (`backup-vaultwarden.timer`), combining an atomic PostgreSQL dump (`pg_dump --format=custom`) and `/var/lib/vaultwarden/data` (RSA keys, attachments, sends), encrypted client-side with an `age` public key so the server never holds the decryption key. Vaultwarden lives under `/var/lib/vaultwarden` (outside `/var/www`) so secrets are never leaked into the unencrypted `websites` backup.

## Deployment Caveats

Before running this role on a fresh host:

1. Ensure DNS records for `vault.svsticky.nl` / `vault.dev.svsticky.nl` exist.
2. Create the confidential `vaultwarden` OIDC client in Keycloak (redirect URI: `https://vault.<domain>/identity/connect/oidc-signin`) and ensure `https://vault.<domain>/oauth2/callback` is permitted on the `oauth2_proxy` client.
3. Add the `secret_vaultwarden` item to the appropriate Bitwarden secrets folder (`staging` / `production`).
4. Create the `backup-vaultwarden.service` check in Healthchecks.io (6h period).
5. To bootstrap the single **Study Association Sticky** Organization for the first time, temporarily set `vaultwarden_config.org_creation_users` to a Board member's email, have the Board create the organization (holding the **Owner** role), then set it back to `"none"`.

For the complete setup checklist, Tavern synchronization architecture, backup/restore DR runbook, and upgrade procedure, see [`docs/vaultwarden.md`](../../../docs/vaultwarden.md).
