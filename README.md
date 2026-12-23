# Sleepy Runners — update host

Permanent free update hosting for the Sleepy Runners Android app.
Files live in this GitHub repo; stable URLs below never change.

## Live now (verified 2026-12-23)

- Update manifest (jsDelivr CDN, CORS *):
  https://cdn.jsdelivr.net/gh/keliiyak/pump-fun-runners@main/version.json
- Update manifest (backup, raw GitHub, CORS *):
  https://raw.githubusercontent.com/keliiyak/pump-fun-runners/main/version.json
- App page file (same repo): index.html
- APK: Google Drive direct-download link stored in version.json `apkUrl`.

After pushing a new version.json, purge the CDN cache once:
https://purge.jsdelivr.net/gh/keliiyak/pump-fun-runners@main/version.json

## Pending one-time step (Cory, ~30 seconds)

GitHub Pages is not enabled on this repo yet, so
https://keliiyak.github.io/pump-fun-runners/ returns 404.
Enable it once: github.com/keliiyak/pump-fun-runners -> Settings -> Pages ->
Build and deployment -> Source: Deploy from a branch -> Branch: main / (root) -> Save.
The files are already in place; the site (and the nicer app-page URL) goes live
on its own after that. A gh-pages branch also exists as a fallback source.

## Known limit

The binary APK cannot be pushed through Muse's GitHub connection
(text-only snapshot pushes; the file API call exceeds argument limits at ~165 KB base64).
For a permanent GitHub APK URL, upload the stable-named Sleepy-Runners.apk as a Release asset
on github.com, then set version.json `apkUrl` to the release download URL.
