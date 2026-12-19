# Changelog

## 1.20 — 2026-08-26

### Changed
- App renamed from FindASet to FITNESS; data and backups carry over.

## 1.19 — 2026-08-24

### Added
- Neutral MONO accent in the colour picker, now the default; all sixteen colours remain available.

### Changed
- Interface is monochrome by default; colour marks only macros past target, warnings and the current training phase.
- Backgrounds, panels, gauges and the launcher icon drop the green tint, so the chosen accent colour displays accurately.
- Workout notification uses the chosen accent colour instead of a fixed one.

## 1.18 — 2026-08-17

### Added
- Macro reset for the viewed day or the entire logged history, each with its own confirmation step.

### Changed
- Macro resets leave goals and favourites untouched.

## 1.17 — 2026-08-14

### Added
- In-workout overview lists completed sets with results, the current set and upcoming sets.
- In-workout overview allows corrections by typing or with steppers.
- Rest screen shows the next exercise's target and the previous result for it.
- Tempo bar above the rest ring opens and closes at the exercise's rhythm.
- Finished workouts generate a shareable report; the newest 20 are kept and managed from a new settings card.
- Timed sets can be completed instead of only skipped.

### Changed
- Voice speaks counted numbers as words, slower and in a clearer tone.
- Rep count starts after the voice announcement ends.
- Announcements no longer read out the rep target at the start and end of every set.
- Voice frees its memory after 10 unused minutes outside a workout.
- Timed call-outs announce the remaining time.
- Live notification counts every second instead of in steps of five.
- Training plan starts every strength day with easy skipping.
- Running week is structured into base, long, recovery and interval sessions.
- Row exercises in the training plan no longer require a table.

### Fixed
- Voice no longer talks over itself.
- Paused sets complete correctly.
- Runs are no longer logged as lifts; a number counts as weight only with a kg unit.

## 1.16 — 2026-08-11

### Changed
- Food history lists each product once, with the last logged portion, instead of one row per portion size.
- Filler pool history follows the same one-row-per-product rule.

### Fixed
- Removing a product clears it at every portion size.

## 1.15 — 2026-08-11

### Changed
- Food history is ordered by actual time of use instead of the entry date.
- Saved foods appear in the time-ordered list instead of pinned at the top.

## 1.14 — 2026-08-10

### Changed
- Easy training days become outdoor runs instead of machine sessions; Sunday joins them, leaving one rest day per week.

## 1.13 — 2026-07-27

### Added
- One-tap rest day switches macro targets, reminder and readouts to rest for today without changing the plan; a second tap reverts it.
- Voice lowers music volume while speaking.
- Deletions ask for confirmation.

### Changed
- Spoken screen-entry line plays at most once a day and without a leading cue.
- Long histories load and save faster; logging a set no longer rewrites the full history.

### Fixed
- Timers keep running while the screen is off.

## 1.12 — 2026-07-25

### Added
- Optional barcode lookup, off by default, fetches exact nutrition values online when a label is unreadable.
- Label scanner supports multiple languages.

### Changed
- Workout builder uses five steps from name to review, with a running duration estimate.
- Analysis voice refers to the actual log instead of general statements.
- Settings open from a terminal-style self-test line on the boot screen.

### Fixed
- Label scanner distinguishes calories from kilojoules reliably.
- Operator name is spoken as a word instead of letter by letter.

## 1.11 — 2026-07-22

### Changed
- Boot report text is 5% smaller to fit the screen better.

## 1.10 — 2026-07-20

### Added
- Interrupted workouts resume where they stopped after the app is closed by the system.

### Changed
- Saving no longer slows down the interface, and the log is organised by day for faster access.
- Boot report replays on every app open and fits the screen without scrolling.
- Startup is faster and memory use while scanning is lower.
- Notification bar uses the accent colour.

### Fixed
- Touch targets match their visible size throughout the app.

## 1.9 — 2026-07-20

### Added
- Landscape layout on every screen.
- Colour-vision modes for deuteranopia, protanopia, tritanopia and monochrome, with text markers alongside colour.
- Safe accent suggestion when the current accent conflicts with a colour-vision mode.

### Fixed
- Animations play even when system animations are turned off.

## 1.8 — 2026-07-20

### Added
- Boot terminal launch screen opens the app on a status report instead of a menu.

### Changed
- Accent colour is limited to elements that carry meaning.

## 1.7 — 2026-07-19

### Changed
- App-wide SPRING TERMINAL restyle, with a recoloured launcher icon to match.

### Removed
- Unused image assets, reducing install size.

## 1.6 — 2026-07-18

### Added
- Automatic backups on an interval to a chosen folder.
- Custom notification and a matching widget.
- About card shows the author name and support links.

### Changed
- App-wide restyle with a mono-accent interface.
- Alert colour contrasts the selected accent and is used only for alerts.

### Fixed
- Back asks for confirmation before closing the app.

## 1.5 — 2026-07-13

### Added
- 15 selectable interface accents.
- Dumbbell launcher icon.

### Changed
- Cyberpunk red is the default accent.
- Controls and typography are refined app-wide.

## 1.4 — 2026-07-13

### Added
- Home-screen widget shows today's calories, protein, carbs and fat; tapping it opens the app.
- Quick-log dropdown for macros.

### Changed
- Redesign with rounder controls and lighter type.
- Voice fades out when leaving a screen that speaks.

### Fixed
- Voice no longer overlaps itself.

## 1.3 — 2026-07-05

### Added
- First-run disclaimer explains the app's scope and limits.
- Public-domain male announcer voice alongside the female voice.
- Third-party notices and author credits in the About card.
- Notice when camera permission is denied.
- Cooked and skinless poultry variants and a curated filler preference list in the food database.

### Changed
- FILL MACROS is pinned below the scrolling log.

### Fixed
- Calorie values for poultry wings.

## 1.2 — 2026-07-04

### Added
- One-tap session start from the home screen; NEW opens the guided builder first.
- Quick-log strip under the fuel tanks.
- Day-type goals selectable via a banner.
- Body-weight log gains 0.1 kg steppers, per-day editing, a delete confirmation and a clearable goal.
- Haptic feedback on all controls.
- Workout editor gains duplicate and name suggestions.

### Changed
- FILL MACROS is placed below the log.
- Switch, slider, date picker and label-scan screen are redesigned.

## 1.1 — 2026-07-04

### Added
- Food database roughly doubles in size, with names that state whether peel is included.
- Food search matches compounds, prefixes and typos across languages.
- Adherence tracking per day type.

### Changed
- FILL MACROS calculates all food amounts together and never exceeds the remaining targets.
- Dropdowns start collapsed.
- Saving is crash-safe and backup import is more robust.

### Fixed
- Macro values in the food database.
- Label scanner reads the correct column on multi-column labels, restores dropped decimals and handles kJ-only labels.
- Label scanner rejects impossible values.
- Personal records are calculated correctly.
- Entries are no longer logged twice.

## 1.0 — 2026-06-30

### Added
- First public release.
- Guided workout player with timeline, circular timer, voice cues, spoken rest countdowns and session summary.
- Rep and set logging with weight per set, estimated 1RM tracking and announced personal records.
- Training plans, calendar and logbook with heatmap, streaks and per-day notes.
- Macro tracking with food library, favourites, fuel-tank goals, a live daily notification and the FILL MACROS calculator.
- Multilingual food database, searchable in 15 languages.
- On-device nutrition-label scanner with an energy cross-check.
- Body-weight log with goal and trend.
- Offline announcer with selectable voices, styles and effects.
- Local backup export and import; no account, cloud, ads or tracking.
