# LiveCaptionTranslator (Android starter project)

This is an Android Studio/Gradle project for an Android live speech caption translator.

## Included in this starter build
- Microphone speech recognition using the Android speech-recognition service.
- Automatic source-language identification.
- Translation to English using Google ML Kit translation models.
- GitHub Actions workflow that builds a debug APK and uploads it as an artifact.

## Important limitation
The **internal device-audio** button is currently a clearly labelled placeholder. Capturing audio played by other apps requires Android's MediaProjection consent flow and an audio playback capture implementation; recognition also needs compatible speech models. This starter project does not yet implement that path, and it does not create floating system-wide subtitles. Do not advertise those two features as working in this APK yet.

Speech recognition languages and offline availability depend on the recognition service installed on the phone. ML Kit translation models may download on first use.

## Build the APK from GitHub (Android phone)
1. Extract this ZIP.
2. Open your GitHub repository `LiveCaptionTranslator`.
3. Tap **Add file → Upload files**.
4. Upload the *contents* of this extracted folder (including `.github`, `app`, and the Gradle files) to the repository root, then commit to `main`.
5. Open the repository's **Actions** tab and select **Build Android APK**.
6. Tap **Run workflow** if it did not start automatically. Wait for the run to finish.
7. Open the completed run, find **Artifacts**, and download `LiveCaptionTranslator-debug`.
8. Extract the artifact ZIP and install `app-debug.apk`. Android may ask you to allow installs from that browser/file manager.

## Requirements
- Android 8.0 (API 26) or later.
- Internet for initial translation model downloads.
