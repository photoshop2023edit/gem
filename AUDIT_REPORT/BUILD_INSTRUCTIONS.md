# Build Instructions (Android Studio & GitHub Actions)

## Prerequisites
- **JDK:** Java 21 (Temurin / OpenJDK 21 — required by `jvmToolchain(21)`)
- **Android SDK:** Compile SDK `37`, Target SDK `35`, Min SDK `23` (configured in `buildSrc/src/main/kotlin/ProjectConfig.kt`)
- **Internet Connection:** Required on first build to fetch Gradle 9.8.2 and dependencies from Google, Maven Central, Gradle Plugin Portal, Clojars, and JitPack.

## Option 1: Build via GitHub Actions (Recommended if you don't have a PC/Laptop!)
1. Extract this ZIP and push the contents of `NewPipe-0.29.3-YouTube-Clean/` to a GitHub repository (make sure `gradlew`, `settings.gradle.kts`, `app/`, `shared/`, `.github/workflows/` are at the repository root).
2. Open the **Actions** tab on GitHub:
   - Run **"Build unsigned release APK on master"** (`.github/workflows/build-release-apk.yml`) via **Run workflow** to build `NewPipe_v0.29.3.apk` (`./gradlew assembleRelease --stacktrace`). Note: ensure your default branch is named `master` or update `ref: 'master'` in the workflow.
   - Or run **"CI"** (`.github/workflows/ci.yml`) via **Run workflow** to build the debug-signed continuous APK (`./gradlew assembleContinuous lintContinuous testDebugUnitTest --stacktrace -DskipFormatKtlint`) and download the `app` artifact.

## Option 2: Build Locally (Linux / macOS / Windows / Android Studio)
```bash
# Make gradlew executable (Linux/macOS)
chmod +x gradlew

# Build Debug APK (skip ktlint auto-format if desired)
./gradlew assembleDebug -DskipFormatKtlint --stacktrace

# Build Continuous APK (release-minified, debug-signed — ready to install!)
./gradlew assembleContinuous --stacktrace

# Build Unsigned Release APK
./gradlew assembleRelease --stacktrace

# Run JVM Unit Tests
./gradlew testDebugUnitTest --stacktrace
```

### JitPack Troubleshooting
If JitPack temporarily fails to resolve `NewPipeExtractor:v0.27.1`, follow the upstream note in `gradle/libs.versions.toml` (replace `v0.27.1` with the commit hash of NewPipeExtractor or use `includeBuild("../NewPipeExtractor")` in `settings.gradle.kts`).
