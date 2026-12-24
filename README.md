# AfterWord

A free, offline reading journal for Android. Save thoughts, quotes, photos of pages and voice notes
from the books you read, and find them again in seconds. Your notes are stored on your phone. No
account, no server.

**[Website and screenshots](https://afterword-app.pages.dev)** |
**[Source code](https://github.com/SaiSumakar/AfterWord)**

## Download

**[Download the latest AfterWord.apk](https://github.com/SaiSumakar/afterword-releases/releases/latest/download/AfterWord.apk)**
for Android 7 or later. There is no iPhone version.

1. Open the link on your Android phone and download the file.
2. Open it. If Android asks, allow your browser to "Install unknown apps".
3. If Play Protect warns you, it's because AfterWord doesn't come from the Play Store. If you're happy
   to continue, choose **Install anyway**.

Updating: install the new APK over the old one. Your notes are kept. Exporting a backup first
(Settings → Export backup) is still a good idea.

## Feedback

In the app: Settings → Send feedback.

---

## For the maintainer

`app-config.json` is read by every installed app. Changes reach users within about 5 minutes, with
no app update needed.

| Field | What it does |
|---|---|
| `feedbackEmail` | Where "Send feedback" emails go. |
| `latestVersion` | Shown in the "new version available" prompt, e.g. `"1.1.0"`. |
| `latestVersionCode` | The new APK's version code (EAS build page, or `npx eas-cli@latest build:version:get -p android`). Apps with a lower code are prompted to update. `0` prompts nobody. |
| `downloadUrl` | Where "Download" goes. Point it at the Play Store page after moving to Play. |

### Releasing

See [MAINTAINING.md](MAINTAINING.md): the first release, over-the-air updates, new APKs, and the
rules that keep users' notes safe.
