# FieldAtlas v8.3.4 code review

## Changes made

- Fixed `FieldAtlasVolumeVisualizer` retaining the first `volume` forever. It now refreshes its data when its parent supplies a different volume.
- Replaced the Android plugin's stale template test. It had expected an unsupported `getPlatformVersion` method and would always fail. The test now checks the documented unknown-method behavior.
- Added the Android library Gradle configuration required to compile the local Bluetooth plugin as an Android library.
- Added API-aware parcelable extraction for Bluetooth discovery broadcasts. The old implementation called an Android 13 API unconditionally and could fail on earlier Android releases.
- Added GitHub Actions checks for app/plugin Dart formatting and analysis, Flutter tests, Android plugin unit tests, and a debug APK build. It now supports source files at the repository root or nested one level inside `FieldAtlas-v8.3.4-source/`.
- Registered the Android library plugin version for Gradle and moved its package identity into the Android Gradle namespace configuration.
- Added repository ignore rules and GitHub upload/build instructions.

## Findings that still need follow-up

1. **Bluetooth permission/discovery flow is inconsistent.** The plugin's `scanDevices` currently checks both `BLUETOOTH_SCAN` and `ACCESS_FINE_LOCATION` on every Android version, then requests permission and immediately returns an error rather than continuing. The app manifest only declares location through API 30 and declares `BLUETOOTH_SCAN` with `neverForLocation`. Discovery can therefore fail on Android 12+ and requires implementation/device verification. The app itself currently lists paired devices and does not call discovery.
2. **Concurrent native reads can corrupt input.** `read` and `readLine` start separate threads against the same Bluetooth input stream. `readLine` also shares a mutable buffer. Serialize reads through one reader or reject overlapping calls.
3. **Activity detach can leave native calls unresolved.** Worker callbacks use nullable `activity?.runOnUiThread`; if the Activity detaches first, the method result is never completed. Engine detach also does not close the Bluetooth socket and streams.
4. **The advertised connection timeout is ignored.** Dart passes `timeoutMs`, but native `connect` does not read it and calls blocking `BluetoothSocket.connect()` without enforcing the requested duration.
5. **Release signing is for development only.** `android/app/build.gradle.kts` signs release builds with the debug key. Do not distribute release APK/AABs or publish to an app store until a private release keystore and protected signing configuration are installed.
6. **Firmware is incomplete in the supplied source.** Only one display header is present. There is no Arduino/PlatformIO project or board/library manifest, so firmware compilation and hardware protocol compatibility cannot be tested from this bundle.
7. **Dependency lockfile is absent.** Run `flutter pub get` and commit `field_atlas_flutter/pubspec.lock` so CI resolves fixed dependency versions.

## Validation status

The uploaded ZIP passed `unzip -t`. Static checks found no missing relative Dart imports, all Android manifests parse as XML, and the local path dependency resolves to the included plugin directory. The corrected CI root detection was checked against flat and nested source layouts. Flutter, Dart, Gradle, Android SDK, and Bluetooth hardware were not installed in the review environment, so Dart analysis, unit tests, Android compilation, and device behavior could not be executed here. The new GitHub Actions workflow is intended to run those software checks after upload; a green CI run and device testing are still required before claiming release readiness.
