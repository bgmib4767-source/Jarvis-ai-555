# JARVIS branding changes

This working copy is based on the uploaded DeepX Jarvis v4.6.3 source archive.

Changes made for the requested JARVIS build:
- Android launcher/app label changed to `JARVIS`.
- Accessibility and notification service labels changed to JARVIS.
- Android application ID changed to `com.jarvis.assistant` (Kotlin namespace intentionally remains `ai.skydive.agent` to avoid a risky package-wide refactor).
- Project name changed to `JARVIS`.
- Version advanced to `4.6.4` / versionCode `71`.
- APK archive base name changed to `jarvis`.
- Full feature build target is the existing `sideload` flavor; it includes Screen Control and notification/SMS declarations as defined by the source project.

No visual redesign was intentionally applied: the existing UI and companion assets are preserved.

Build command (JDK 17–21 and Android SDK 36 required):

```bash
./gradlew assembleSideloadDebug
```

For a release build:

```bash
./gradlew assembleSideloadRelease
```

Expected APK location:
`app/build/outputs/apk/sideload/debug/jarvis-sideload-debug.apk` (Gradle may use a slightly different generated filename; check the output directory).

Important: This archive has not yet been built or device-tested in this environment. The full sideload flavor uses powerful Accessibility, overlay, notification and messaging capabilities. Enable these permissions only when needed and review each action before allowing it to send, pay, delete or transfer.
