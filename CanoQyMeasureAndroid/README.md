# CanoQy Measure — Android Studio project

## Build an APK
1. Open **Android Studio** → **Open** → select this `CanoQyMeasureAndroid` folder.
2. If prompted, approve the Android Gradle Plugin / SDK downloads.
3. Wait until Gradle sync completes.
4. Select **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
5. Click **locate** in Android Studio when complete. The debug APK is at:
   `app/build/outputs/apk/debug/app-debug.apk`

## Notes
- The app and its canopy calculation are bundled locally; no hosting is required.
- Image selection uses Android's system file picker.
- The scan library is local to the device and Android app storage.
- For a shareable production build, use **Build → Generate Signed Bundle / APK** and create a keystore you retain securely.
