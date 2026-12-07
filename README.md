# FoldSync — Android Media to SD Card Mirror App

FoldSync transfers media files from Android internal storage to an external SD card while maintaining the **exact original folder structure** (for example, `DCIM/Camera/IMG_001.jpg` is written to `SD Card/DCIM/Camera/IMG_001.jpg`).

## Configured Defaults Baked Into This Project
- **Integrity Verification**: `SHA256`
- **Post-Transfer Action**: `Keep Originals (copy only)`
- **Automatic Batch Size**: `25 files per batch` (cooldown: `1000 ms`)
- **Battery Guard**: Minimum `30%` · Charging required: `No` · Pause on Battery Saver: `Yes`
- **Conflict Resolution**: `skip_identical`
- **Dark Mode**: Material 3 Dynamic Light & Dark themes built in

## Option 1 — Build an Installable APK Automatically (No Android Studio Needed)
1. Create a new GitHub repository and upload the unzipped contents of this archive.
2. Open the **Actions** tab and run **Build FoldSync APK** (or push to `main`).
3. Download **FoldSync-debug.apk** from the workflow Artifacts section and install it on your Android phone.

## Option 2 — Build Locally in Android Studio
1. Open this folder in **Android Studio Ladybug (2024.2+)** or newer with JDK 17.
2. Wait for Gradle sync to finish.
3. Click **Build > Build Bundle(s) / APK(s) > Build APK(s)** or run `./gradlew assembleDebug`.
4. Locate your APK at `app/build/outputs/apk/debug/app-debug.apk`.
