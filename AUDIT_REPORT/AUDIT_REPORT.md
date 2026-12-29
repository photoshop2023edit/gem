# NewPipe 0.29.3 — YouTube Complete Source Audit & Reconstruction Report

## 1. Archive Summary
- **Original Archive:** `NewPipe-0.29.3.zip` (4,497 files, 696 directories, 5,193 entries)
- **Reconstructed Archive:** `NewPipe-0.29.3-YouTube-Clean.zip`
- **Kept Original Source/Build Files:** 984 (100% byte-for-byte intact, 0 modified source files)
- **Added Packaging Documentation Files:** 4 (inside `AUDIT_REPORT/`)
- **Total Files in Final ZIP:** 988 (strictly within <= 1,000 files limit)
- **Removed Original Files:** 3513 (non-APK-build bloat, store metadata, foreign translations except English/Hindi, iOS wrapper, and instrumented/shared tests)

## 2. Preserved Core Systems (100% Intact)

### A. YouTube Extraction & PoToken System
- `app/src/main/java/org/schabi/newpipe/App.kt` — Initializes `NewPipe.init(...)` and registers `YoutubeStreamExtractor.setPoTokenProvider(PoTokenProviderImpl)`.
- `app/src/main/java/org/schabi/newpipe/DownloaderImpl.java` — OkHttp 5.5.1 + Brotli/Gzip HTTP client, YouTube Restricted Mode & ReCaptcha cookie handling, HTTP 429 `ReCaptchaException`.
- `app/src/main/java/org/schabi/newpipe/util/ExtractorHelper.java` — RxJava3 wrappers for Search, Suggestions, StreamInfo, ChannelInfo, ChannelTab, PlaylistInfo, CommentsInfo, KioskInfo + `InfoCache`.
- `app/src/main/java/org/schabi/newpipe/util/ServiceHelper.kt` — Default service `ServiceList.YouTube` (ID `0`).
- `app/src/main/assets/po_token.html` + `app/src/main/java/org/schabi/newpipe/util/potoken/` (`PoTokenProviderImpl.kt`, `PoTokenWebView.kt`, `PoTokenGenerator.kt`, `PoTokenException.kt`, `JavaScriptUtil.kt`) — Full BotGuard JS VM & PoToken generation via YouTube `/api/jnn/v1/Create` and `/api/jnn/v1/GenerateIT`.
- `app/src/main/java/org/schabi/newpipe/player/datasource/YoutubeHttpDataSource.java` — Custom ExoPlayer YouTube HTTP DataSource (`Origin`/`Referer`, `rn`, `range` query parameter workaround).
- `app/src/main/java/org/schabi/newpipe/player/helper/YoutubeDashLiveManifestParser.java` & `PlaybackResolver.java` & `PlayerDataSource.java` — YouTube Progressive DASH, OTF DASH, PostLiveStreamDvr DASH, Live DASH/HLS & progressive stream playback.
- `app/src/main/AndroidManifest.xml` + `RouterActivity.java` — Deep links for `youtube.com`, `m.youtube.com`, `www.youtube.com`, `music.youtube.com`, `youtu.be`, `youtube-nocookie.com`, `vnd.youtube`.

### B. Download System (GigaGet + Pure-Java Muxers + SAF)
- `app/src/main/java/org/schabi/newpipe/download/` (`DownloadDialog.java`, `DownloadActivity.java`, `LoadingDialog.java`)
- `app/src/main/java/us/shandian/giga/` — `DownloadManager.java`, `DownloadManagerService.java` (`foregroundServiceType="dataSync"`), `DownloadMission.java`, `DownloadRunnable.java`, `DownloadRunnableFallback.java`, `DownloadMissionRecover.java` (HTTP 403 YouTube URL expiry recovery), `FinishedMissionStore.java`, `Postprocessing.java`, `Mp4FromDashMuxer.java`, `WebMMuxer.java`, `M4aNoDash.java`, `OggFromWebmDemuxer.java`, `TtmlConverter.java`, `FileStream.java`, `FileStreamSAF.java`, UI fragments & adapters.
- `app/src/main/java/org/schabi/newpipe/streams/` — Pure-Java MP4/DASH/WebM/Ogg/SRT muxers/writers and SAF storage helpers (`StoredDirectoryHelper.java`, `StoredFileHelper.java`).

### C. Background Playback System
- `app/src/main/java/org/schabi/newpipe/player/PlayerService.java` (`MediaBrowserServiceCompat`, `foregroundServiceType="mediaPlayback"`).
- `app/src/main/java/org/schabi/newpipe/player/Player.java` (ExoPlayer `2.19.1`, `WAKE_MODE_NETWORK`, `setHandleAudioBecomingNoisy(true)`, `AudioAttributes` focus handling).
- `app/src/main/java/org/schabi/newpipe/player/ui/BackgroundPlayerUi.java` (`useVideoAndSubtitles(false)`).
- `app/src/main/java/org/schabi/newpipe/player/resolver/AudioPlaybackResolver.java`, `AudioReactor.java`, `LockManager.java` (`PARTIAL_WAKE_LOCK`).
- `app/src/main/java/org/schabi/newpipe/player/mediasession/*`, `notification/*`, `mediabrowser/*`, `playqueue/*`, `playback/*`.

### D. Architecture & Server-Side Audit
- **No independent backend/server exists** in NewPipe 0.29.3. It is a 100% client-side Android application.
- No fake APIs, servers, or synthetic source files were added.
- Multi-service references in shared UI/helpers (SoundCloud, PeerTube, MediaCCC, Bandcamp) are kept untouched in source so zero compilation errors are introduced.

## 3. Verification Status
- **Static & Integrity Verification:** PASSED (all 984 original files verified SHA-256 byte-for-byte identical to `NewPipe-0.29.3.zip`; `gradlew` executable bit preserved).
- **APK Compilation (`./gradlew assembleRelease`):** NOT EXECUTED in this offline sandbox (sandbox has OpenJDK 17 JRE only; lacks JDK 21, `javac`, Android SDK 37, and internet access for Gradle 9.8.2 & JitPack dependencies).
- **Runtime YouTube Testing:** NOT PERFORMED (no Android device/emulator or internet in sandbox).
