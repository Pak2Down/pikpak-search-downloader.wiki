# Troubleshooting and FAQ

## Common Issues

### 1. Daily Free-Limit Reached (`Today: X / 20 GB`)
Free accounts show a live daily usage counter in the footer (gold at 80%, red at 100%). When the cap is reached, the app stops before restoring more shares while letting active downloads finish.
- Upgrade to [PikPak Premium](https://mypikpak.com/drive/payment?invitation-code=33284309) to remove the cap and unlock 8–16x parallel downloads, or adjust `daily_limit_gb` in `config.json` (`0` disables it).

### 2. Interrupted or Partial Folder (`⚠ Partial`)
- Dropped connections preserve `.part` files and resume via HTTP Range (`If-Range` checks for remote changes) with up to 4 automatic retries.
- If a server returns `503` / `429` / `502` / `504`, only the affected block retries with backoff and lowers concurrency automatically.
- Click **↻ Retry** on a partial folder to download only missing/failed files.

### 3. Resuming After Closing the App
Unfinished folders are automatically saved to **`queue_state.json`** and offered for resume the next time you launch `PikPak-SD.exe`.

### 4. Diagnostics & Bug Reports (`logs/app.log`)
Open **Settings → 📄 Open Log Folder** to view `logs/app.log` (rotating, 4 × 1 MB). Sensitive data (tokens, passwords, pass codes, signed-URL queries) is masked automatically, so you can safely attach it when opening a GitHub Issue.

### 5. CAPTCHA When Signing In
Use the **`access_token`** sign-in method documented in **[Installation and Setup](Installation-and-Setup#signing-in-password-or-access-token)**.

### 6. Windows Defender Warning
Packaged Windows executables are occasionally flagged as false positives. Confirm the file came from [GitHub Releases](https://github.com/Pak2Down/pikpak-search-downloader/releases) and add the extracted folder to Windows Security exclusions if needed.