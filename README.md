# Chronicity (free)

Interval timer: Time Master (many timers, groups, speed, random intervals, presets) and Tabata. One web page (`www/index.html`, no build step) wrapped for Android with Capacitor 7.

## Get an APK
1. Push this repo to GitHub (branch `main`).
2. Actions -> "Build alpha APK" runs on every push. Download the `chronicity-alpha-apk` artifact (a debug-signed APK) from the run page.
3. To publish it as a release download, tag a version: `git tag v0.2.0 && git push --tags`.
4. Install on the phone (allow installs from your browser/files app), allow notifications, and set battery to Unrestricted so timers keep running with the screen off.

## Web version
Actions -> "Deploy web app" publishes `www/` to GitHub Pages (enable Pages with source "GitHub Actions"). On iPhone, open the page in Safari and Add to Home Screen.

## Layout
- `www/` the app (`index.html`, `playtest.html`, manifest, service worker, icons)
- `native/android/` Java copied into the generated Android project by `scripts/patch_android.py`
- `assets/` icon sources for `capacitor-assets`
- `.github/workflows/` APK build and Pages deploy
- `HANDOFF.md` project notes and test status

Local build: `npm install && npx cap add android && python3 scripts/patch_android.py && npx capacitor-assets generate --android && npx cap sync android && cd android && ./gradlew assembleDebug`
