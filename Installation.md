# Installation

Reviewed November 15, 2026. The latest numbered app release with Android APK and iOS IPA assets is **[v1.1.0](https://github.com/9thLevelSoftware/Project-Phoenix-MP/releases/tag/v1.1.0)**. Store/TestFlight distribution can use a different build of the same version.

> Use a numbered app release containing `ProjectPhoenix-vX.Y.Z.apk` or `.ipa`. The repository also hosts screenshot/prototype evidence releases. A GitHub “Latest” badge or `/releases/latest` link can point to evidence rather than an installable app.

## Android

Requirements: **Android 8.0+** and Bluetooth Low Energy.

### Google Play

Open [Project Phoenix on Google Play](https://play.google.com/store/apps/details?id=com.devil.phoenixproject) and install the available build. Use Play for subsequent updates when that is your installation source.

### APK installation

1. Open the [v1.1.0 release](https://github.com/9thLevelSoftware/Project-Phoenix-MP/releases/tag/v1.1.0).
2. Expand **Assets** and download `ProjectPhoenix-v1.1.0.apk`, not the source-code archive or evidence files.
3. Open the APK. If Android requests it, enable **Allow from this source** for the browser/file manager opening the file.
4. Return to the installer and tap **Install**. You can disable that install permission afterward.

### Permissions

- **Nearby devices/Bluetooth:** required to discover and connect to the trainer.
- **Location on Android 11 and older:** Android requires this for BLE scanning; Phoenix does not use it for location tracking. If scanning fails on these versions, also check that system Location is enabled.
- **Health Connect:** optional; grant only when enabling the integration.
- **Microphone:** needed only for optional safe-word listening, not ordinary training.

## iPhone and iPad

Requirements: **iOS/iPadOS 15.0+** and Bluetooth Low Energy.

### TestFlight (recommended)

1. Install Apple's **TestFlight** app from the App Store.
2. Open the [Project Phoenix TestFlight invitation](https://testflight.apple.com/join/TFw1m89R) on your device.
3. Accept the invitation if places are available, then tap **Install**.
4. Use TestFlight to check for updated builds. Beta builds expire, so keep the app current.

### Advanced sideloading

The [v1.1.0 release](https://github.com/9thLevelSoftware/Project-Phoenix-MP/releases/tag/v1.1.0) includes `ProjectPhoenix-v1.1.0.ipa`. An IPA is not a one-tap App Store installer: you need compatible signing/sideloading tooling and an Apple account appropriate to that workflow. Signing, refresh periods, and device compatibility depend on that tooling. See the repository's [iOS installation guide](https://github.com/9thLevelSoftware/Project-Phoenix-MP/blob/main/iOS_INSTALL.md) before choosing this route.

### Permissions

- **Bluetooth:** required for trainer discovery and connection.
- **Apple Health:** optional, enabled from Integrations.
- Optional voice features can require additional permission prompts. Declining them does not prevent ordinary button-based workouts.

## Updating or Switching Installation Sources

- Make a backup first, especially before changing devices or switching between store and sideloaded builds.
- Normally, install an update over the existing app. Do not uninstall merely to resolve an update problem: uninstalling can remove local workout data.
- If Android reports a signing/package conflict, stop and preserve your data before changing installation source.
- A marketing version such as `1.1.0` does not uniquely identify every store/TestFlight build. Include the build information shown by the app and installation source when reporting a problem.
- Restore instructions and backup exclusions are in [[Settings-and-Data]].

## Apple TV

The repository includes a **standalone Phoenix TV beta**, not phone mirroring, requiring **tvOS 17.0+**. TV distribution is separate from the mobile APK/IPA. Use the TV build offered to you through the project's beta distribution; a successful repository build/upload does not by itself mean the app is available to every external tester. This mobile guide does not claim full feature parity with TV. Technical details are in the [TV README](https://github.com/9thLevelSoftware/Project-Phoenix-MP/blob/main/tvosApp/README.md).

## Before Training

Keep your device close to the powered trainer, enable Bluetooth, and close any other app connected to it. Then follow [[First-Workout]]. If discovery or connection fails, use [[Diagnostics-and-Troubleshooting]].
