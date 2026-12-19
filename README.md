# Galaxy Java Launcher

An Android-focused Minecraft: Java Edition launcher project based on the Battly Mobile 2 / PojavLauncher codebase.

## Project goals

- Target Android phones, with a lightweight default profile for devices with limited memory.
- Support Java runtimes required by Minecraft versions (including Java 8, 17 and 21 where compatible).
- Preserve compatible vanilla and mod-loader installation flows from the upstream base.
- Provide touch controls and practical performance settings.
- Keep the upstream open-source notices and license files intact.

## Upstream

The intended code foundation is [Battly Mobile 2](https://github.com/BattlyLauncher/BattlyMobile2), branch `v3_openjdk`.

This repository is currently the project destination. The upstream source tree has **not yet been imported**, so this README is not a claim that an APK or working launcher has been built.

Before importing or modifying upstream code:
1. Review upstream licenses and bundled dependency notices.
2. Import the complete source tree, including required submodules and Git LFS assets if any.
3. Remove or replace Battly-specific branding, account/API integrations and credentials only after tracing their dependencies.
4. Set a unique Android application ID and launcher branding.
5. Build and test a debug APK on the target device before making performance claims.

## Build requirements (upstream baseline)

The upstream project documents:
- JDK 21 for the Android build.
- Android SDK 36.
- Android NDK 28.2.13676358.
- Gradle 8.11 / Android Gradle Plugin 8.11.x.

After the source tree is imported and local SDK configuration is available, the upstream debug build command is:

```bash
./gradlew :app_pojavlauncher:assembleDebug --console=plain
```

The expected upstream debug APK path is:

```
app_pojavlauncher/build/outputs/apk/debug/app_pojavlauncher-debug.apk
```

## Device target

Initial target: Samsung Galaxy A16, 4 GB RAM. Performance settings must be validated on-device; no FPS guarantee is made.

## Status

- [x] Destination repository created and write access verified.
- [ ] Import upstream source and submodules.
- [ ] Apply Galaxy Java Launcher branding and application ID.
- [ ] Add device-conscious default settings.
- [ ] Configure CI and produce a debug APK.
- [ ] Test install, launch, controls, runtimes and mod-loader flows.
