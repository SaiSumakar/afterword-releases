# Maintaining AfterWord releases

How to ship AfterWord to people who installed the APK from this repo. Commands run in the
**AfterWord** code repo unless a step says otherwise. Run EAS as `npx eas-cli@latest <command>`.

Every user's notes live **only on their phone**. Nearly every rule below protects that data.

---

## 1. First release (1.0.0)

1. **Check the code:**
   ```powershell
   npx expo-doctor
   npx expo lint
   npx tsc --noEmit
   ```
   Then run each `scripts/check-*.mjs` with `node`. Commit and push.
2. **Build:**
   ```powershell
   npx eas-cli@latest build -p android --profile release-apk
   ```
   On the first build, let EAS generate the keystore.
3. **Back up the signing key** (once, and keep it somewhere safe outside the PC):
   ```powershell
   npx eas-cli@latest credentials -p android
   ```
   Choose the `release-apk` / production build credentials, then download the keystore.
4. **Test it like a user:**
   - Export a backup in your dev build.
   - Uninstall the dev build. Dev and EAS builds are signed with different keys and can't replace each other.
   - Install the downloaded APK, then try:
     - scan or add a book
     - a note with two quotes, a photo and a voice clip
     - search
     - share text from Chrome to AfterWord
     - Settings → Send feedback
     - export and import a backup
5. **Publish** (in this repo, on GitHub):
   - Rename the file to exactly `AfterWord.apk`.
   - Releases → **Draft a new release** → tag `v1.0.0` → attach `AfterWord.apk` → **Publish**.
6. **Record the version code.** Set `latestVersionCode` in `app-config.json` to the **published APK's** version code, then commit and push. It matches every install, so nobody is prompted.
   - Find it on that build's page on expo.dev, or with `npx eas-cli@latest build:list --platform android --limit 3`.
   - `build:version:get` shows the newest number EAS handed out. A failed build also takes a number, so that can be higher than the published APK's, and every user would be told to update.
7. **Share the link:** `https://github.com/SaiSumakar/afterword-releases/releases/latest/download/AfterWord.apk`
   Tell people to allow "Install unknown apps", and to tap "Install anyway" if Play Protect warns.

---

## 2. Is my change JS-only or native?

| Change | Type |
|---|---|
| Screens, components, styles, logic, text, bundled images and fonts | **JS**: ship over the air (§3) |
| Database migrations (drizzle, in `src/infrastructure/database/migrations`) | **JS**, but read the migration rules in §5 |
| A package with native code, a config plugin, anything in `app.json` `plugins`, permissions, icon, splash, `android.package`, an Expo SDK upgrade, `npx expo install --fix` | **Native**: new APK (§4) |

**Check before every over-the-air update.** Pick the APK currently in users' hands:
```powershell
npx eas-cli@latest fingerprint:compare
```
- **Fingerprints match:** the update reaches those users.
- **They differ:** it's a native change. An over-the-air update would silently reach **nobody** on that APK.

---

## 3. JS-only change: over-the-air update

1. Run the checks from §1 step 1 and commit.
2. **Leave `"version"` in `app.json` alone.** It labels the APK, not the update.
3. **Try it on your own phone first.** Keep a `preview` build installed for this:
   ```powershell
   npx eas-cli@latest update --channel preview --platform android --message "Fix: quote order"
   ```
   Close and reopen AfterWord twice: the first launch downloads the update, the second runs it.
4. **Ship to users:**
   ```powershell
   npx eas-cli@latest update --channel production --platform android --message "Fix: quote order"
   ```
5. Users get it the same way: downloaded on one launch, used from the next.

**If an update breaks something:**
```powershell
npx eas-cli@latest update:rollback
```
That goes back to an earlier update, or to the code built into the APK.
`npx eas-cli@latest update:republish` re-publishes a specific earlier update; `update:list` shows their ids.
A rollback restores code, **not data**. See §5.

**Fixing users still on an older APK:** an update only reaches APKs with the same fingerprint.
1. To patch users who haven't installed the latest APK, check out the commit that APK was built from.
2. Apply the fix and publish from there.
3. Usually it's simpler to let the update prompt move them to the latest APK.

---

## 4. Native change: new APK

1. **Batch native changes.** Every APK release asks every user to reinstall. Prefer modules already in the app:
   - `expo-notifications`, `expo-speech-recognition`
   - `expo-share-intent`, `expo-application`
   - camera, audio, images, files, SQLite, haptics, sharing
2. **Raise the version:** bump `"version"` in `app.json` (`1.0.0` → `1.1.0`). EAS raises the version code by itself. Run the checks and commit.
3. **Test the upgrade path,** not just a fresh install:
   - Install the **current public APK** on your phone and add some notes.
   - Build a preview of the new version and install it **over** the old one:
     ```powershell
     npx eas-cli@latest build -p android --profile preview
     ```
   - Everything must still be there, and migrations must run cleanly.
4. **Build the release:**
   ```powershell
   npx eas-cli@latest build -p android --profile release-apk
   ```
5. **Publish:** a new GitHub release, tag `v1.1.0`, asset named exactly `AfterWord.apk`.
6. **Tell installed apps:**
   - In this repo's `app-config.json`, set `latestVersion` to `"1.1.0"`.
   - Set `latestVersionCode` to the new APK's version code, from its build page (not `build:version:get`; see §1 step 6). Commit and push.
   - Within about 5 minutes, every older install shows the "new version available" dialog once, asking users to export a backup first. A row stays in Settings until they update.
7. **After this, over-the-air updates only reach the new APK** (new fingerprint). Users who haven't updated stay on their old version until they install it.

---

## 5. Rules that protect users' data

- **Never lose the signing key** (§1 step 3).
  - Without it, no future APK installs over the old one, and users would have to uninstall, which deletes their notes.
  - Always build from the same EAS account and project.
- **Never change `android.package`** (`app.afterword`). Android treats a new package as a different app.
- **Database migrations are one-way.**
  - They run on the user's phone at launch.
  - Rolling back an update restores old code, not the old database. Old code must still work with a migrated database.
  - So keep migrations additive: new tables, and new columns that are nullable or have defaults.
  - Never rename or drop a column in the same release that stops using it. Stop using it first, remove it in a much later release.
  - Test every migration with the upgrade path (§4 step 3) before shipping it, even over the air.
- **Backups must keep importing.**
  - The format is versioned (`BACKUP_VERSION` in `backup-importer.ts`).
  - If you change what a backup holds, bump the version and add an upgrader, so older backups still import.
  - An older app refuses newer backups with "update the app first", which is intended.
- **`app-config.json` must stay valid JSON.** A broken file silently turns off the update prompt, and feedback goes to the address built into the app. Check it before pushing:
  ```powershell
  node -e "JSON.parse(require('fs').readFileSync('app-config.json','utf8')); console.log('ok')"
  ```
- **Keep this repo public, and the asset name `AfterWord.apk`.** The in-app download link and the config file depend on both.

---

## 6. Good to know

- **Environment variables:** `.env` never reaches EAS. Values live in EAS (`npx eas-cli@latest env:list --environment production`), and over-the-air updates use them too. Changing a value only reaches users through a new update or build.
- **The Google Books key is readable inside the APK.** Keep it restricted to the Books API, with billing off on its Google Cloud project.
- **Changing the feedback email:** edit `feedbackEmail` in `app-config.json` and push. No app update needed.
- **EAS free plan limits:** builds per month and update downloads have caps. Check usage on expo.dev before a busy release.
- **Feedback arrives by email,** with the app version in the subject. Ask for steps and a screen recording when a bug is unclear.
- **Moving to Google Play later:**
  1. When creating the app in the Play Console, choose to **use your existing signing key** and upload the EAS keystore. APK users can then switch to Play without uninstalling.
  2. Build with the `production` profile (an `.aab`).
  3. Set `downloadUrl` in `app-config.json` to the Play Store page and bump `latestVersionCode`, so APK users are sent to Play.
- **iOS:** not built yet.
  - Share-to-app is off for iOS (`disableIOS` in `app.json`). It needs a share extension and a `+native-intent.tsx` route.
  - The first iOS build is a native release anyway.
