MUSLIM LIFE ANDROID PROJECT
===========================

This is a Capacitor Android project source prepared from the interactive HTML preview.

WHAT IS INCLUDED
- www/index.html: the single-file interactive Muslim Life interface
- package.json: Capacitor dependencies
- capacitor.config.json: Android app identity
- .github/workflows/build-apk.yml: cloud workflow to build a debug APK

IMPORTANT LIMITATIONS
- This is a wrapper/build-ready prototype, not a completed production Islamic app.
- The preview contains sample prayer times and sample religious content. Do not use sample prayer times for worship.
- Quran, complete verified Hadith/Dua/Azkar libraries, live prayer times, actual compass sensor, background Azan/notifications, offline downloads, and full Urdu/Arabic localization still need implementation and testing.
- The generated debug APK is for testing. A Play Store release needs signing and release preparation.

MOBILE-ONLY APK BUILD (GitHub Actions)
1. On your phone, create/sign in to a GitHub account at https://github.com.
2. Create a new repository named muslim-life-android. Choose Public or Private.
3. Download and extract this ZIP using ZArchiver.
4. In the GitHub repository page, use Add file > Upload files. Upload the extracted project contents (including the hidden .github folder if your upload method allows it). If GitHub mobile web hides .github, use the browser's Desktop site mode or GitHub's web upload page.
5. Commit the files to the main branch.
6. Open the repository's Actions tab. Select "Build Muslim Life Android APK", then "Run workflow" if it has not started automatically.
7. Wait for the workflow to finish successfully.
8. Open the completed workflow run, scroll to Artifacts, and download "Muslim-Life-debug-APK".
9. Extract the artifact ZIP and install app-debug.apk on your Android phone. Allow installation from that source if Android asks.

IF BUILD FAILS
Open the failed Actions run and copy the red error section. Share it here; I can help fix the project.

APP ID
com.muslimlife.app

DISPLAY NAME
Muslim Life
