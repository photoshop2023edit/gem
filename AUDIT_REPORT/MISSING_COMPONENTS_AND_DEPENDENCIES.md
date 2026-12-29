# Missing Components, External Dependencies & Known Original Issues

## 1. External Dependencies Required at Build Time (Internet Required — NOT an Offline Package)
This ZIP is a clean source package, **not** an offline binary bundle. Building an APK requires internet access to download:
- **Gradle Wrapper Distribution:** `gradle-9.8.2-bin.zip` from `services.gradle.org`
- **Core YouTube Extractor (Source NOT inside this ZIP):** `com.github.TeamNewPipe:NewPipeExtractor:v0.27.1` from `https://jitpack.io` (source lives in separate GitHub repository `TeamNewPipe/NewPipeExtractor`)
- **Other JitPack Artifacts:** `com.github.TeamNewPipe:NoNonsense-FilePicker:5.0.0`, `com.github.TeamNewPipe:nanojson`, `com.github.livefront:bridge:v2.0.2`, `com.github.lisawray.groupie:groupie:2.10.1`
- **Maven Repositories (`settings.gradle.kts`):** `gradlePluginPortal()`, `google()`, `mavenCentral()`, `https://jitpack.io`, `https://repo.clojars.org`
- **Key Libraries (`gradle/libs.versions.toml`):** AGP `9.5.0`, Kotlin `2.4.21`, ExoPlayer `2.19.1`, OkHttp `5.5.1` + Brotli, Room `3.0.3`, RxJava `3.1.12`, Coil `3.6.3`, Compose Multiplatform `1.12.2`, Koin `4.2.2`, Jsoup `1.24.1`

## 2. Original Source Findings / Quirks (Preserved Unchanged)
1. **No Backend Server:** NewPipe connects directly from the Android device to YouTube (`youtube.com`, `youtubei/v1`, `googlevideo.com`, `/api/jnn/v1/Create`, `/api/jnn/v1/GenerateIT`) and `newpipe.net/api/data.json` (update check).
2. **Orphaned Activity Entry in `AndroidManifest.xml`:** `.about.AboutActivity` is declared in `app/src/main/AndroidManifest.xml`, while About UI has been migrated to `shared` (`AboutScreen.kt`). Left untouched to keep original source unmodified.
3. **`config/aboutlibraries/libraries/com.github.newpipeextractor.json`:** Lists `v0.26.3` while `gradle/libs.versions.toml` uses `v0.27.1`. Left untouched as in original upstream source.
4. **Instrumented & Shared KMP Tests Excluded:** Because `app/src/androidTest/`, `shared/src/androidDeviceTest/`, and `shared/src/commonTest/` were excluded to meet the <= 1,000 file cap, `./gradlew connectedCheck` (Android emulator test job in `ci.yml`) will have no instrumented tests to run. Standard APK builds (`assembleDebug`, `assembleRelease`, `assembleContinuous`, `lintContinuous`, `testDebugUnitTest`) remain fully supported.
