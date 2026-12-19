# FITNESS

Training and nutrition tracker for Android. Guided workouts with offline voice, plans and logbook, macro and body-weight tracking, label scanner. Offline, no account, no telemetry. Proprietary.

Version 1.20 · Android (arm64) · Proprietary · active

## Download

https://github.com/eVersor-HN/FITNESS/releases/download/v1.20/FITNESS-1.20.apk

1. Download the APK.
2. Verify the hash (see Verify).
3. Allow installation from the browser or file manager if Android asks.
4. Open the app. No setup required.

Updating: install the new APK over the old one. The signing key is unchanged; data is kept. The app does not update itself.

## Verify

```
FITNESS-1.20.apk
5b8652002b02e55eaa45e0ba8014d153df4618d934121b3e2cadc1ad152d21aa
```

```
Windows: Get-FileHash .\FITNESS-1.20.apk -Algorithm SHA256
Linux:   sha256sum FITNESS-1.20.apk
macOS:   shasum -a 256 FITNESS-1.20.apk
```

The hash must match. Reference: release notes and SHA256SUMS.txt.

Settings → About shows the official repository address.

## Features

### Training
- Start screen with status report: self-test, the day's levels, scheduled session, direct start. Separate reports for rest, easy and hard days.
- Guided builder from name through exercises to timing and schedule, with estimated session duration.
- Guided player: timeline, circular timer, voice cues, spoken rest countdown, time call-outs, tempo bar at the exercise's rhythm.
- Rep and set logging: optional auto-tempo and count-aloud, weight per set, estimated 1RM, personal records detected and announced.
- Live session overview with results, current and upcoming sets; corrections during the session.
- Weekly plans, month and week logbook, heatmap, streaks, notes per day.
- A single day can be set to rest; macro targets, reminder and reports follow without changing the plan.
- Session report as shareable PDF; the newest 20 are kept.

### Nutrition
- Macro tracking with quick log, food library, favourites and separate targets for training and rest days.
- FILL MACROS: calculates food amounts for the remaining macros of the day.
- Food database searchable in 15 languages.
- Label scanner: reads kcal, protein, carbs and fat from a photographed nutrition label, distinguishes kcal and kJ, cross-checks the energy value.
- Optional barcode lookup via Open Food Facts.
- Body-weight log in 0.1 kg steps with goal line and trend.
- Reset of a single day or the whole history, each with confirmation; goals and favourites stay.

### Voice
- Offline neural announcer, female and male, with styles, personas and effects. Released from memory after 10 minutes unused outside a workout.

### Interface
- Home-screen widget with today's calories and macros.
- 17 accents: neutral MONO by default, 16 colours.
- Colour-vision modes: deuteranopia, protanopia, tritanopia, monochrome. Statuses carry text markers in addition to colour.
- Portrait and landscape layouts.
- Local backup export and import.

## Requirements

- Android 8.0 (API 26) or newer, arm64-v8a.
- About 95 MB free storage.
- Camera for label and barcode scanning.

## Privacy

- Network: none by default. The optional barcode lookup sends the scanned barcode number to Open Food Facts. No other data is transmitted.
- Permissions:
  - Camera — label and barcode scanner.
  - Internet — optional barcode lookup only.
  - Notifications — live macro and workout status, reminders.
  - Foreground service (media playback), wake lock — voice and timer during a workout.
  - Run at startup — restore reminders after a reboot.
  - Modify system settings — optional; restores the user's auto-rotate setting on exit on devices whose system turns it on. No other setting is changed.
- Storage: training log, macros, body weight, food library and settings in app storage.
- No account, no telemetry, no analytics, no ads.

## Limitations

- Scanned and looked-up values are estimates; check them before relying on them.
- No sync. Data exists only on the device; uninstalling deletes it. Use backup export to keep a copy.
- Updates are manual.
- Not medical, dietary or fitness advice. All figures are estimates. See DISCLAIMER.md.

## License

Proprietary, closed source. Free to use under the terms in LICENSE. Source code is not published.
Third-party components: THIRD_PARTY_NOTICES.md.

Use is free of charge, including commercial use. Redistribution, resale, modification and reverse engineering are not permitted, except where a third-party license or mandatory law provides otherwise.

Author and copyright holder: © 2026 Marco Aurelio Fattizzo (eVersor-HN)

Support: Ko-fi ko-fi.com/eversorhn · PayPal paypal.me/FAMarco · Bitcoin bc1qv92c3eyeqvhgfnez7spfd7v2aytkhpshsl65yv
