# PocketDS

PocketDS is an Android Nintendo DS emulator project foundation using Kotlin, Jetpack Compose, C++, JNI, and CMake.

> **Current status:** Phase 1 foundation. This project currently provides an Android app shell, native-library integration, a placeholder native core, and a CI workflow. It does **not** yet emulate Nintendo DS software.

## Project structure

- `app/src/main/java/.../MainActivity.kt` — Compose UI and native-core status.
- `app/src/main/cpp/` — C++ shared library, JNI bridge, and CMake build.
- `.github/workflows/android.yml` — builds a debug APK on GitHub Actions.
- `app/src/main/AndroidManifest.xml` — Android app declaration.

## Requirements

- Android Studio Ladybug or newer.
- JDK 17.
- Android SDK Platform 35.
- Android NDK (side-by-side) and CMake 3.22.1.
- An ARM64 Android device for eventual native performance testing.

## Open and build

1. Open this folder in Android Studio.
2. Allow Gradle sync to finish.
3. Install the requested SDK, NDK, and CMake components if prompted.
4. Select the `app` run configuration and run on an Android device or emulator.

To build from a terminal with Gradle installed:

```bash
gradle :app:assembleDebug
```

The APK is written to `app/build/outputs/apk/debug/app-debug.apk`.

## Current implementation

- Compose-based PocketDS home screen.
- JNI loading and native core version/status call.
- CMake-built C++ shared library.
- Android file picker entry point for selecting a user-provided `.nds` file.
- GitHub Actions debug APK build.

The selected ROM is currently only reported in the UI; parsing and emulation are future milestones.

## Roadmap

1. **Phase 1:** Android project, JNI/CMake foundation, CI build.
2. **Phase 2:** DS memory map, ARM9/ARM7 CPU execution, interrupts, timers, DMA.
3. **Phase 3:** 2D/3D graphics, audio, input, dual-screen renderer.
4. **Phase 4:** save data, compatibility testing, profiling and low-end device optimization.

## Legal and asset policy

PocketDS does not include commercial game ROMs, Nintendo firmware, BIOS files, keys, or proprietary assets. Use only game backups and firmware files you are legally entitled to use. This repository contains original project scaffolding only.

## License

Original PocketDS source in this repository is provided under the MIT License. Third-party dependencies remain under their respective licenses.
