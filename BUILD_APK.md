# Build Android APK (Mumbai Street Racer)

## Option 1: Android Studio (Recommended)
1. Extract this zip folder.
2. Install **Node.js** and **Android Studio**.
3. Open terminal in this folder and run:
   ```bash
   npm install
   npx cap add android
   npx cap sync android
   npx cap open android
   ```
4. In Android Studio: **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
5. Your installable APK will be saved at `android/app/build/outputs/apk/debug/app-debug.apk`.

## Option 2: Without Android Studio (No-Code)
Upload `www/index.html` to a free static host (like **GitHub Pages** or **Netlify Drop**), then paste that URL into **PWABuilder** or **WebIntoApp** to generate an APK.
