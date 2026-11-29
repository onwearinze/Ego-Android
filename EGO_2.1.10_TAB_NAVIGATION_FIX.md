# EGO 2.1.10 — Two-, Three-, and Four-Letter Tabs Fix

## Root cause
`phonicsWordSoundParts()` was declared `async`, so it returned a Promise. The word lesson renderer treated its result as an ordinary array and immediately called `.map()` on it. That threw a runtime TypeError while rendering the lesson. The menu buttons called `startSub()` correctly; the section failed during rendering, making the tabs appear not to open.

## Repair
- Changed `phonicsWordSoundParts()` to a synchronous lookup function because `phoneticWordSounds` is already an in-memory local data map.
- Kept the phonetic sound sequences and sound playback implementation unchanged.
- Kept spelling-by-letter-name functionality unchanged.
- Bumped Android version to 2.1.10 (versionCode 12).

## Checks performed
- JavaScript syntax check with Node.js: passed.
- Confirmed the renderer receives a synchronous array from `phonicsWordSoundParts()`.
- Confirmed the former `async function phonicsWordSoundParts` declaration is absent.
- ZIP archive integrity: checked after packaging.

## Not claimed
A full Gradle APK build, browser UI session, and installed-device test were not available in this environment. Those must be completed in Android Studio / the target device before calling the APK device-verified.
