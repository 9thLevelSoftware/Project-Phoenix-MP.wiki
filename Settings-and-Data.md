# Settings And Data

Use **Profile** for the active person's training preferences and **Settings** for device-wide appearance, connections, backups, and diagnostics. These instructions follow the current mobile source; see [[What's New]] for release availability.

## Profile Preferences

Select the correct profile before changing training preferences. Under **Profile → Preferences**:

- **Measurements**: weight unit, weight increment, and body weight. Body weight contributes to bodyweight-exercise volume estimates.
- **Workout Behavior**: set-summary behavior, autostart countdown, Auto-Start Routine, Motion Start, workout beeps, audio rep counter, countdown beeps, rep-completion sound, gamification, weight suggestions, and voice stop.
- **Equipment Rack**: manage the accessories used when configuring exercise loads.
- **Custom Equipment**, when available: manage your own equipment labels. Update all devices before editing custom-equipment exercises; older versions can interpret them differently.
- **LED**: choose the trainer lighting scheme; connection-dependent controls require a connected trainer.
- **Velocity-Based Training**: enable VBT, choose a velocity-loss threshold, optional automatic set ending, and the default scaling basis for routine weights.
- **Safety**: enter, save, and calibrate the voice-stop safe word.

Voice stop is an additional aid, not your only way to stop a set. Speech recognition and surrounding noise affect detection.

## Appearance, Language, And Video

In **Settings**, choose System, Light, or Dark theme, a color scheme, and dynamic color where available. Supported language choices are English, Dutch, German, Spanish, and French.

**Video Behavior** controls exercise videos. **Refresh wger catalog** refreshes the external exercise catalog; a failed refresh is reported in the app.

## Audio

Enable workout sounds in **Profile → Workout Behavior**. **Settings → Test Sounds** tests the current sounds; numbered spoken counts require **Audio rep counter** in the profile. Check media volume as well as the app controls.

## Cloud Sync And Integrations

**Settings → Cloud Sync → Link Portal Account** opens account and sync controls. **Integrations** opens Health apps, Hevy, Liftosaur, and CSV tools. See [[Integrations-and-Sync]] for what each connection does and does not preserve.

## Backup Before Reinstalling Or Switching Devices

A portal sync is not a substitute for a full file backup. In **Settings → Data Management**:

1. Choose **Backup Location** using **Change Location**, or retain the displayed default.
2. Decide whether to enable **Include raw telemetry**. It makes files much larger. Workouts, reps, records, and Polar summaries are included without it; detailed samples require it.
3. Choose **Backup All Data**, then **Save** or **Share**.
4. Check the success result and keep a copy outside the app's storage before uninstalling or replacing the phone.

A full export includes workout history, routines, cycles, achievements, profiles, notes, and settings. It excludes authentication/session tokens, Supabase configuration, and keystore data. Keep these personal-data files private. Machine Diagnostics exports are troubleshooting snapshots, not restorable training backups.

### Automatic Backups And Locations

**Auto-Backup Workouts & Routines** saves completed single workouts and routines to local backup files. This is different from explicitly exporting all data.

- **Android 10 and newer:** default is `Downloads/PhoenixBackups`.
- **Android 8–9:** default is app-specific storage (`Android/data/.../files/Documents/PhoenixBackups`), which is removed on uninstall. Copy/share backups elsewhere first.
- **iOS:** default is the app's `Documents/PhoenixBackups`. Copy/share a backup outside the app before removing it.

Custom destinations depend on the platform picker and retained folder access. Use **Open Backup Folder** where available and check the displayed destination after a storage or permission change.

### Restore

1. Use a compatible app version, preferably the current release, on the destination device.
2. Open **Settings → Data Management → Restore from Backup → Select File**.
3. Select the backup and let the import finish.
4. Review **Imported**, **Already present**, **Failed**, and **Repaired references** in the result. A completed dialog does not mean every record imported successfully.
5. Check the correct profile, history, routines, and cycles before discarding the original backup.

Restore imports new records rather than replacing existing ones. A newer backup may not be compatible with an older app. Authentication is not restored: reconnect services separately. See [[Integrations-and-Sync]] for Polar telemetry and Intervals.icu exclusions.

## Routine CSV: Export, Edit, And Import

Routine CSV is different from the Strong/Hevy **workout-history** CSV under Integrations. It transfers routine definitions, not your complete training history.

1. Open **Daily Routines**, open a routine card's overflow menu, and choose **Export CSV**. Save the file using the platform picker.
2. If editing in a spreadsheet, preserve the version marker, headers, exercise identifiers, and list separators. Routine CSV weights are **kilograms per cable**, regardless of your display unit. Start from an exported file rather than inventing a header.
3. In **Daily Routines**, choose the import/upload control labeled **Import routines from CSV** and select the file.
4. Review each routine, exercise/set counts, and any problems. Fix reported file errors before selecting it again.
5. If routines match existing ones, choose **Import them as copies** or **Replace the existing routines**. Back up before choosing replacement. Check the preview again if it says your routines changed.
6. Select **Import** and verify the imported count and resulting routines before starting a workout.

Current exports use Phoenix routine CSV v2; imports accept v1 and v2. V2 supports advanced settings such as warmups, percent-of-PR targets, timed/drop sets, and Echo configuration. Older v1-only apps cannot read v2. Equipment-rack references are local identifiers, not an exported rack catalog: review accessories on the destination device. Files are limited to 2 MB, 2,000 rows, and 50 routines. CSV is not a replacement for a full JSON backup.

## Delete Data

**Delete All Workouts** targets the profile named in its confirmation dialog. It permanently deletes that profile's workout history and cannot be undone in the app. Back up first and verify the profile before confirming.

Uninstalling can remove local app data and app-storage backups. Do not rely on reinstalling or portal sync to recover everything.
