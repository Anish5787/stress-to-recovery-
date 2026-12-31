# stress-to-recovery-
an environment to monitor employee stress


# StressToStone Virtual Watch (Android Studio project)

A simulated smartwatch for the StressToStone stress-monitoring system.
Kotlin + Jetpack Compose. Runs on any phone emulator or device (minSdk 26).

## Open & run
1. Android Studio (Koala 2024.1 or newer), JDK 17 (bundled).
2. File > Open > select the `StressToStoneWatch` folder. Let Gradle sync (needs internet the first time).
3. Pick an emulator (or a USB device) and press Run.

## What it does
- Round watch face: BPM, HRV, EDA, stress index ring (green / yellow / red).
- Simulator generates HR, HRV, EDA. Scenarios: Auto, Calm, Normal, Deadline, Panic.
- If stress stays HIGH for N minutes (slider, default 10) -> vibration + notification + alert log.
- "Micro-break" shows a 1-minute breathing animation on the watch face.
- Every reading goes through `StressUplink` (default: Logcat tag `Uplink`).

## Project map
- `sim/StressEngine.kt`   signal simulator + weighted stress score (edit weights/thresholds here)
- `WatchViewModel.kt`      1 s = 1 simulated minute loop, alert rule, state
- `ui/WatchScreen.kt`      watch face, controls, trend chart, alert log
- `alert/AlertNotifier.kt` haptic buzz + notification
- `data/StressUplink.kt`   LogUplink / HttpUplink (POST JSON to your backend)

## Next steps
- Real sensor: replace `StressSimulator.next()` with BLE / Health Connect data.
- Backend: in `WatchViewModel` use `HttpUplink("http://10.0.2.2:3000/api/readings")`.
- Real Wear OS: add the `androidx.wear.compose` libraries and a wear module; `sim/` and `data/` can be reused as they are.
