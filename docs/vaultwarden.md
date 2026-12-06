# Vaultwarden Operations & Tavern Integration Guide

This document describes the purpose, initial setup, Keycloak SSO configuration, Tavern synchronization design, backup/restore procedures, and upgrade workflow for Study Association Sticky's self-hosted Vaultwarden instance (`vault.svsticky.nl` / `vault.dev.svsticky.nl`).

---

## 1. Purpose & Governance Model

Vaultwarden provides Sticky with an end-to-end encrypted, self-hosted Bitwarden-compatible password manager for **sharing association credentials across active committees, workgroups, and the Board**, backed by **Tavern** (also known as Koala, our member management system) and **Keycloak** (SSO):

- **Single Organization**: All shared association credentials live in one Vaultwarden Organization: **`Study Association Sticky`**.
- **Committees & Workgroups (1-Year Lifecycle)**: Each eligible Tavern committee or workgroup maps to a dedicated Vaultwarden **Group** and **Collection** (e.g. `Workgroup: ITCrowd`, `Committee: TuCo`, `Committee: MC2`). Members receive access for their active committee year and are automatically revoked when the next year's committees take over.
- **Board as Vault Owners**: Current Board members in Tavern automatically receive the Vaultwarden Organization **`Owner`** role (and Board collections).
- **Strictly Closed Registration**:
  - `SIGNUPS_ALLOWED=false` disables public account creation.
  - `SSO_SIGNUPS_ALLOWED=false` prevents arbitrary Sticky members from self-registering via Keycloak SSO.
  - `ORG_CREATION_USERS=none` prevents members from creating unmanaged organizations.
  - Only explicitly invited/provisioned committee, workgroup, and board members can obtain an account.

---

## 2. Initial Setup Checklist (Staging & Production)

Complete the following external prerequisites before deploying the `vaultwarden` role:

### 2.1 DNS

Create `A` and `AAAA` DNS records pointing to the target server:
- Staging: `vault.dev.svsticky.nl`
- Production: `vault.svsticky.nl`

### 2.2 Keycloak OIDC Configuration

Configure two items in the Sticky Keycloak realm (for both staging and production):

1. **Existing `oauth2_proxy` client** (protects `/admin`):
   - Verify `https://vault.svsticky.nl/oauth2/callback` (prod) / `https://vault.dev.svsticky.nl/oauth2/callback` (staging) is listed under **Valid Redirect URIs**.
2. **New `vaultwarden` client** (native Vaultwarden OIDC SSO):
   - **Client ID**: e.g. `vaultwarden`
   - **Client authentication**: `ON` (confidential)
   - **Standard flow**: `ON`
   - **PKCE Code Challenge Method**: `S256`
   - **Valid Redirect URIs**:
     - Production: `https://vault.svsticky.nl/identity/connect/oidc-signin`
     - Staging: `https://vault.dev.svsticky.nl/identity/connect/oidc-signin`
   - **Scopes / Claims**: Ensure `email` and `email_verified` (`true`) are included in the ID token / UserInfo response (Vaultwarden enforces `SSO_ALLOW_UNKNOWN_EMAIL_VERIFICATION=false`).

### 2.3 Generate Secrets

1. **PostgreSQL password**:
   ```bash
   openssl rand -base64 32
   ```
2. **Argon2id `ADMIN_TOKEN`** (never store a plaintext admin token in `vaultwarden.env`):
   ```bash
   docker run --rm -it ghcr.io/dani-garcia/vaultwarden:1.37.5 /vaultwarden hash
   ```
   Store the resulting `$argon2id$...` PHC string in `admin_token` below, and store the plaintext admin passphrase separately in the IT Crowd vault.
3. **Offline `age` backup keypair**:
   ```bash
   age-keygen -o vaultwarden-backup.key
   ```
   - Put **only the public key** (`age1...`) in Bitwarden (`backup_age_public_key`).
   - Store the **private key** (`vaultwarden-backup.key`) securely offline / in IT Crowd break-glass storage. **Never copy the private key onto `sadserver`.**
4. **Mailgun SMTP credentials**:
   Create Mailgun SMTP credentials for `vault@svsticky.nl` (prod) / `vault@dev.svsticky.nl` (staging) at `smtp.eu.mailgun.org:587`.

### 2.4 Bitwarden Secrets (`bw_plugin.py`)

In both the `staging` and `production` Bitwarden folders used by `sadserver`, create an item named **`secret_vaultwarden`** with these custom fields:

| Field Name | Description |
| --- | --- |
| `postgres_password` | PostgreSQL password for the `vaultwarden` role |
| `admin_token` | Argon2id PHC hash (`$argon2id$...`) for `/admin` |
| `sso_client_id` | Keycloak `vaultwarden` OIDC client ID |
| `sso_client_secret` | Keycloak `vaultwarden` OIDC client secret |
| `smtp_username` | Mailgun SMTP username |
| `smtp_password` | Mailgun SMTP password |
| `backup_age_public_key` | Offline-generated `age` public key (`age1...`) |

### 2.5 Healthchecks.io

Create a new check under the existing `secret_healthchecks_io.ping_key`:
- **Slug / Name**: `backup-vaultwarden.service`
- **Period**: 6 hours
- **Grace**: 1 hour

### 2.6 Deploy & Bootstrap the Organization

```bash
cd ansible
./deploy.py --host=staging -- --tags certbot,vaultwarden,backups,logrotate,fail2ban
```

To create the single **Study Association Sticky** Organization for the first time:
1. Temporarily set `vaultwarden_config.org_creation_users` in `ansible/roles/vaultwarden/vars/main.yml` to a Board member's email and deploy `--tags vaultwarden`.
2. Invite the Board member(s) via `https://vault.<domain>/admin`, onboard them via Keycloak SSO, and have the Board create the **`Study Association Sticky`** Organization (so the Board holds the **`Owner`** role from the start).
3. Set `vaultwarden_config.org_creation_users` back to `"none"` and re-deploy `--tags vaultwarden` so regular users can never create organizations.

---

## 3. Tavern <-> Vaultwarden Integration Architecture

Vaultwarden ships with `ORG_GROUPS_ENABLED=true`, `ORG_EVENTS_ENABLED=true` (`EVENTS_DAYS_RETAIN=365`), and native Keycloak OIDC SSO enabled out of the box.

Because upstream Vaultwarden does **not** implement SCIM v2 or Bitwarden Directory Connector—and because Bitwarden's zero-knowledge cryptography requires an existing Organization Admin to wrap the Organization Symmetric Key for each new user—automated synchronization is designed around a reconciliation worker between Tavern and Vaultwarden:

### 3.1 Group & Permission Mapping in Tavern

Each Tavern group (Committee, Workgroup, or Board) defines its desired Vaultwarden state:

| Tavern Group Property | Vaultwarden Mapping |
| --- | --- |
| `vaultwarden_enabled` | Whether the group is provisioned in Vaultwarden |
| Group Name / Slug | Vaultwarden **Group** + matching **Collection** |
| Access Level (`readOnly`, `hidePasswords`, `manage`) | Collection permission assigned to the Vaultwarden Group |
| Board flag (`is_board`) | Members automatically assigned Vaultwarden Org **`Owner`** role (all other committees/workgroups, including ITCrowd, get **`User`** access scoped only to their own collection) |
| Active Membership Dates (1-year committee term) | Determines whether the member is added, kept, or revoked during sync |

### 3.2 Automated 3-Step Zero-Knowledge Onboarding

Bitwarden/Vaultwarden enforces **Invite -> Accept -> Confirm**:

1. **Invite**: The sync worker detects a new member in an eligible Tavern group and invites their email to the Sticky Organization with their target Group(s) and Role (`User` for committees/workgroups including ITCrowd, `Owner` for Board).
2. **Accept & Key Generation**: The member opens their invite email, authenticates with **Keycloak SSO**, and chooses a local Master Password (enforced by `SSO_MASTER_PASSWORD_POLICY`). Their client generates their RSA keypair and uploads the public key.
3. **Automatic Cryptographic Confirmation**: A dedicated **Vaultwarden Provisioning Bot** account (an Org `Admin`/`Owner` managed by the Board/automation, authenticated non-interactively via `bw` CLI using API key / master password—which is why `SSO_ONLY=false` is preserved) periodically checks for members in `Accepted` state whose email matches an active Tavern membership and runs:
   ```bash
   bw confirm org-member <USER_UUID> --organizationid <ORG_UUID>
   ```
   This encrypts the Organization Symmetric Key with the member's RSA public key so their committee's Collection appears immediately with zero manual admin clicks.

### 3.3 Annual Committee Handover & Offboarding

When the new association year starts in Tavern:

- **Committee rotation**: Outgoing committee members are removed from the old Committee Group (immediately revoking Collection access). Members who no longer belong to any active Vaultwarden-enabled Tavern group are removed from the Organization (and can be disabled via `/admin`).
- **Board rotation**: Incoming Board members are automatically promoted to Org **`Owner`** (and added to Board collections) before outgoing Board members are demoted from Org **`Owner`** and removed from Board collections (ensuring at least one active Owner always exists).
- **Credential hygiene note**: Removing a user revokes future vault access, but departing members previously had access to cleartext passwords (unless `hidePasswords` was set). High-impact shared passwords should still be rotated during annual committee/board handovers; the 1-year Organization Event Log (`ORG_EVENTS_ENABLED=true`) provides full audit visibility.

---

## 4. Automated Backups & Disaster Recovery

### 4.1 How Backups Work

- **Schedule**: `backup-vaultwarden.timer` runs every 6 hours (`00:00, 06:00, 12:00, 18:00 UTC` + up to 15 min jitter) in production and pings Healthchecks.io (`backup-vaultwarden.service`).
- **Contents**:
  - Atomic PostgreSQL dump: `pg_dump --format=custom --no-owner --no-privileges vaultwarden`
  - `/var/lib/vaultwarden/data` (RSA signing keys `rsa_key.*`, `attachments/`, `sends/`, `config.json`), excluding regenerable `icon_cache/` and `tmp/`
  - `manifest.txt` with timestamp, hostname, and SHA-256 digest of the DB dump
- **Zero-Trust Encryption**: Compressed with `gzip -9` and encrypted client-side with `age -r <public_key>` before uploading to `s3://sticky-automatic-backups/vaultwarden/vaultwarden-YYYYMMDD-HHMMSS.tar.gz.age`.
- **Isolation**: Vaultwarden lives in `/var/lib/vaultwarden` (outside `/var/www`) so `.env` secrets, RSA keys, and attachments are never included in the unencrypted `websites` S3 backup.

### 4.2 Manual Backup

```bash
cd ansible
./deploy.py --host=production --playbook playbooks/create-backup.yml
# Enter: vaultwarden
```

### 4.3 Restoring a Backup (or Running a Staging DR Drill)

Use the dedicated restore playbook, which downloads the encrypted archive, decrypts it **locally on your workstation** (so the `age` private key never touches the server), and restores both PostgreSQL and `/var/lib/vaultwarden/data`:

```bash
cd ansible
./deploy.py --host=staging --playbook playbooks/restore-vaultwarden.yml
```

You will be prompted for:
1. Confirmation (`restore-vaultwarden`)
2. S3 bucket (`sticky-automatic-backups` or `staging-sticky-automatic-backups`)
3. Backup filename (or `latest`)
4. Local path to `vaultwarden-backup.key`

---

## 5. Upgrading Vaultwarden

Vaultwarden is pinned to an explicit version in `ansible/roles/vaultwarden/vars/main.yml` (`vaultwarden_config.version`).

1. Check the [Vaultwarden release notes](https://github.com/dani-garcia/vaultwarden/releases) for breaking changes or PostgreSQL migration notes.
2. Trigger a manual backup first (`backup-to-s3.sh vaultwarden`).
3. Update `vaultwarden_config.version` and deploy to **staging** first:
   ```bash
   cd ansible
   ./deploy.py --host=staging -- --tags vaultwarden
   ```
4. Verify container health (`docker ps`), SSO login, `/admin`, and Fail2ban, then deploy to **production**.

---

## 6. Break-Glass Warning (`bw_plugin.py`)

`sadserver`'s own Ansible deployment scripts (`ansible/plugins/vars/bw_plugin.py`) fetch infrastructure secrets via the Bitwarden CLI. **Do not store `sadserver`'s bootstrap credentials exclusively inside this self-hosted Vaultwarden instance** without an independent external/offline break-glass copy, otherwise recovering `sadserver` from a total outage becomes a circular dependency.
