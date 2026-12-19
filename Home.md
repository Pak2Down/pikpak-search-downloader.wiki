# PikPak SD v1.0 — Official Wiki

Welcome to the official documentation for **PikPak SD v1.0** (`Pak2Down/pikpak-search-downloader`), a lightweight Windows 10/11 (64-bit) companion utility that combines multi-source public share-link & magnet discovery with high-speed **8 to 16 simultaneous file** batch downloading powered by PikPak's cloud caching engine.

> **Latest Release:** Download **`PikPak-SD-v1.0-win64.zip`** from the [GitHub Releases](https://github.com/Pak2Down/pikpak-search-downloader/releases) page.

## Core Capabilities

- **Multi-Source Discovery:** Searches `Google → Bing → DuckDuckGo` plus **Cloud Magnet** (`Knaben`, `Torrents-CSV`, `APIBay` — ticked by default).
- **Direct Link & Magnet Paste:** Paste any `https://mypikpak.com/s/...`, `magnet:?xt=urn:btih:...`, or 40-character `InfoHash` directly into the search bar.
- **8–16x Parallel Downloads:** Free accounts download **1 file** at a time; **PikPak VIP** accounts auto-boost to **8 simultaneous files** (adjustable **1–16** in Settings / `parallel_downloads` in `config.json`).
- **Segmented HTTP Range Acceleration:** Splits large files (8 MB+) across multiple concurrent HTTP Range streams with block-level resume and automatic retry backoff.
- **Auto Cloud Cleanup:** Deletes temporary restored/cached files after downloading to protect your 6 GB Free quota, plus a **1-Click Empty Trash** tool in Settings.
- **Bilingual UI:** Switch anytime between **English** (default) and **中文** via the top bar (`🌐 EN / 中文`).

## Documentation Index

- **[Installation and Setup](Installation-and-Setup)** — Download `PikPak-SD-v1.0-win64.zip`, sign in with password or `access_token`, and configure `config.json`.
- **[Features and Workflows](Features-and-Workflows)** — Search, Cloud Drive (`All Files`, `Trash`), Download Queue, multi-select, sorting, and right-click menus.
- **[Troubleshooting and FAQ](Troubleshooting-and-FAQ)** — CAPTCHA workarounds, `logs/app.log` diagnostics, daily 20 GB free-limit guard, and Windows Defender tips.

## Useful Links

- **Free PikPak Account (6 GB Cloud):** [Create Free Account](https://mypikpak.com/drive/activity/invited?invitation-code=33284309) (`Code: 33284309`)
- **Upgrade to PikPak VIP (10 TB + 8–16x Boost):** [PikPak Premium](https://mypikpak.com/drive/payment?invitation-code=33284309)
- **Creators & Affiliates (+10% Bonus):** [PikPak Referral Program Pro](https://mypikpak.com/referral/intro?invite_code=tB582s9e)
- **Web Search Directory:** [pikpaklinks.stream](https://pikpaklinks.stream)
- **Report Issues:** [GitHub Issues](https://github.com/Pak2Down/pikpak-search-downloader/issues)