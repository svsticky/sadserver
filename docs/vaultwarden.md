# Vaultwarden

Self-hosted Bitwarden-compatible password manager for Study Association Sticky (`vault.svsticky.nl` / staging: `vault.dev.svsticky.nl`).

All shared association credentials live in a single Organization (**`Study Association Sticky`**) with closed registration (`SIGNUPS_ALLOWED=false`, `SSO_SIGNUPS_ALLOWED=false`), Keycloak SSO-only human logins (`SSO_ONLY=true`), and `/admin` protected by `oauth2-proxy-admin` + an Argon2id token.

> [!WARNING]
> `sadserver`'s `bw_plugin.py` fetches infrastructure secrets via the Bitwarden CLI. Always keep an external/offline break-glass copy of `sadserver`'s bootstrap credentials so recovering `sadserver` does not become a circular dependency.

## Initial Setup

DNS and TLS (`vault.svsticky.nl` / `vault.dev.svsticky.nl`) are handled automatically by wildcard DNS, `websites.yml`, and Certbot. Complete steps 1–5 for each environment (`staging` and `production`).

### 1. Configure Keycloak OIDC

In the Sticky Keycloak realm:

- **Existing `oauth2_proxy` client** (protects `/admin`): ensure `https://vault.<domain>/oauth2/callback` is in **Valid Redirect URIs**.
- **New `vaultwarden` client**:
  - **Client authentication**: `ON` (confidential)
  - **Standard flow**: `ON`, **PKCE Code Challenge Method**: `S256`
  - **Valid Redirect URI**: `https://vault.<domain>/identity/connect/oidc-signin`
  - **Token claims**: include `email` and `email_verified` (`true`)

### 2. Add `secret_vaultwarden` in Bitwarden

In both the `staging` and `production` Bitwarden folders used by `sadserver`, create an item named **`secret_vaultwarden`** with these custom fields:

| Field | How to generate / obtain |
| --- | --- |
| `postgres_password` | `openssl rand -base64 32` |
| `admin_token` | `docker run --rm -it ghcr.io/dani-garcia/vaultwarden:1.37.5 /vaultwarden hash` — store the `$argon2id$...` hash here and keep the plaintext passphrase in IT Crowd's vault |
| `sso_client_id` | Keycloak `vaultwarden` client ID |
| `sso_client_secret` | Keycloak `vaultwarden` client secret |
| `smtp_username` | Mailgun SMTP username (`smtp.eu.mailgun.org:587`) for `vault@svsticky.nl` / `vault@dev.svsticky.nl` |
| `smtp_password` | Mailgun SMTP password |
| `backup_age_public_key` | Run `age-keygen -o vaultwarden-backup.key` locally; store **only the `age1...` public key** here and keep `vaultwarden-backup.key` offline in IT Crowd break-glass storage (**never copy it to `sadserver`**) |

> [!NOTE]
> Vaultwarden requires SMTP (not the Mailgun HTTP API). Mailgun SMTP is configured by default; to use Sticky's IP-allowlisted Google Workspace relay (`smtp-relay.gmail.com:587`) instead, update `smtp_host`/`smtp_from` in `ansible/roles/vaultwarden/vars/main.yml` and remove `SMTP_USERNAME`/`SMTP_PASSWORD` from `vaultwarden.env.j2` and `group_vars/*/vars.yml`.

### 3. Add Healthchecks.io Check (Production)

Under the existing `secret_healthchecks_io.ping_key`, create a check named **`backup-vaultwarden.service`** with a **6-hour** period and **1-hour** grace. *(Optional on staging, where `backup-vaultwarden.timer` is disabled.)*

### 4. Deploy

```bash
cd ansible
# Dry run:
./deploy.py --host=staging --tags certbot,vaultwarden,backups,logrotate,fail2ban --check

# Deploy (add --force when deploying a feature branch to staging):
./deploy.py --host=staging --tags certbot,vaultwarden,backups,logrotate,fail2ban
```

### 5. Bootstrap the Organization (One-Time)

1. Temporarily set `vaultwarden_config.org_creation_users` in `ansible/roles/vaultwarden/vars/main.yml` to a Board member's email and deploy with `--tags vaultwarden`.
2. Invite the Board member(s) via `https://vault.<domain>/admin`, have them sign in via Keycloak SSO, and create **`Study Association Sticky`** (giving the Board the `Owner` role).
3. Set `org_creation_users` back to `"none"` and re-deploy with `--tags vaultwarden`.

## Operations

### Backups

In production, `backup-vaultwarden.timer` runs every 6 hours (`00:00, 06:00, 12:00, 18:00 UTC`), dumps PostgreSQL and `/var/lib/vaultwarden/data`, encrypts the archive client-side with `age`, and uploads it to `s3://sticky-automatic-backups/vaultwarden/`. Vaultwarden lives under `/var/lib/vaultwarden` (outside `/var/www`) so secrets are never included in the unencrypted websites backup.

Manual backup:

```bash
cd ansible
./deploy.py --host=production --playbook playbooks/create-backup.yml
# Enter: vaultwarden
```

### Restore / DR Drill

Requires `age` installed locally. Decryption happens on your workstation so the private key never touches the server:

```bash
cd ansible
./deploy.py --host=staging --playbook playbooks/restore-vaultwarden.yml
```

You will be prompted for confirmation (`restore-vaultwarden`), S3 bucket (`sticky-automatic-backups` or `staging-sticky-automatic-backups`), backup filename (or `latest`), and the local path to `vaultwarden-backup.key`.

### Upgrading

1. Check the [Vaultwarden release notes](https://github.com/dani-garcia/vaultwarden/releases) for breaking changes or PostgreSQL migrations.
2. Trigger a manual backup first (`create-backup.yml` -> `vaultwarden`).
3. Bump `vaultwarden_config.version` in `ansible/roles/vaultwarden/vars/main.yml` and deploy to staging:
   ```bash
   cd ansible
   ./deploy.py --host=staging --tags vaultwarden
   ```
4. Verify container health (`docker ps`), SSO login, `/admin`, and Fail2ban, then deploy to production.

## Tavern Integration

Vaultwarden runs with `ORG_GROUPS_ENABLED=true` and `ORG_EVENTS_ENABLED=true` (365-day retention). Because upstream Vaultwarden does not implement SCIM—and Bitwarden's zero-knowledge model requires an existing org admin to wrap the org key for each new member—synchronization with Tavern uses a reconciliation worker:

| Tavern Property | Vaultwarden Mapping |
| --- | --- |
| `vaultwarden_enabled` | Provisions the group in Vaultwarden |
| Group name / slug | Matching **Group** + **Collection** (e.g. `Workgroup: ITCrowd`, `Committee: TuCo`) |
| Access level (`readOnly`, `hidePasswords`, `manage`) | Collection permission assigned to the Group |
| `is_board` | Org **`Owner`** role + Board collections (all other groups get **`User`** scoped to their collection) |
| Active term dates | Controls member invite, retention, and removal |

**Onboarding (Invite -> Accept -> Confirm):**

1. **Invite**: The sync worker invites new eligible members to the org with their target Group(s) and Role.
2. **Accept**: The member opens the invite email, signs in with Keycloak SSO, and sets a Master Password (generating their RSA keypair).
3. **Confirm**: A provisioning bot (Org `Admin`/`Owner`, authenticated via `bw login --apikey` + `bw unlock`, which remains permitted under `SSO_ONLY=true`) confirms `Accepted` active members so collections appear without manual admin clicks:
   ```bash
   bw confirm org-member <USER_UUID> --organizationid <ORG_UUID>
   ```

**Annual handover:**

- **Committees**: Outgoing members are removed from the Committee Group, and from the Organization if they belong to no other active Vaultwarden-enabled group.
- **Board**: Incoming Board members are promoted to Org **`Owner`** before outgoing members are demoted, ensuring an active Owner always exists.
- **Password rotation**: Revoking access prevents future reads but does not invalidate passwords departing members already viewed; rotate high-impact shared credentials during handovers (1-year audit history is kept via `ORG_EVENTS_ENABLED=true`).
