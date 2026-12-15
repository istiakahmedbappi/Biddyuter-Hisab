# বিদ্যুতের হিসাব — Android app for Google Play

Package name: **com.sesbd.bidyuterhisab** (permanent once published)
Targets Android 16 (API 36), runs on Android 7.0+. The whole web app is bundled inside, so it works offline.

## 1. Add these files to the Biddyuter-Hisab GitHub repo
Upload, keeping the folders as they are:
- `android/` (the app project)
- `.github/workflows/android-app.yml` (the build)
- `privacy.html` (privacy policy page; after upload it is live at
  https://istiakahmedbappi.github.io/Biddyuter-Hisab/privacy.html)

Your website keeps working exactly as before. Every app build copies the repo's current `index.html` into the app, so update the site first, then build the app.

## 2. Add the signing key as repo secrets
GitHub repo → Settings → Secrets and variables → Actions → New repository secret. Add the four secrets listed in `upload-key-secrets.txt`:
KEYSTORE_BASE64, KEYSTORE_PASSWORD, KEY_ALIAS, KEY_PASSWORD.
Keep `upload-key.jks` and the passwords backed up privately. Never upload them to the repo.

## 3. Build
GitHub repo → Actions → "Build Android app" → Run workflow. In about 5–8 minutes, open the finished run and download the artifact:
- `app-release.aab` → upload to Google Play
- `app-debug.apk` → install on your own phone to test first

Each build gets a higher version code automatically.

## 4. Google Play Console
1. Create a developer account at play.google.com/console (one-time US$25 fee, identity check).
2. Create app → name "বিদ্যুতের হিসাব", free, app.
3. Fill in the store listing from `store-listing.txt`, and upload the icon, feature graphic and screenshots.
4. App content: privacy policy URL, Data safety ("No data collected"), Ads: No, Content rating questionnaire, Target audience.
5. Personal accounts created after 13 Nov 2023: start a **Closed testing** track, upload the .aab, add at least 12 testers (Gmail addresses) and keep them opted in for 14 days in a row. Then apply for production access.
6. Accept Play App Signing when asked (Google keeps the final app key; yours is only the upload key, which can be reset if lost).

## Updating the app later
Change `index.html` → push → run the workflow again → upload the new .aab to the same track.
