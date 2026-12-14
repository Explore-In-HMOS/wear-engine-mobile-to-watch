# Wear Engine: Phone to Watch Messaging and File Transfer

Android phone app (Kotlin, Jetpack Compose) that finds a paired Huawei watch, checks that the watch app is installed (ping), sends text messages and files to it and receives messages back, using the Huawei Wear Engine phone SDK. It is the phone half of a pair: the watch half is your own HarmonyOS or SportWatch app. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Android phone; talks to HarmonyOS smart watches and SportWatch devices |
| Language | Kotlin, Jetpack Compose, MVVM (`MainViewModel`) |
| Build | Gradle 8.11.1 wrapper, AGP 8.9.1, Kotlin 2.0.21, version catalog in `gradle/libs.versions.toml` |
| Android SDK | `compileSdk` and `targetSdk` 35, `minSdk` 23, `jvmTarget` 11 |
| Wear Engine | `com.huawei.hms:wearengine:5.0.3.303` from `https://developer.huawei.com/repo/` (declared in `settings.gradle.kts`) |
| Permissions | `android.permission.READ_EXTERNAL_STORAGE`, `com.huawei.wearengine.permission.DEVICE_MANAGER` |

## Layout

Sources are under `app/src/main/java/com/hmosdemos/wearable/wearengineandroidwatchfilemessagesender/`.

| Path | Role |
|---|---|
| `managers/AuthManager.kt` | Requests the Wear Engine `DEVICE_MANAGER` permission |
| `managers/DeviceManager.kt` | Lists bonded watches and their state |
| `managers/P2pManager.kt` | Peer package and fingerprint, `ping`, message and file `send`, `registerReceiver`; received files go to `/data/data/<package>/files/WearEngine` |
| `viewmodels/MainViewModel.kt` | Wires the managers to the UI state |
| `ui/screens/MessageFileSendScreen.kt`, `ui/screens/components/` | Single screen built from cards: device picker, send message, send file, received messages, log |

## Before it runs

| Placeholder | File | Value |
|---|---|---|
| `YOUR_WEARABLE_PACKAGE_NAME` | `managers/P2pManager.kt` | Bundle name of the watch app |
| `YOUR_WEARABLE_FINGERPRINT` | `managers/P2pManager.kt` | HarmonyOS smart watches (Watch 5 and later): the watch app's app ID. SportWatch and older smart watches: the signing fingerprint, see [Huawei's signature guide](https://developer.huawei.com/consumer/en/doc/connectivity-guides/signature-0000001053969657) |

- The phone needs the Huawei Health app, with the watch paired in it.
- The app's package name must be approved for Wear Engine: [Applying for the Wear Engine Service](https://developer.huawei.com/consumer/en/doc/connectivity-Guides/applying-wearengine-0000001050777982).
- A matching watch app: [wear-engine-hmos-next-wearable-to-phone](https://github.com/Explore-In-HMOS/wear-engine-hmos-next-wearable-to-phone) (HarmonyOS watch) or [sportwatch-wear-engine-lite-wearable-to-mobile](https://github.com/Explore-In-HMOS/sportwatch-wear-engine-lite-wearable-to-mobile) (SportWatch).

## Build and run

1. Open the repository root in Android Studio; use JDK 17 for Gradle (AGP 8.9 requires it).
2. `./gradlew assembleDebug`, or Run in Android Studio on a physical phone. The emulator has no Huawei Health app, so Wear Engine calls fail there.

## Conventions

- Keep the placeholders; never commit real package names, fingerprints, keystores or `local.properties`.
- Write "HarmonyOS" (never "HarmonyOS NEXT") and "SportWatch (Lite Wearable)" in docs and UI strings of this repo.
- The first line of `README.md` is the catalog index note; keep it first.
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
