# English Trainer — releases

Public OTA release channel for the English Trainer Android app
(`com.englishtrainer.app`). This repository contains only:

- `latest.json` — OTA manifest read by the app
  (`https://raw.githubusercontent.com/Atomscar/english-trainer-releases/main/latest.json`)
- GitHub Releases with signed APK assets

No source code, no signing key, no secrets live here. The app verifies the
APK size, SHA-256, package name, versionCode and signing certificate before
opening the system installer. Android always asks the user to confirm the
install.

Current OTA release: **v0.2.1** (versionCode 3, Android 7.0+).
Note: v0.1.0 had no OTA mechanism and must be updated to v0.2.0 manually
once; v0.2.0 and later update themselves through this channel.
