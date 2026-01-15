# Getting Started

This guide walks you through setting up Project Phoenix and connecting to your Vitruvian Trainer+ for the first time.

## Installation

### Android
Download from [Google Play](https://play.google.com/store/apps/details?id=com.vitruvian.phoenix) or grab the APK from the [Releases page](https://github.com/DasBluEyedDevil/Project-Phoenix-MP/releases).

### iOS
Join the [TestFlight beta](https://dasblueyeddevil.github.io/Project-Phoenix-MP/) — no signup required.

## First Launch

1. **Grant Permissions** — The app needs Bluetooth and Location permissions to discover your Trainer+. Location permission is required by Android/iOS for BLE scanning, but the app does not track your location.

2. **Power On Your Trainer+** — Make sure your Vitruvian Trainer+ is powered on. The LED bars should be lit.

3. **Connect** — Tap the connection icon or go to the device screen. Your Trainer+ should appear in the list. Tap it to connect.

## Understanding the Connection Process

When you connect, the app performs a handshake with your Trainer+:

1. **Discovery** — The app scans for nearby Bluetooth devices
2. **Pairing** — Initial connection is established
3. **Initialization** — The app enables notifications and configures the communication channel
4. **Ready** — You'll see a "Connected" status and can begin your workout

If connection takes longer than expected, see [[Troubleshooting]].

## Your First Workout

Once connected, you have several ways to start lifting:

### Just Lift
The quickest way to start. Pick any exercise, set your weight and mode, and go. Great for warming up or when you don't want to follow a structured routine.

1. Tap **Workout** → **Just Lift**
2. Select an exercise from the library
3. Choose your [[Exercise Mode|Exercise Modes]] (Old School, Echo, etc.)
4. Set your target weight, sets, and reps
5. Tap **Start** and begin your calibration reps

### Follow a Routine
If you've created a [[routine|Creating Routines]], you can launch it from the Workout tab. The app will guide you through each exercise in order.

## Calibration Reps

Every exercise begins with 3 unloaded calibration reps. During these reps:

- Move through your full range of motion
- The Trainer+ learns your start and end positions
- After 3 reps, the weight loads automatically

This calibration ensures the machine knows when you've completed a rep and can safely deload if you fail.

## Next Steps

- [[Exercise Modes]] — Learn when to use each training mode
- [[Creating Routines]] — Build your first custom routine
- [[Settings]] — Configure units, auto-start behavior, and more
