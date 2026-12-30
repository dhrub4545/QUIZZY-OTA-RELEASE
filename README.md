# QUIZZY OTA Release Repository

This repository hosts Quizzy Android APK releases and update metadata (`version.json`) so in-app OTA updates download directly from GitHub without consuming Vercel bandwidth or storage.

## How to Publish a New APK Update

1. Increment `expo.version` (e.g. `"2.1.5"`) and `expo.android.versionCode` (e.g. `10`) in `frontend/app.json`, then build your APK (`eas build -p android --profile preview`).
2. Create a new **GitHub Release** in this repository (e.g. tag `v2.1.5`) and attach your `.apk` file.
3. Update `version.json` on the `main` branch with:
   - `"version"`: `"2.1.5"`
   - `"versionCode"`: `10`
   - `"apkUrl"`: `"https://github.com/dhrub4545/QUIZZY-OTA-RELEASE/releases/download/v2.1.5/quizzy-v2.1.5.apk"`
   - `"releaseNotes"`: summary of changes
   - `"fileSizeBytes"`: APK file size in bytes (optional)
   - `"forceUpdate"`: `false` (set `true` for mandatory updates)

> **Note:** Even if `version.json` is not updated immediately, the app automatically falls back to the GitHub Releases API (`/releases/latest`) to detect the newest `.apk` asset.
