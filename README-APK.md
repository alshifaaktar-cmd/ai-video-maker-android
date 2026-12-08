# AI ভিডিও মেকার — Android APK Build Guide

Package ID: com.aivideomaker.studio
Hosted App URL: https://ais-dev-t2m4l3y5gyxg3q4of4kxux-120323332473.asia-northeast1.run.app

## Option 1: Fastest Zero-Setup APK (PWABuilder)
1. Open https://www.pwabuilder.com
2. Paste your live app URL: https://ais-dev-t2m4l3y5gyxg3q4of4kxux-120323332473.asia-northeast1.run.app
3. Click **Start** -> **Package for Stores** -> **Android** -> **Download Package**.
4. Extract and install the generated `.apk` on your Android phone.

## Option 2: GitHub Actions Cloud APK Build (recommended)
1. Create a new GitHub repository and upload the contents of this ZIP (not the ZIP file itself).
2. Open the **Actions** tab -> Run **Build Android APK**.
3. Wait for the workflow to finish successfully, then download `app-release-apk` from the completed workflow artifacts.
4. Extract the artifact and install the `.apk` on your Android phone. If Android blocks it, allow installation from your browser/file manager in Android Settings.

## Option 3: Local Android Studio / Bubblewrap CLI
1. Install Node.js 20+ and Java 17.
2. Run:
   ```bash
   npm run twa:build
   ```
   Or with Capacitor:
   ```bash
   npm run cap:setup
   npm run cap:open
   ```


## Important notes
- This is a Trusted Web Activity wrapper around the hosted web app; it does not contain a standalone offline AI video-generation engine. An internet connection and the hosted website are required.
- The hosted URL and its AI-generation backend must remain available for the app to work.
- The GitHub workflow creates a temporary signing key with a demo password. Do not use that signing setup for a public Play Store release; create and securely store your own release keystore and passwords.
