# Shadow releases — public APK + version.json only

This repo holds **only** the built APK and `version.json` — no
source code. The Shadow game on your phone reads `version.json`
from here (on launch and every 5 minutes while playing) to offer
updates. The APK is published here by GitHub Actions from the
private `shadow` repo on every successful build.

- Latest APK: https://github.com/loveaisamim-web/shadow-releases/releases/download/latest/shadow-release.apk
- Version info: version.json in this repo
