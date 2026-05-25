# Settings And Data

Settings controls app behavior, account sync, integrations, diagnostics, preferences, backup/restore, and destructive data actions.

## Units And Training Preferences

Settings includes:

- **Weight Unit**: kg or lbs.
- **Weight Increment**: how much each weight step changes.
- **Body Weight**: used to estimate volume for bodyweight exercises.
- **Summary Countdown**: post-set summary/autoplay behavior.
- **Autostart Countdown**: countdown behavior before sets.
- **Motion Start**: motion-triggered start behavior where supported.
- **Auto-Start Routine**: skip routine overview and enter the first set when ready.
- **Velocity-Based Training**: velocity-loss threshold and optional auto-end behavior.

## Appearance And Language

Appearance controls include:

- Dark mode.
- Dynamic color when available.
- Color scheme.
- Language selection.

Language options shown by the app include English, Dutch, French, German, and Spanish.

## Audio

Audio controls include:

- Audio rep counter.
- Countdown beeps.
- Rep sounds.
- Test sounds.

v0.9.1 restores Android workout cue-audio routing and release packaging reliability.

## Voice Emergency Stop

Settings includes a voice emergency stop option with:

- Enable/disable toggle.
- Safe word entry.
- Calibration flow.

Use this as an additional safety feature, not as your only way to stop a set. Hardware and OS speech recognition can vary by environment.

## Cloud Sync And Integrations

Settings links to:

- **Cloud Sync** for Phoenix Portal login.
- **Integrations** for Health apps, Hevy, Liftosaur, and Strong-compatible CSV.

See [[Integrations-and-Sync]] for the provider-specific behavior.

## Backup And Restore

Project Phoenix stores workout data locally on your device. Use backup before switching devices, reinstalling, or testing major changes.

Backup tools include:

- **Auto-Backup Workouts**.
- **Backup Location**.
- **Open Backup Folder**.
- **Backup All Data**.
- **Restore from Backup**.

Default backup location:

- Android: Downloads/PhoenixBackups.
- iOS: app documents/files location exposed by iOS sharing.

Custom backup destinations are supported where the platform picker allows them.

Backups can include:

- Workout sessions and metrics.
- Routines, routine groups, routine exercises, and supersets.
- Personal records.
- Training cycles, days, progress, and progression events.
- Profiles.
- Session notes.
- Badges, streak history, and gamification stats.

Restore validates backup compatibility and imports known entities. A backup from a newer app version may not restore into an older build.

## Delete Data

**Delete All Workouts** is destructive. Back up first if you might need the data later.

Uninstalling the app can also remove local app data. Platform backup behavior varies, so do not rely on uninstall/reinstall preserving your training history.
