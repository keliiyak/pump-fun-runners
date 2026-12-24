# Sleepy Runners — update host

Permanent free update hosting for the Sleepy Runners Android app.
Files live in this GitHub repo; stable URLs below never change.

## Live now (verified 2026-12-23)

- Update manifest (jsDelivr CDN, CORS *):
  https://cdn.jsdelivr.net/gh/keliiyak/pump-fun-runners@main/version.json
- Update manifest (backup, raw GitHub, CORS *):
  https://raw.githubusercontent.com/keliiyak/pump-fun-runners/main/version.json
- App page file (same repo): index.html
- APK (v32+, primary): the file `Sleepy-Runners.apk` in this repo's root,
  served by GitHub Pages at
  https://keliiyak.github.io/pump-fun-runners/Sleepy-Runners.apk
  and stored in version.json as `apkUrl`. Plain direct download —
  no sign-in, no interstitial.
- APK (backup only): Google Drive copy, stored in version.json as
  `apkFallbackUrl`. The app and the website's Get-the-app button
  check the direct file first and only fall back to Drive if the
  direct file is unreachable.

After pushing a new version.json, purge the CDN cache once:
https://purge.jsdelivr.net/gh/keliiyak/pump-fun-runners@main/version.json

## GitHub Pages

Pages is enabled and serves the `gh-pages` branch:
https://keliiyak.github.io/pump-fun-runners/ is live (page, version.json,
and Sleepy-Runners.apk once the binary is uploaded). Text files are
pushed to BOTH `main` and `gh-pages` on every release so the two
never drift.

## Known limit — the APK binary lands by hand, once per release

Muse's GitHub connection can only push UTF-8 text (snapshot pushes
reject binary files, and the file-API call hits OS argument limits
well below the APK's ~296 KB of base64). So the binary itself is
added to this repo through the GitHub website, once per release:
repo -> Add file -> Upload files -> drop `Sleepy-Runners.apk` ->
commit to BOTH `main` and `gh-pages` (Pages serves gh-pages).
Until the file is in the repo, the Pages APK URL returns 404 and
the app + website automatically use the Drive backup copy instead —
nothing breaks, the simple path just switches on when the file lands.
