# Profile Tabs for macOS

Use several accounts on the same website in one window. Each profile has its own browsing session, cookies, and site data. Name profiles, organize them into groups, and switch between them from the tab bar.

[Product website](https://maxai-6.github.io/profile-tabs/) · [Downloads and release notes](https://github.com/maxai-6/profile-tabs/releases/latest)

## Install

Download the arm64 DMG for Apple Silicon or the x86_64 DMG for Intel. Quit Profile Tabs if it is open, then open the disk image and drag Profile Tabs into Applications.

These builds are not notarized by Apple, so macOS may say “Profile Tabs” Not Opened. Choose **Done** (not Move to Trash), then run this in Terminal:

```bash
xattr -dr com.apple.quarantine "/Applications/Profile Tabs.app" && open "/Applications/Profile Tabs.app"
```

The command removes the download block macOS puts on the app and opens it. Repeat it after installing each new version, and use it only for DMGs from the official releases. Without Terminal, open **System Settings → Privacy & Security** and choose **Open Anyway** for Profile Tabs.

## Update

From version 0.3.3 onward, open **Settings → Updates → Check for Updates**. Choose **Install and Restart** when an update is ready. The app verifies the publisher signature before installation. The accompanying .sig files are for the updater.
