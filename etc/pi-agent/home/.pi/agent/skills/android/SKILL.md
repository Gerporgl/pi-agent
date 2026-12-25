---
name: android
description: Use when building or deploying Android apps (Gradle project, APK/AAB, adb, device screenshots) — the Android SDK (one platform + build-tools, adb, command-line tools) and a JDK are preinstalled read-only at /opt/android-sdk; never run sdkmanager, never install SDK packages, there is no emulator and no NDK.
---

# Android (SDK preinstalled, real devices via wireless adb only)

Build Android apps from bash. The SDK is already in the image: do not install
anything for it.

## What is installed

- `/opt/android-sdk` (root-owned, **read-only** for you; `ANDROID_HOME` and
  `ANDROID_SDK_ROOT` point there in every shell and pi session):
  - `cmdline-tools/latest`: `sdkmanager`, `android`, `apkanalyzer`, `lint`,
    `screenshot2` (the last four are on PATH).
  - `platform-tools`: `adb` (on PATH), `fastboot`.
  - exactly one `platforms/android-*` and one `build-tools/<ver>` — pinned at
    image build time.
- JDK 21 (`javac`, `java` on PATH).
- **No emulator** (no `/dev/kvm`), **no NDK**, no USB passthrough.

Always check the installed revisions instead of trusting memory — they change
with the image:

```bash
adb version
ls /opt/android-sdk/platforms /opt/android-sdk/build-tools
javac -version
```

## Hard rules

1. **Never run `sdkmanager`, `android sdk`, or anything that writes into
   `/opt/android-sdk`** — it is read-only and the exact revisions are image
   pins. "Platform not installed" means: set `compileSdk`/`targetSdk` to what
   `ls /opt/android-sdk/platforms` shows.
2. No emulator: no `avdmanager`, no `avd` creation, no running system images.
   Test on a real device (below) or via unit/instrumentation-free checks.
3. No NDK: a project needing native C++ builds (`externalNativeBuild`,
   CMake toolchain) cannot build here — say so instead of trying to install it.
4. Builds are RAM-hungry: run one Gradle build at a time (`./gradlew` uses
   `~/.gradle`, which is writable and persisted).

## Building

Use the project's Gradle wrapper; it downloads Gradle and dependencies into
`~/.gradle` on first use — normal, not an SDK install:

```bash
cd /path/to/project
./gradlew assembleDebug                 # APK: app/build/outputs/apk/debug/
./gradlew installDebug                  # builds and installs on a connected device
```

Gradle finds the SDK through `ANDROID_HOME` (already set) or the project's
`local.properties` (`sdk.dir=/opt/android-sdk`). Debug builds need no signing
config; a signed release build needs a keystore — create one in the project
dir with `keytool` if asked to produce one.

## Deploying to a real device (wireless debugging)

There is no USB in this container. Connect a phone over the network — on the
phone: Developer options → Wireless debugging.

```bash
adb pair 192.168.x.x:port        # once; enter the 6-digit code shown on the phone
adb connect 192.168.x.x:port     # then, per session (port differs from pairing)
adb devices                      # must list the device before install
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

The phone must approve the connection; `adb: device offline`/`unauthorized`
means look at the phone. Wireless debugging resets after ~a week off the
charger — re-enable and re-pair.

## Inspecting the device (needs a connected device)

```bash
adb exec-out screencap -p > screen.png     # screenshot (PNG, view it)
adb shell uiautomator dump /sdcard/ui.xml && adb pull /sdcard/ui.xml  # UI tree
adb shell input tap 500 1200               # tap / type / key
adb shell input text "hello"
adb logcat -d -t 200                       # recent logs (-d exits)
adb shell am start -n com.example/.MainActivity
adb shell monkey -p com.example -c android.intent.category.LAUNCHER 1
adb shell screenrecord --time-limit 5 /sdcard/clip.mp4 && adb pull /sdcard/clip.mp4
```

Screenshot/PNG analysis works like anywhere else in pi. Verify UI changes by
screenshot + uiautomator dump, not by guessing.
