# King Pro - Android project (WebView wrapper)

The whole game is in `app/src/main/assets/index.html` (one file, all images and code inside).
`AI_STUDIO_PROMPT.md` is the full specification to give to Google AI Studio.

## Build the APK (Android Studio, free)
1. Install Android Studio (latest). Open this folder (`KingPro`) with **File > Open**.
2. Wait for Gradle sync (needs internet the first time). Accept SDK licenses if asked.
3. Menu **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
4. The APK is at `app/build/outputs/apk/debug/app-debug.apk`. Copy it to your phone and install.

## Notes
- Package: `com.kingpro.game`. Portrait only, full screen, screen stays on.
- Vibration, localStorage (admin settings) and sound work inside the WebView.
- Fonts come from Google Fonts when online; the game falls back to system fonts offline.
- Admin password check happens inside the HTML (SHA-256 hash). For real security, move login to a server (Firebase).
- Firebase features (remote control, sub-admin approval, 2-phone play) are NOT in this build.
