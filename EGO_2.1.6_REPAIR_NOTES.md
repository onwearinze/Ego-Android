# EGO 2.1.6 repair notes

Repairs applied to the supplied EGO 2.1.5 project archive:

1. Restored the missing `phonicsParts()` and `phonicsSound()` functions. The two-, three-, and four-letter word lessons called these functions, but neither function existed in the supplied HTML. That caused a JavaScript ReferenceError when opening those lessons.
2. Added grapheme segmentation and connected the phonics tiles/blending flow to the bundled offline phoneme recordings. If a recording cannot be played, the lesson falls back to the device/browser speech engine.
3. Connected the 44-sound phoneme example button to the matching bundled phoneme recording, with spoken example fallback.
4. Added the AndroidX WebKit and Core dependencies to the actual module build file (`app/build.gradle`). In the supplied archive, those dependencies were only in nested Gradle files that Android Gradle does not use for the app module. `MainActivity.java` imports both libraries.
5. Updated Android version metadata to versionCode 8 / versionName 2.1.6.
6. Added a visible first-paint home fallback so a JavaScript runtime failure does not leave the HTML preview or WebView home section completely empty.

Validation performed:
- HTML inline JavaScript passes Node.js syntax validation.
- Bundled phoneme asset directory contains the recordings referenced by the phoneme map.
- Android Gradle build was not run in this environment because the archive has no Gradle wrapper and no system Gradle installation. Open in Android Studio and sync/build with Gradle 8.9 and Android SDK 35, or run the repository GitHub Actions workflow.
