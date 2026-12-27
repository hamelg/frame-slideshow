# AGENTS.md

Android picture-frame fork of Slideshow. Single Gradle module (`:app`), Java only, no test
source sets or test framework.

## Build

- Requires JDK 17 (AGP 8.3.2, Gradle wrapper 8.7).
- `./gradlew assembleDebug` → `app/build/outputs/apk/debug/app-debug.apk`
- `./gradlew assembleRelease` → unsigned unless signing env vars are set
  (`SIGNING_KEYSTORE`, `SIGNING_STORE_PASSWORD`, `SIGNING_KEY_ALIAS`; keystore type `pkcs12`).
- `./gradlew lint` is not a gate: `MissingTranslation` and `ExpiredTargetSdkVersion` are disabled
  and `checkReleaseBuilds` is false. No tests exist, so compile/build is the verification step.
- CI (`.github/workflows/build.yml`) builds release on pushes to `master`, PRs, and `v*` tags;
  tags also publish a GitHub release. It invokes `gradle assembleRelease --no-daemon` (not `./gradlew`).

## Constraints that are intentional — check before changing

- `applicationId` is `dev.karlitos.frameslideshow` (installs alongside the original app), but the
  Java namespace/package stays `link.standen.michael.slideshow`. Do not rename the package.
- `targetSdk` is pinned at 27 and `minSdk` at 19. Raising `targetSdk` changes storage/file-URI
  behavior; dependencies are held at the last versions supporting minSdk 19 (Glide 3.8.0,
  appcompat 1.6.1, ckchangelog 1.2.2). Jetifier must stay enabled for Glide 3/ckchangelog.
- UI still uses framework `android.preference` APIs (`PreferenceActivity`/`PreferenceFragment`),
  not AndroidX preference, even though the app extends AppCompat. Keep that pattern.
- Glide is v3 (`com.bumptech.glide` 3.x API), not v4.

## Architecture

- `MainActivity`: folder browser; `BaseActivity`: shared menu, preferences access, changelog,
  `getRootLocation()`. It launches `ImageActivity` with extras `currentPath`, `imagePath`
  (nullable; null means recursive slideshow), and `autoStart`.
- `ImageActivity`: fullscreen slideshow. Preferences are copied into static fields in
  `loadPreferences()`; slide timing is driven by `Handler`/`queueSlide()`, including preloading the
  next image. Callbacks (`ImageStrategyCallback`) must call `queueSlide(...)`,
  `clearLoadingSnackbar()`, and `updateImageDetails(...)` or progression breaks.
- Image loading is behind `ImageStrategy` with two implementations: `GlideImageStrategy` (default)
  and `CustomImageStrategy` (fallback). Behavior changes to loading/rotation/EXIF/lifecycle need to
  work in both; `CustomImageStrategy` does not support preloading.
- `FileItemHelper`: file listing/sorting, recursive scan, hidden-file filtering, and image MIME
  detection. Image extensions without a guessed MIME are decoded via `BitmapFactory`.

## Frame-specific features and gotchas

- New preferences live in `res/xml/preferences.xml` under category "Picture frame"; keys are read
  in `ImageActivity.loadPreferences()`. The persisted input lock uses key `input_locked` directly
  in default SharedPreferences and is not declared in `preferences.xml`.
- `resume_after_standby`: in `onPause()`, intentionally do **not** call `show()` when resuming —
  the fullscreen UI must stay hidden so controls do not flash on wake-up. `onResume()` restarts the
  timer and reapplies immersive flags directly.
- `show_new_pictures`: each slide compares watched folders' `lastModified()`; on change it rescans
  on a single background executor and merges new images next to the current position (before it in
  reverse order), adjusting `firstImagePosition`. Any new scan path must keep `rememberFolderState()`
  and `fileList`/position invariants consistent.
- `res/xml/changelog_master.xml` drives the in-app changelog. When changing the app version, update
  `versionCode`/`versionName` in `app/build.gradle` and add a matching changelog release.
- New UI strings go in `res/values/strings.xml` (English source); translation dirs `values-*` are
  numerous and missing translations are intentionally not lint failures. Preserve format
  placeholders when touching existing strings.
- Do not commit `app/build/`, `.gradle/`, `local.properties`, or signing keystores.
