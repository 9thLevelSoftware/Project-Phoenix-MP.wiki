# What's New

## Which Version Does This Guide Describe?

Reviewed **November 15, 2026**, against the [v1.1.0 source tag](https://github.com/9thLevelSoftware/Project-Phoenix-MP/tree/v1.1.0) and [current source revision `4d4de55`](https://github.com/9thLevelSoftware/Project-Phoenix-MP/commit/4d4de558be1733c44e6ff9ead4bccfddbfd9b1dc).

**v1.1.0** is the newest numbered GitHub app release with an APK and IPA. It was published November 4, 2026; the APK/IPA assets currently listed were uploaded that day. Play and TestFlight may distribute different build numbers under the same marketing version.

The repository also stores design screenshots and test evidence in releases. Those assets, prototype notes, or a successful CI build are **not proof of a feature being shipped**. In particular, `enhancement-evidence-v2` is an evidence container, not an app update. Use [[Installation]] rather than assuming GitHub's “Latest” destination is an installer.

## Features Missing From the Old Wiki

The old guide stopped around v0.9.x. The current app source includes:

- **Profiles and Exercise Insights:** lifter-specific preferences, PRs, training baselines, and exercise history.
- **Routines:** repeated sets, AMRAP and timed sets, Equipment Rack, recovery/deload starts, in-workout history, and adding an exercise before completing the final routine summary. See [[Routines-and-Supersets]].
- **Training cycles:** custom schedules and templates, percentage-based loads, missing-training-max warnings, and cross-device conflict handling. See [[Training-Cycles]].
- **Exercise library and custom exercises:** updated catalogue, equipment filters, and user-defined equipment/exercises. When sharing custom equipment across devices, update all devices first; older builds may interpret unsupported equipment differently.
- **Data portability:** routine CSV import/export, full-data backup/restore, optional raw-data export, and profile-aware settings. See [[Settings-and-Data]].
- **Polar H10 integration:** optional heart-rate/ECG/accelerometer capture and local session analysis. Polar data has different backup/sync coverage from ordinary workouts. See [[Integrations-and-Sync]].
- **Apple TV:** a separate standalone beta project, not mobile screen mirroring. Distribution and feature coverage are separate; see [[Installation]].

These guides describe the controls present in the reviewed application code. They are not a claim that every store build, connected service, trainer firmware, or TV build has been tested together.

## Newer Source Than the v1.1.0 Tag

The reviewed main branch includes changes beyond the November 4 tag. Availability depends on the installed build:

- **Intervals.icu:** opt-in outbound export of future completed sessions, with connection and retry/status controls. It is not a history import or a Phoenix backup. See [[Integrations-and-Sync]].
- **Estimated-1RM scaling adjustments:** percentage-based routine scaling uses the selected percentage of the best matching rep-based estimated 1RM where available, with fallback behavior explained in [[Routines-and-Supersets]].
- Further workout-flow, audio-cue, history, database-upgrade, and export fixes. Consult the [repository commits](https://github.com/9thLevelSoftware/Project-Phoenix-MP/commits/main/) and [release notes](https://github.com/9thLevelSoftware/Project-Phoenix-MP/releases) for details.

Do not infer availability from prototype screenshots for features such as Garmin controls, power-loss autostop, custom-media proposals, or larger-text previews. Use the controls actually present in your installed build and the relevant published release information.

## Updating Safely

1. Make a file backup and keep it outside the app's private storage.
2. Update through your existing installation source when possible.
3. Check the active profile and training settings before the next workout.
4. Update other devices before editing shared routines or custom equipment.
5. If a feature shown here is missing, include the installed version/build and installation source when asking for support. Do not uninstall as the first troubleshooting step.
