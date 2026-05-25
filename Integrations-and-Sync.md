# Integrations And Sync

Project Phoenix includes local-device integrations and Phoenix Portal sync surfaces. Some provider behavior depends on account status, provider availability, and backend support.

## Phoenix Portal

Open **Settings -> Cloud Sync** to link a Phoenix Portal account.

Portal sync is used for cross-device access and server-backed integration features. The app supports login with an existing Portal account and shows sync progress or persistent sync errors in Settings.

## Health Apps

Open **Settings -> Integrations**.

Health app support:

- iOS: **Apple Health**.
- Android: **Google Health Connect**.

The integration is optional. You must grant the platform health permissions before Project Phoenix can write workout data. v0.9.1 includes health integration parity fixes, optional calorie permission handling, standardized Health workout titles, and Health Connect device metadata.

## Hevy

The Hevy card supports API-key connection, sync, disconnect, and local browsing of imported provider data.

Imported Hevy data can include:

- Workouts.
- Routines.
- Routine folders.
- Exercise templates.
- Body measurements.

Open **Integration Data** after syncing to browse imported workouts, Hevy routines, and measurements.

Routine detail pages intentionally ask you to review exercise mappings before converting. External weights are preserved as provider information until Phoenix per-cable mapping is confirmed.

## Liftosaur

The Liftosaur card supports API-key connection, sync, disconnect, and local browsing of imported provider data.

Imported Liftosaur data can include:

- Workout history.
- Programs.
- Current program.
- Program stats.
- Liftoscript text for preview.

Liftosaur program conversion is conservative in v0.9.1. Program detail is read-only, with a playground preview flow for scripts when available. Manual Phoenix cycle conversion should happen only after mappings are validated.

## Strong-Compatible CSV

The Integrations screen includes **Strong / CSV** import and export.

CSV support:

- Export Phoenix workout sessions to Strong-compatible CSV.
- Import Strong-format CSV.
- Import Hevy-format CSV.
- Choose kg or lbs for CSV handling.
- Preview import counts, date range, duration, and parse errors before confirming.

CSV imports are stored as external activities rather than rewriting your native Phoenix workout sessions.

## External Data Hub

The Integration Data hub includes:

- **Workouts**: imported external activities.
- **Hevy Routines**: synced routines and folders.
- **Liftosaur Programs**: synced programs and stats.
- **Measurements**: imported Hevy measurement records.

Use this hub after syncing providers or importing CSV files.

## Sync Troubleshooting

- Confirm the phone has network access.
- Confirm the provider API key is valid.
- Disconnect and reconnect the provider if token or permission errors persist.
- Check Settings for persistent sync errors.
- For repeated failures, export Connection Logs or describe the provider, action, and error text in a GitHub issue.
