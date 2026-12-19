# Galaxy Java Launcher

Android Minecraft: Java Edition launcher project based on Battly Mobile 2.

## Source foundation

The complete upstream source is tracked as a pinned Git submodule at `upstream/BattlyMobile2`:

- Upstream: https://github.com/BattlyLauncher/BattlyMobile2
- Branch: `v3_openjdk`
- Pinned source commit: `7993976b5ddab46f9dbc4de20dae76b2dc53472b`

The upstream project includes Java 8/17/21 runtime management and installation flows for vanilla, Forge, Fabric, Quilt, NeoForge and LegacyFabric. Compatibility depends on the Minecraft version and loader.

Keep the upstream license and notices with the submodule. This project currently builds the upstream debug app; Galaxy branding, package-ID changes and device-specific tuning are separate work and are not yet claimed as complete.

## Build

The GitHub Actions workflow **Android debug APK** checks out the submodule, installs JDK 21 and Android SDK/NDK requirements, builds the debug APK, and uploads it as an artifact.

To build locally, initialize the source submodule:

```bash
git submodule update --init --recursive
cd upstream/BattlyMobile2
./gradlew :jre_lwjgl3glfw:build --no-daemon
./gradlew :app_pojavlauncher:assembleDebug --console=plain
```

Expected APK:

```
upstream/BattlyMobile2/app_pojavlauncher/build/outputs/apk/debug/app_pojavlauncher-debug.apk
```

## Device target

Initial target: Samsung Galaxy A16, 4 GB RAM. Performance needs real-device testing; no FPS guarantee is made.
