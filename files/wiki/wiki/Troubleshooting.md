# Troubleshooting

Common issues and how to resolve them.

## Connection Issues

### Trainer+ not appearing in device list

**Check the basics:**
1. Trainer+ is powered on (LED bars lit)
2. Bluetooth is enabled on your phone/tablet
3. Location services are enabled (required for BLE scanning on Android/iOS)
4. You're within range (ideally within 10 feet / 3 meters)

**Try these fixes:**
- Toggle Bluetooth off and on
- Close and reopen the app
- Restart your phone
- Power cycle the Trainer+ (unplug, wait 30 seconds, plug back in)

**Still not working?**
- Check if the official Vitruvian app can connect (helps isolate if it's a machine vs. app issue)
- Another device may be connected to the Trainer+ — it only supports one connection at a time

### Connection drops during workout

**Common causes:**
- Phone went to sleep or app went to background
- Distance from Trainer+ increased
- Bluetooth interference from other devices

**Solutions:**
- Keep your phone/tablet close to the Trainer+ during workouts
- Disable battery optimization for Project Phoenix (Settings → Apps → Project Phoenix → Battery → Unrestricted)
- Reduce Bluetooth interference by moving other devices away

### Connection takes a long time

The initial connection involves several handshake steps. If it consistently takes more than 15-20 seconds:

1. Ensure no other device is connected to the Trainer+
2. Restart the Trainer+
3. Clear Bluetooth cache (Android: Settings → Apps → Bluetooth → Clear Cache)
4. Forget the device in your phone's Bluetooth settings and re-pair

### "Connection Error" message

Check the error message for specifics. Common issues:
- **Timeout** — Machine didn't respond; restart Trainer+ and try again
- **Notification setup failed** — BLE characteristic subscription failed; restart app and Trainer+

For persistent issues, export connection logs from Settings and include them when reporting the bug.

## Workout Issues

### Reps not counting correctly

- Ensure you're completing the full range of motion established in calibration
- Move with control — very fast or jerky movements may not register
- Check that you're in the expected mode (some modes behave differently)

### Weight feels wrong

- Verify the weight setting in the exercise configuration
- If using PR percentage scaling, check your recorded PR for that exercise
- Confirm you're in the expected mode (Echo feels different than Old School)

### Calibration reps keep restarting

- Move through your complete range of motion on each rep
- Don't pause mid-rep during calibration
- Ensure cables are properly attached and handles are gripped

### Set ends unexpectedly

- You may have paused at the bottom too long, triggering deload
- For SINGLE or EITHER cable exercises, releasing the handle ends the set
- Check autostart settings if sets are starting/stopping unexpectedly

## App Issues

### App crashes on launch

**Android:**
- Clear app cache: Settings → Apps → Project Phoenix → Clear Cache
- If that fails, clear data (warning: this erases local data — restore from backup after)

**iOS:**
- Force quit and relaunch
- Restart your device
- Reinstall the app

### Data disappeared

- Check if you accidentally switched to a different device without restoring your backup
- See [[Backup and Restore]] for recovery options

### App is slow or laggy

- Close other apps running in the background
- Restart the app
- Restart your device
- Ensure you're running the latest version

## Device-Specific Issues

### Google Pixel devices

Some Pixel phones (especially Pixel 7 series) have known BLE quirks:
- Connection may take longer than other Android devices
- If experiencing frequent disconnects, try keeping the phone closer to the Trainer+
- Ensure your Pixel is on the latest OS version

### Older Android devices

- Requires Android 8.0 (API 26) or higher
- Older devices may have weaker Bluetooth radios — stay close to the Trainer+

### iPad / Tablets

- Ensure you're running a compatible iOS/iPadOS version
- Large tablets can be awkward to position — consider a stand that keeps it visible during workouts

## Reporting Bugs

If you can't resolve an issue:

1. **Export connection logs** from Settings → Connection → Export Logs
2. Note the exact steps to reproduce the problem
3. Include your device model and OS version
4. Open an issue on [GitHub](https://github.com/DasBluEyedDevil/Project-Phoenix-MP/issues)

The more detail you provide, the faster the issue can be diagnosed and fixed.

## Next Steps

- [[Settings]] — Check your configuration
- [[Getting Started]] — Review the basics
- [GitHub Issues](https://github.com/DasBluEyedDevil/Project-Phoenix-MP/issues) — Report a bug
