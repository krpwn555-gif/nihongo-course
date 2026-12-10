# 日本語コース — Installable Phone App (PWA)

## Publish with GitHub Pages
1. Create a **Public** GitHub repository, for example `nihongo-course`.
2. Upload the **contents** of this folder to the repository root: `index.html`, `manifest.webmanifest`, `sw.js`, `icons/` and `README.md`. Do not upload only the ZIP.
3. Go to **Settings → Pages → Build and deployment → Deploy from a branch**.
4. Select `main`, `/ (root)`, then **Save**.
5. Wait for deployment, then visit `https://YOUR-USERNAME.github.io/nihongo-course/`.

## Install on Android
Open the HTTPS website in Chrome. Tap the browser menu → **Install app** or **Add to Home screen** (wording depends on browser). Confirm.

## Install on iPhone
Open the HTTPS website in Safari. Tap **Share** → **Add to Home Screen** → **Add**. Depending on iOS version, the option may appear under a menu. The app opens from the home-screen icon.

## Notes
- Lessons and local progress are stored on the current device using localStorage. Clearing website data or changing phones can erase local progress unless you use the application's progress export/import feature.
- Firebase cloud login/sync is disabled in the source HTML (`firebase: null`). Enabling it requires your own Firebase project, authorized domains, and appropriate security rules; GitHub Pages alone does not provide user accounts or a backend.
- Lessons and interface files are cached for offline access after the first successful visit. Google Fonts, browser speech recognition, and some text-to-speech voices may require internet or device support.
- Microphone permission is required for speaking exercises; recognition support varies by browser and iOS/Android version.
- When updating, replace `index.html` and change the cache version in `sw.js` (e.g. `nihongo-course-v2`) to help installed devices refresh.
- This is a PWA, not a native APK or iOS App Store package.
