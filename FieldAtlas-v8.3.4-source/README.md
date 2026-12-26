# FieldAtlas v8.3.4

FieldAtlas is an Android Flutter companion app for Field Atlas ESP32 scanners. The repository contains the Flutter application, a local Classic Bluetooth SPP plugin, and one TFT display header file.

## Repository layout

- `field_atlas_flutter/` — Flutter app and Dart tests.
- `packages/bluetooth_serial_android/` — local Android Classic Bluetooth serial plugin.
- `firmware8.3.4/` — display header only; the complete Arduino/PlatformIO firmware project is not included.
- `.github/workflows/ci.yml` — formatting, analysis, tests, and Android debug APK build on pushes and pull requests.

## Build locally

Install Flutter (Dart SDK included), Android Studio/Android SDK, and Java 17. Then run:

```bash
cd field_atlas_flutter
flutter pub get
dart format --output=none --set-exit-if-changed lib test
flutter analyze --fatal-infos
flutter test --reporter expanded
flutter build apk --debug
```

If `android/gradlew` is missing, create the wrapper first from `field_atlas_flutter/android` with Gradle 9.5.0 installed:

```bash
gradle wrapper --gradle-version 9.5.0
```

The app resolves `bluetooth_serial_android` from the sibling `packages/` directory through a path dependency override. Keep that directory in the repository when building the app.

## GitHub upload workflow

1. Create a private GitHub repository unless the project is intended to be public.
2. Extract the ZIP and push the project files. The easiest layout is to put the contents of `FieldAtlas-v8.3.4-source/` at repository root. The CI workflow also detects that folder left nested inside the repository. Do not upload the ZIP as the only file.
3. Commit and push the source. GitHub Actions runs the checks in `.github/workflows/ci.yml` and stores the debug APK as a workflow artifact.
4. Review a green Actions run before sharing the APK.

Do not commit signing keystores, passwords, API keys, or generated local SDK files. The current Android Gradle configuration signs release builds with the debug key; it is not suitable for Play Store or production distribution. A protected release keystore workflow must be configured before producing a production release.

## Known limitations

- Flutter, Dart, Android SDK and a connected Bluetooth device were unavailable in the review environment. The CI workflow is included, but its commands have not been executed here.
- Firmware cannot be compiled from this source bundle because it does not include the firmware entry point, board/platform configuration, library manifests, or build files.
- Android Bluetooth discovery permission behavior and SPP behavior require device tests on supported Android versions.
- A `pubspec.lock` was not supplied. Generate and commit it with `flutter pub get` from the Flutter app before treating dependency resolution as reproducible.
