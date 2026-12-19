# Installation and Setup Guide

This guide walks you through installing and running **PikPak Search Downloader** on Windows.

## System Requirements

- **Operating System:** Windows 10 or Windows 11 (64-bit recommended)
- **Internet Connection:** Stable broadband connection for querying and resolving PikPak links
- **Disk Space:** ~100 MB free space

## Step 1: Download the Latest Release

1. Go to the [Releases page](https://github.com/Pak2Down/pikpak-search-downloader/releases).
2. Download the latest archive (`.zip`) or executable (`.exe`).
3. If you downloaded a `.zip` file, extract it to a simple folder path without special characters (for example, `C:\Tools\PikPak-Search-Downloader`).

## Step 2: Run the Application

1. Open the extracted folder.
2. Double-click the executable to launch **PikPak Search Downloader**.
3. If Windows SmartScreen displays **"Windows protected your PC"**:
   - Click **More info**.
   - Click **Run anyway**.

*(This warning is common for unsigned open-source or indie desktop apps distributed via GitHub.)*

## Step 3: Running from Source (Optional)

If you prefer running the Python source code directly:

```bash
git clone [https://github.com/Pak2Down/pikpak-search-downloader.git](https://github.com/Pak2Down/pikpak-search-downloader.git)
cd pikpak-search-downloader
pip install -r requirements.txt