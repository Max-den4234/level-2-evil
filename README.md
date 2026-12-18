# Level 2Evil

A dependency-free static landing page for the Level 2Evil app.

## Run locally

From this directory, start a static server:

```sh
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

The iOS download is served from `downloads/level-2evil-ios.ipa`. Replace that file
with a signed build before offering it for normal iOS installation. The Android
APK is served from `downloads/level-2evil-android.apk`.
