# LifeFlow Android build (v0.01)

The Android app wraps the LifeFlow interface in www/index.html using Capacitor.
App ID: com.lifeflow.app. Version: 0.01 (versionCode 1).

## Build on GitHub (no Android Studio needed)
1. Upload the contents of this folder to a GitHub repository.
2. Open Actions, choose "Build Android APK", and click Run workflow.
3. Download lifeflow-v0.01-debug-apk from the finished run and install app-debug.apk on your phone.

## Build locally
pnpm install
pnpm exec cap sync android
cd android && ./gradlew assembleDebug
The APK is at android/app/build/outputs/apk/debug/app-debug.apk
