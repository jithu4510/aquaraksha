# AquaRaksha — Android App

Live BLE monitoring and long-term water-quality history for the AquaRaksha
ESP32 device.

The device measures the water and calculates the Water Quality Index. The app
receives that result over Bluetooth Low Energy, presents it clearly, and keeps
a local record so changes over time are visible.

---

## What this system does, and does not do

**Does**

- Measures pH, total dissolved solids, turbidity sensor voltage and temperature.
- Displays the Water Quality Index **calculated on the device**.
- Turns that into a plain recommendation and a treatment pathway.
- Stores readings locally so trends over time are visible.

**Does not**

- It is not a laboratory instrument and does not offer laboratory-grade accuracy.
- It does not measure microbiological contamination, so it cannot confirm that
  water is free of pathogens.
- The turbidity reading is a **raw sensor voltage (0–3.3 V)**, not a calibrated
  NTU value. It is never labelled NTU anywhere in the app.
- TDS is not yet temperature-compensated and the pH scoring logic is still
  being refined.
- The Smart Recovery Pod is a clarification pathway, not a guarantee of safe
  drinking water. No dosage ratio is stated because none has been
  experimentally established.

These statements are also shown to the user under **Settings → Scope and
Limitations**.

---

## BLE contract

Both ends must agree on these exactly.

| | |
|---|---|
| Device name | `AquaRaksha-001` |
| Service UUID | `a1b2c3d4-0001-4a5b-8c6d-1234567890ab` |
| Characteristic UUID | `a1b2c3d4-0002-4a5b-8c6d-1234567890ab` |
| Properties | READ + NOTIFY |
| Interval | ~2 s while connected |

Payload, one JSON object per notification:

```json
{
  "device": "AquaRaksha-001",
  "timestamp": 1720000,
  "temperature": 27.4,
  "temperature_ok": true,
  "tds": 180,
  "turbidity_v": 1.24,
  "ph": 7.10,
  "ph_ok": true,
  "wqi": 86,
  "status": "GOOD",
  "recommendation": "Drinkable"
}
```

Rules the app enforces:

- `timestamp` is **seconds since ESP32 boot**, not wall-clock time. History is
  keyed by the phone's own clock; the device uptime is stored separately.
- `ph` is used only when `ph_ok` is `true`; otherwise the card reads
  "Sensor not ready". Same for `temperature` / `temperature_ok`. A missing
  `_ok` flag counts as not trustworthy.
- `turbidity_v` is raw voltage and is displayed as volts.
- `wqi` and `status` come from the device. **The app never calculates its own
  WQI.**
- Status is one of `EXCELLENT`, `GOOD`, `FAIR`, `POOR`, `UNSAFE`. The old
  three-tier GOOD/CAUTION/CRITICAL scheme is not used anywhere.

---

## Firmware

The sensor firmware in `AquaRaksha.ino/sketch_jul14a/` had no BLE code, so the
app had nothing to connect to. `AquaRakshaBLE.h` in that folder adds it without
changing any existing sensor logic.

Three lines to wire it in:

```cpp
// 1. after the other #includes
#include "AquaRakshaBLE.h"
AquaRakshaBLE bleLink;

// 2. at the end of setup()
bleLink.begin();

// 3. in loop(), right after printSerial()
bleLink.publish(tempC, tempOK, tds, turbidityVoltage,
                ph, phOK, waterScore, waterStatus, recommendation);
```

`publish()` rate-limits itself to ~2 s, so calling it every loop is fine.

---

## Building

```bash
cd app
flutter pub get
flutter build apk --debug
```

Install on a connected phone:

```bash
flutter install
```

Or run with hot reload:

```bash
flutter run
```

### Build configuration notes

- `minSdk` is 24, `compileSdk`/`targetSdk` are pinned to **37** in
  `android/app/build.gradle.kts`. The pin is deliberate: this machine has only
  platform `android-37.0` installed, and leaving the Flutter default of 36 made
  AGP try to auto-download platform 36 through `sdkmanager`, which Windows
  Application Control blocks on this machine. If you build elsewhere and have
  platform 36 installed, either value works.
- `flutter_blue_plus` 2.x requires an explicit `license:` argument on
  `connect()`. The app passes `License.nonprofit`, which the package's terms
  cover for personal, nonprofit and educational use.

### The `build` folder is a junction (important)

This project sits inside OneDrive, which breaks Gradle in two ways: it keeps
re-applying the ReadOnly attribute to new folders, and it turns freshly written
build output into cloud placeholders. That produces errors like:

```
Unable to delete directory '...\mergeDebugAssets'
Failed to create MD5 hash for file: '...\SharedPreferencesPlugin...class'
```

So `app\build` is **not a real folder** — it is a directory junction pointing to
`C:\AquaRakshaBuild`, outside OneDrive. Gradle writes there, Flutter still finds
the APK at the path it expects, and OneDrive never touches build output.

If the junction is ever lost (deleted, or on a fresh clone), builds start
failing with those errors again. Recreate it from an **admin** terminal:

```bash
rmdir /s /q "C:\Users\jites\OneDrive\Documents\Arduino\AquaRaksha\app\build"
```

```bash
mklink /J "C:\Users\jites\OneDrive\Documents\Arduino\AquaRaksha\app\build" "C:\AquaRakshaBuild"
```

Verify with `dir` — `build` should show as `<JUNCTION>`.

### The app renders with Skia, not Impeller

`AndroidManifest.xml` sets `io.flutter.embedding.android.EnableImpeller=false`.

On the Redmi Note 9 test device (Helio G85, Mali-G52) Impeller-on-OpenGLES
draws nothing at all: the engine loads, Dart runs, no exception is thrown, and
the screen stays black. The tell in logcat is:

```
Using the Impeller rendering backend (OpenGLES).
Device claims wide gamut support, cannot find matching config, error = EGL_SUCCESS
```

Skia renders correctly on the same hardware. If you ever see a black screen
after a Flutter upgrade, check that this flag is still present before looking
for a bug in the Dart code.

### Installing on a Xiaomi / Redmi phone

`INSTALL_FAILED_USER_RESTRICTED: Install canceled by user` means MIUI is
blocking the install, not that anything is wrong with the build. In
**Settings → Additional settings → Developer options**, enable:

- **Install via USB**
- **USB debugging (Security settings)**

Both require being signed in to a Mi account, and MIUI often requires a SIM in
the phone before it will let you toggle them.

### If the build fails with "Unable to delete directory"

This project sits inside OneDrive, which marks newly created folders ReadOnly.
Gradle then cannot delete its own build output and fails with something like:

```
Unable to delete directory '...\intermediates\assets\debug\mergeDebugAssets'
```

Clear the attribute and build again:

```bash
powershell -ExecutionPolicy Bypass -File tools/fix-onedrive-readonly.ps1
```

The durable fix is to move the project out of OneDrive, which also stops
OneDrive syncing hundreds of megabytes of build output on every build.

### Android permissions

Declared in `android/app/src/main/AndroidManifest.xml`:

- `BLUETOOTH_SCAN` (with `neverForLocation`) and `BLUETOOTH_CONNECT` for
  Android 12+.
- `BLUETOOTH`, `BLUETOOTH_ADMIN` and `ACCESS_FINE_LOCATION` capped at
  `maxSdkVersion="30"` for older Android, where BLE scanning required location.
- `uses-feature android.hardware.bluetooth_le`.

---

## Testing

### Automated

```bash
flutter analyze
flutter test
```

28 tests cover BLE JSON parsing, the `ph_ok` / `temperature_ok` rules, the
out-of-range guards, malformed and truncated packets, the five status values,
database round-tripping, and demo/real source separation.

### Manual, with the real device

These need the physical AquaRaksha-001 and cannot be verified without it.

**1. Advertising (before touching the app)**

Flash the firmware with `AquaRakshaBLE.h` wired in. Open the Arduino Serial
Monitor at 115200 baud and confirm:

```
BLE ready. Advertising as AquaRaksha-001
```

**2. Verify the contract with nRF Connect**

1. Open nRF Connect and scan. `AquaRaksha-001` should appear.
2. Connect. Under the service `a1b2c3d4-0001-…`, find characteristic
   `a1b2c3d4-0002-…`.
3. Confirm it shows both READ and NOTIFY.
4. Tap the download icon (READ) — a JSON object should appear.
5. Tap the triple-arrow icon (subscribe) — a new value should arrive roughly
   every 2 seconds.
6. Check the JSON field names match the table above exactly. A typo here is the
   most likely cause of the app connecting but showing no data.

**Disconnect nRF Connect before testing the app** — the ESP32 accepts one
central at a time.

**3. App connection**

1. Install the APK, grant the Bluetooth permission prompt.
2. Go to the **Device** tab, tap **Scan for Devices**. `AquaRaksha-001` should
   be listed at the top with its signal strength.
3. Tap **Connect**. Watch the connection log fill in: `Connecting` →
   `Service found` → `Characteristic found` → `Subscribed to notifications`.
4. The status bar should read **REAL DEVICE MODE**.

**4. Live dashboard**

- The **Live** tab should show the WQI, the status, and the device's
  recommendation, updating about every 2 seconds.
- Confirm the turbidity card reads volts, never NTU.
- Cross-check the numbers against the Serial Monitor output. They must match —
  if they differ, the app is parsing something wrong.

**5. Sensor validity handling**

- Unplug the DS18B20 temperature probe. Within a few seconds the temperature
  card should switch to "Sensor not ready" while every other card keeps
  updating. Reconnect and confirm it recovers.
- The same applies to pH when the probe reports `ph_ok: false`.

**6. Disconnection and reconnection**

- Walk out of range or power-cycle the ESP32. The status bar should change and
  the connection log should show reconnect attempts on a backoff schedule
  (2s, 4s, 8s, 15s, 30s).
- Power the device back on. With **Automatic reconnection** enabled on the
  Device tab, the app should reconnect on its own.
- Turn Bluetooth off entirely — the app should say so, not crash.

**7. History**

- Leave the app connected for a few minutes. Readings are stored at most once
  every 30 seconds unless a value changes meaningfully, so the database is not
  flooded at the 2-second notify rate.
- Open the **History** tab. The WQI trend chart and the recent measurements
  list should be populated.
- Force-quit and reopen the app. History must still be there.

**8. Demo mode separation**

- Disconnect the device. Settings → Demo Mode on. The status bar should read
  **DEMO MODE** with a warning that the readings are simulated.
- Now connect the real device. Demo mode must stop on its own and the
  simulated reading must be cleared from the screen.
- With the device connected, try turning Demo Mode on — it should refuse and
  say to disconnect the device first.
- Confirm the History tab contains no demo readings. Simulated data is never
  written to the database.

---

## Structure

```
lib/
  core/          BLE constants (name, UUIDs, timeouts), theme
  models/        WaterReading (JSON parsing + validity rules), WaterStatus
  services/      BleService, DemoService, HistoryRepository (sqflite)
  state/         AppState — enforces real-device priority over demo
  l10n/          app_en.arb + generated localizations
  ui/            app shell, screens, widgets
```

Real and simulated data are kept apart in `AppState`: connecting a real device
stops the simulator and clears any simulated reading on screen, and the
simulator refuses to overwrite a live connection.

### Localization

All user-facing strings live in `lib/l10n/app_en.arb`. No string is hard-coded
in a widget. To add a language, copy that file to e.g. `app_hi.arb`, translate
the values, and run:

```bash
flutter gen-l10n
```

The new locale is picked up automatically — `supportedLocales` is generated.
