# SUPAIPTV — Stage 1 starter

Native Android starter for a hybrid IPTV app. Stage 1 includes:
- Kotlin + Jetpack Compose
- Premium dark/red visual foundation
- Responsive phone layout and Android TV launcher entry
- Four main destinations: Live TV, Movies, Series, Settings
- Placeholder screens only; no channels or subscription credentials are bundled

## Open in Android Studio
1. Extract the ZIP.
2. Open the `SUPAIPTV` folder in Android Studio.
3. Install Android SDK Platform 36 if prompted.
4. Use JDK 17 for Gradle.
5. Allow Gradle sync to finish.
6. Run on an Android phone emulator/device or an Android TV emulator/device.

The Gradle wrapper is intentionally not bundled. Android Studio can use its configured Gradle installation, or you can generate wrapper files from the IDE/terminal after opening the project.

## Build an APK
In Android Studio: Build > Build Bundle(s) / APK(s) > Build APK(s).
The debug APK is normally created at `app/build/outputs/apk/debug/app-debug.apk`.

## Next stages
Stage 2 adds playlist import and parsing (M3U/M3U8, then Xtream/Stalker adapters). Stage 3 integrates AndroidX Media3 playback. Subscription authentication requires a backend and authorized content/provider agreements.
