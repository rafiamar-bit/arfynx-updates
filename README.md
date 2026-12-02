# ARFYNX DAW Bridge update feed

The app reads `latest.json` from this repo when it starts. If `version` is newer than the installed version, it shows an "Update available" message with a download button for the user's system.

## Publishing a new version
1. Upload the Windows zip and the macOS DMG to the site.
2. Edit `latest.json`: set `version`, `released`, `notes`, and the `windows` / `mac` links.
3. Commit. Users see the update the next time they open the app.
