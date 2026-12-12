# Photo, Video & Document Studio – Android APK (Capacitor)

## Option A: no installs (GitHub Actions)
1. Create a new GitHub repo and upload everything in this folder (keep .github/workflows/apk.yml).
2. Open the repo's Actions tab -> "Build APK" -> wait ~5 min.
3. Download the "studio-apk" artifact (a zip containing app-debug.apk), unzip, install on your phone
   (allow "Install unknown apps").

## Option B: locally (Node 18+, JDK 17, Android Studio/SDK)
    npm install
    npx cap add android
    npx cap sync android
    cd android && ./gradlew assembleDebug
APK: android/app/build/outputs/apk/debug/app-debug.apk
(or `npx cap open android` and use Build > Build APK in Android Studio)

## Notes
- Exports open the Android share sheet (Save to Files / Drive / WhatsApp) because WebViews cannot do normal downloads.
- Needs internet at first use for the PDF/ZIP/OCR libraries and OCR language data (loaded from CDNs).
- This is a debug-signed APK, fine for personal use. For the Play Store, build a signed release AAB.
