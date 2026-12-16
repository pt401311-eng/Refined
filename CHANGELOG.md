# Changelog

## 3.1.0 — Focused execution and quick capture

### Capture and search
- Added a persistent Quick capture action and hardware keyboard shortcuts (`Ctrl/⌘ + Shift + N` and `Ctrl/⌘ + K`).
- Added deterministic, offline natural-language parsing for common dates, weekdays, times and recurring rules.
- Added voice dictation when supported by the Android WebView and keyboard-microphone fallback guidance.
- Added search across tasks, trackers, goals, journal entries, app events and quick notes.
- Updated the Android home-screen widget with a direct Quick capture deep link.

### Daily focus and task handling
- Changed the focus limit from a fixed three to a configurable three-to-five priorities, defaulting to three.
- Added one-tap deferral to tomorrow or next week.
- Added quiet automatic rollover for unfinished past-due tasks when the app launches or resumes.
- Added recurring task generation for daily, weekday and weekly tasks when completed.
- Preserved previous due dates and rollover counts for accountability without persistent overdue warnings.

### Calendar and Android platform
- Added a read-only Android Calendar Provider bridge, with permission requested only after the user chooses Connect phone calendar.
- Combined read-only phone calendar events with in-app events and task deadlines in a 30-day agenda overlay.
- Added a widget deep link for quick capture and app URL handling.
- Migrated from Capacitor 6 to Capacitor 9 / Android target API 37, with Node 24 and Java 21 in GitHub Actions.
- Bumped service-worker cache to 3.1.0.

### Validation
- Added runtime tests for natural-language capture, recurring rules, task rollover, one-tap deferral and focus-limit migration.
- Preserved local-storage key `sic_v2` and application ID `com.pradeep.stayincontrol`.

## 3.0.1 — Browser notification compatibility hotfix
- Replaced the unsupported `new Notification()` browser fallback with `ServiceWorkerRegistration.showNotification()`.
- Added service-worker registration recovery, permission checks, notification click-to-open behavior and browser notification diagnostics.

## 3.0.0 — Daily Command Centre release candidate
- Re-centred the home page around daily intention, three priorities, measurable progress, achievements, items needing attention and a recommended next action.
- Preserved the existing dashboard layout and seven-day review.
- Added v3 state normalization, backup validation, Android notification channel and source validation suite.
