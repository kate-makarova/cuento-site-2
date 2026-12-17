---
title: Backup & Restore
nav_order: 4
---

<p class="docs-lead">Cuento backs up your database to Google Drive automatically on a configurable schedule. Backups are plain SQL dumps — readable, restorable without any special tooling, and pruned automatically so your Drive stays tidy.</p>

## How it works

The backup scheduler runs in the background inside the Cuento process. Every hour it checks whether a backup is due based on your frequency setting. When one is due it runs `mysqldump` with `--single-transaction` and uploads the resulting `.sql` file to a **Cuento Backups** folder in your Google Drive. Files are named `backup_YYYY-MM-DD_HH-MM-SS.sql`. After each upload the scheduler prunes old backups, keeping only the newest N files you configured.

Backups require three things in the admin panel: a **Client ID**, a **Client Secret**, and a **Refresh Token** from a Google OAuth2 application you own. The steps below walk through obtaining all three.

---

## Step 1 — Create a Google Cloud project

1. Go to [console.cloud.google.com](https://console.cloud.google.com/) and sign in with the Google account that will own the Drive storage.
2. Click the project selector at the top → **New Project**. Name it anything (e.g. `cuento-backup`).
3. With the new project selected, go to **APIs & Services → Library**.
4. Search for **Google Drive API** and click **Enable**.

---

## Step 2 — Create OAuth 2.0 credentials

1. In the same project, go to **APIs & Services → Credentials**.
2. Click **Create Credentials → OAuth client ID**.
3. If prompted to configure a consent screen first:
   - Choose **External** (or **Internal** if this is a Google Workspace account).
   - Fill in the required App name and support email fields. You do not need to add scopes.
4. Back on the credential creation screen, set **Application type** to **Web application** and give it any name.
5. Under **Authorized redirect URIs**, click **Add URI** and enter exactly `https://developers.google.com/oauthplayground` (no trailing slash). The OAuth Playground in Step 3 needs this address. Click **Create**.
6. A dialog shows your **Client ID** and **Client Secret**. Copy both — you will need them shortly.
7. Publish the app: go to **OAuth consent screen** (shown as **Google Auth Platform** in newer consoles) → **Audience** and click **Publish app**, so that its status is **In production**.

> **Do not leave the app in Testing.** While an External app is in Testing, Google lets only its test users sign in, and its refresh tokens expire after 7 days: backups would work for a week and then fail. Publishing does not require Google's verification when you only use the app with your own account. Internal (Workspace) apps have no Testing status and need no publishing.

---

## Step 3 — Get a refresh token

Cuento uses a long-lived refresh token so it can upload backups without manual re-authentication. The easiest way to get one is the Google OAuth2 Playground:

1. Open [developers.google.com/oauthplayground](https://developers.google.com/oauthplayground/).
2. Click the gear icon (⚙) in the top-right corner.
3. Check **Use your own OAuth credentials** and paste your **Client ID** and **Client Secret** from Step 2.
4. In the left column, find **Drive API v3** and select the scope `https://www.googleapis.com/auth/drive`. Click **Authorize APIs**.
5. A Google sign-in flow opens. Sign in with the same account that owns the Cloud project. Google warns that it **hasn't verified this app**: click **Advanced → Go to (your app name)**, then allow access to your Drive.
6. Click **Exchange authorization code for tokens**.
7. Copy the **Refresh token** from the response. It starts with `1//`.

> **Keep this token secret.** Anyone with the client ID, client secret, and refresh token can read and write your Drive.

### Troubleshooting

- **Error 400: redirect_uri_mismatch** — the OAuth client is not a **Web application**, or `https://developers.google.com/oauthplayground` is missing from its **Authorized redirect URIs** (check for a trailing slash). A newly added URI can take a few minutes to start working.
- **Access blocked: the app has not completed the Google verification process** — the app is still in Testing and your account is not one of its test users. Publish the app (Step 2, item 7).
- **Backups stopped after about a week, with `invalid_grant` in the logs** — the refresh token was issued while the app was in Testing and has expired. Publish the app, get a new refresh token (Step 3), and paste it into the admin panel. Tokens issued after publishing do not expire on their own.

---

## Step 4 — Configure backups in the admin panel

Navigate to **Admin → Backup**. Enter the values you collected:

| Field | Value |
|---|---|
| **Client ID** | From Step 2 |
| **Client Secret** | From Step 2 |
| **Refresh Token** | From Step 3 |
| **Folder ID** | Leave blank to use an auto-created **Cuento Backups** folder, or paste a specific Drive folder ID |
| **Frequency** | `daily`, `weekly`, or `monthly` |
| **Keep** | Number of backup files to retain (oldest are deleted after each new upload) |
| **Enabled** | Toggle to start the scheduler |

Click **Save settings**. To verify the connection immediately, click **Run backup now** — a backup should appear in the list within a few seconds.

---

## Downloading a backup

The admin panel lists all backups in your Drive folder with their timestamps. Click any entry to download the `.sql` file directly to your computer.

---

## Restoring from a backup

### While the forum is running

If the forum is accessible, you can restore from the admin panel:

1. Go to **Admin → Backup → Restore**.
2. Upload a `.sql` file (downloaded from Drive or from a manual export).
3. The backend pipes the file through `mysql` and returns when the import completes.

**Warning:** this overwrites the live database. All data since the backup was taken will be lost.

This is meant for the forum's own backups. To load a dump from the Cuento platform, use the CLI below: platform dumps contain triggers that only the CLI prepares for your database.

<h3 id="restore-cli">With the CLI (self-hosted forums)</h3>

The Cuento CLI (version 2.5.0 or newer) restores a database dump, a [forum files](#forum-files) archive, or both, whether or not the forum is running:

1. Download the `.sql` file (from Google Drive, the admin panel or the platform's **Platform Backups** page).
2. Run the CLI, choose your project and **15. Restore from backup**, and give the path to the dump. Leave the files archive empty to restore only the database.
3. The CLI checks the file on your computer, shows what it will replace and asks before going ahead.

The forum is offline while it restores: the CLI stops the backend, loads the dump and starts the backend again, even if a step fails. Without the menu, run:

```bash
cuento-cli restore --project NAME --dump backup_2026-01-01_12-00-00.sql            # check only
cuento-cli restore --project NAME --dump backup_2026-01-01_12-00-00.sql --apply    # restore
```

After a restore, run **Update** with the migration if the dump comes from an older Cuento version, and run **Set superuser**: user IDs come from the dump. Rebuild search in **Admin → Search**. Everyone has to log in again.

### Manual import via SSH

If you prefer to do it yourself:

```bash
# Copy the backup to the server
scp backup_2026-01-01_12-00-00.sql user@your-server:/tmp/

# SSH in and run the import
ssh user@your-server
mysql -u <db_user> -p<db_password> <db_name> < /tmp/backup_2026-01-01_12-00-00.sql
```

---

## Manual export (no Google Drive)

If you want a one-off SQL dump without configuring Google Drive, the admin panel has an **Export now** button in **Admin → Backup**. It downloads a fresh `mysqldump` output directly to your browser.

---

<h2 id="forum-files">Forum files</h2>

The SQL backup holds the forum's data but not its uploaded files. To move a forum to another server, take an archive of the files as well: go to **Admin → Backup → Forum Files**. Only the forum's root administrator (superuser) sees this section.

The archive is a `.tar.gz` with:

- the stylesheets `main_style.css` and `custom_style.css`, with their earlier versions;
- `favicon.ico`;
- the `assets/`, `reactions/` and `avatars/` folders.

Files that come with Cuento itself are not included.

1. Click **Generate archive**. Large forums can take a few minutes; the page shows the progress and updates by itself.
2. When it is ready, the section shows when the archive was made and its size. Click **Download archive**.

The archive stays on the server, in a folder that is never published on the web, until you replace it with **Regenerate**. While a new archive is being made, the previous one stays available; if making it fails, the previous one is kept and the section shows the reason.

The archive only holds the files that existed when it was made. When it is more than 24 hours old, the section suggests regenerating it before you download it.

### Restoring the files

- **On the Cuento platform:** upload the archive as the forum files when you create the forum with **Import an existing forum**, together with the SQL backup.
- **On your own server:** use the CLI's **15. Restore from backup** and give the path to the files archive, or to both the archive and the SQL backup to move a whole forum at once. See [With the CLI](#restore-cli) above. Files with the same names are replaced, other files are kept, and avatars go wherever your backend keeps them.

  ```bash
  cuento-cli restore --project NAME --dump backup.sql --files files_2026-01-01_12-00-00.tar.gz --apply
  ```

On a self-hosted server you can also make the same archive without the admin panel: `cuento-cli download-files --project NAME` saves it to your computer.
