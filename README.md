# Camera2 (KitKat) — Standalone Gradle Build

Standalone Gradle + NDK build for AOSP KitKat **Camera2** (`com.android.camera2.kitkat`), including native `libjni_mosaic` and `libjni_tinyplanet` libraries, buildable from the command line without Android Studio.

## Prerequisites

- **JDK 17** (`java` / `javac` in `PATH` or `JAVA_HOME` set)
- **Android SDK** with:
  - `platforms;android-25`
  - `build-tools;35.0.0`
  - `ndk;30.0.16248370` (or update `ndkVersion` in `build.gradle` to your installed NDK)
- **Internet access** on the first build for Gradle dependencies (`support-v13`, `com.adobe.xmp:xmpcore`)

## SDK Configuration

Set your SDK path in `local.properties` (gitignored):
```properties
sdk.dir=/media/pc/data/android-sdk
```
Or export `ANDROID_HOME=/media/pc/data/android-sdk`.

## Building

```bash
./gradlew assembleDebug
```
Output APK: `build/outputs/apk/debug/Camera2-debug.apk`

For a release build:
```bash
./gradlew assembleRelease
```

## Installing & Testing via ADB

```bash
adb -s emulator-5554 install -r build/outputs/apk/debug/Camera2-debug.apk
adb -s emulator-5554 shell am start -n com.android.camera2.kitkat/com.android.camera.CameraLauncher
```

## Notes

- Uses `applicationId 'com.android.camera2.kitkat'` so it installs side-by-side with the system Camera app.
- Builds `jni/Android.mk` (`libjni_mosaic`, `libjni_tinyplanet`) via `ndk-build` with modern Clang C++17 fixes (`constexpr` static float initializers, `nullptr` for `IMAGE_TYPE_NOIMAGE`, `<string.h>` include, `LOCAL_LDLIBS`).
- Replaced removed `android.util.FloatMath` call in `PieRenderer.java` and updated preference XML namespaces to `res-auto`.

## Screenshots

<p>
  <img src="screenshots/camera2.png" alt="Camera2" width="260" />
</p>
