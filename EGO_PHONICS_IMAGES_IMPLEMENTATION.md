# EGO 2.1.7 — Phonics example illustrations

- Added 42 individual transparent PNG flashcard illustrations extracted from the three user-approved 4x4 illustration sheets.
- Added an explicit `phonicsExampleImages` map in `app/src/main/assets/index.html`.
- `catalogImageFor()` now resolves phonics example words to their dedicated illustration first, before searching the general picture catalogue.
- All 44 sound cards are covered. The example words `cat` and `go` are intentionally reused for two sounds each, so 42 unique image files serve 44 cards.
- The existing 49 phoneme MP3 files and phoneme playback functions were left unchanged.
- Validation performed: JavaScript syntax check passed; all 42 mapped PNG files exist and have alpha channels; all 44 phonics example words resolve through the image map.
- Android Gradle/APK build was not run in this environment because the project has no Gradle wrapper, no system Gradle installation, and no configured Android SDK. An installed APK has therefore not been certified here.
