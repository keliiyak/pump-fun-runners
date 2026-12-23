# Sleepy Runners — update host

Permanent free update hosting for the Sleepy Runners Android app via GitHub Pages.

- App page: https://keliiyak.github.io/pump-fun-runners/
- Update manifest: https://keliiyak.github.io/pump-fun-runners/version.json
- The APK itself is served from Google Drive (direct-download link inside version.json), because GitHub's file API cannot accept the binary APK through this connection.

To ship an update: bump `version` and `apkUrl` in version.json, and replace index.html with the newest build.
