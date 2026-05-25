# Diagnostics And Troubleshooting

Use this page when connection, workout, audio, bodyweight, routine, sync, or machine behavior does not match expectations.

## BLE Connection Checklist

1. Confirm the trainer is powered on.
2. Keep the phone close to the trainer.
3. Confirm Bluetooth is enabled.
4. Grant Bluetooth/Nearby Devices permission.
5. On Android 11 and older, grant Location and keep Location enabled for scanning.
6. Power cycle the trainer.
7. Close other apps that may be connected to the trainer.
8. Restart Project Phoenix.

Supported trainer names usually start with `Vee_` or `VIT`.

## Machine Diagnostics

Open **Settings -> Machine Diagnostics**.

Diagnostics can show:

- Connection state.
- Last diagnostic snapshot time.
- Machine uptime.
- Fault status.
- Decoded fault categories and raw codes.
- Temperatures when available.
- Crash or warning details when reported by the machine.
- Copyable diagnostics export text.

If the screen says no snapshot is available, connect to the trainer and wait for diagnostics to arrive.

## Connection Logs

Open **Settings -> Connection Logs**.

Connection Logs can help with field reports because they include:

- Search.
- Level filters for debug, info, warning, and error logs.
- Auto-scroll toggle.
- Logging enable/disable.
- Export/share text.
- Clear logs.
- Event type, timestamp, device name/address, message, and details.

When filing a GitHub issue for BLE problems, include exported logs if possible.

## Workout Problems

Unexpected resistance:

- Stop the set.
- Lower the configured weight.
- Confirm the selected mode.
- For Echo, check Echo level and eccentric load.
- For Eccentric Only or high eccentric Echo settings, reduce intensity before trying again.

Set does not start:

- Check connection state.
- Confirm countdown or motion-start settings.
- For routines, verify the current routine exercise has valid weight/reps.
- Power cycle the trainer if it stays idle.

Set or routine exits unexpectedly:

- Check whether the app navigated to a summary or rest state.
- Look for connection-loss prompts.
- Review Connection Logs.

## Audio Problems

If cues or rep sounds do not play:

- Check phone volume and silent/focus mode.
- Confirm audio toggles in Settings.
- Use **Test Sounds**.
- On Android, ensure media volume is up. v0.9.1 restored media-stream hardware volume behavior for workout cue audio.

## Bodyweight Exercise Issues

Bodyweight exercises use bodyweight and optional accessory load semantics instead of cable-only controls.

If volume looks wrong:

- Set body weight in Settings.
- Confirm the exercise is a bodyweight movement.
- Confirm reps were recorded.
- For timed sets, use the post-set prompt when the app asks for reps.

## Routine And Superset Issues

If a routine does not run as expected:

- Edit the routine and confirm each exercise has valid sets and reps.
- Check rest times, especially zero rest.
- Confirm supersets contain the intended exercises.
- Confirm routine groups are only for organization; they do not change run order.
- If auto-start skips the overview unexpectedly, disable **Auto-Start Routine** in Settings.

For training cycles:

- Confirm the cycle is active.
- Confirm the current day is not a rest day.
- Confirm the day has an assigned routine.
- Use the day strip to jump to or preview the intended day.

## Integration Issues

- Health apps require platform permission.
- Hevy and Liftosaur require valid API keys and network access.
- Provider data appears under **Integration Data** after successful sync.
- Strong/Hevy CSV imports should be previewed before confirmation.
- If provider sync reports entitlement or plan information, follow the message shown by the app.

## What To Include In A Bug Report

- App version: v0.9.1.
- Phone model and OS version.
- Trainer model or BLE name prefix.
- Install method: Android APK/beta, TestFlight, or sideloaded IPA.
- Workout mode and settings.
- Steps to reproduce.
- Connection Logs export.
- Machine Diagnostics export, if relevant.
