# Installation and Setup Guide

## Quick Start (Windows 64-bit)

No Python installation is required for the packaged release:

1. Download **`PikPak-SD-v1.0-win64.zip`** from the [GitHub Releases](https://github.com/Pak2Down/pikpak-search-downloader/releases) page.
2. Extract the `.zip` archive to any folder on your PC (avoid running directly inside the compressed archive).
3. Double-click **`PikPak-SD.exe`** to launch the app.
4. If Windows SmartScreen displays **"Windows protected your PC"**, click **More info** → **Run anyway**.

## Signing In (Password or Access Token)

You can sign in directly inside the app using your **Email / Phone + Password**.

If PikPak triggers a web image CAPTCHA on your IP address, use the **Access Token** method:
1. Log in on the [Official PikPak Website](https://mypikpak.com/en-US?invitation-code=33284309) in your browser.
2. Press `F12` → **Application** (Chrome/Edge) → **Local Storage** → `https://mypikpak.com`.
3. Copy your `access_token` (starts with `eyJ...`).
4. Paste it into the Email/Token field inside the app's **Sign-In** dialog.

## Configuration (`config.json`)

You can adjust settings from **⚙ Settings** in the app or by renaming `config.example.json` to `config.json`:

| Key | Purpose |
| :--- | :--- |
| `parallel_downloads` | Simultaneous file downloads (`1` to `16`; VIP defaults to `8`, Free uses `1`). |
| `daily_limit_gb` | Daily free-account download cap in GB (default `20`; set `0` to disable). |
| `skip_existing_files` | Skip files already complete on disk when retrying a partial folder (`false` to re-download). |
| Google API Key & CX | Optional Google Custom Search credentials (both required; otherwise Bing / DuckDuckGo / GitHub are used). |

> **Note on Google Custom Search JSON API:** Google's Custom Search JSON API is closed to new customers and scheduled to end on **2027-01-01**, so only existing API keys remain active.