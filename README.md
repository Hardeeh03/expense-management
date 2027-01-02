# Expense Management (EXPENZO)

An Android expense tracker that helps you record credits and debits, track savings and emergency funds, and view basic statistics and reminders. The app uses local storage (SQLite + SharedPreferences) and supports multiple languages and light/dark mode.

## Features
- Local sign up / login with password reset
- Credit and debit tracking with categories, edit, and delete
- Savings tracker with running total
- Emergency fund amount tracker
- Calendar events with amount and purpose, plus daily reminders
- Basic statistics view (category totals and overall sums)
- Settings for notifications, language, and theme

## Tech Stack
- Kotlin
- AndroidX + Material Components
- SQLite (user accounts and calendar events)
- SharedPreferences (credit/debit/savings/emergency and settings)

## Project Structure
- `app/src/main/java/com/example/project/MainActivity.kt` - Navigation and fragment host
- `app/src/main/java/com/example/project/login.kt` - Login screen (launcher)
- `app/src/main/java/com/example/project/register.kt` - Registration screen
- `app/src/main/java/com/example/project/CreditFragment.kt` - Credit records
- `app/src/main/java/com/example/project/DebitFragment.kt` - Debit records
- `app/src/main/java/com/example/project/SavingsFragment.kt` - Savings tracking
- `app/src/main/java/com/example/project/EmergencyFragment.kt` - Emergency fund tracking
- `app/src/main/java/com/example/project/CalendarFragment.kt` - Calendar view
- `app/src/main/java/com/example/project/EventCreationFragment.kt` - Event creation/editing
- `app/src/main/java/com/example/project/NotifyFragment.kt` - Daily reminders
- `app/src/main/java/com/example/project/Statistics.kt` - Totals and category sums
- `app/src/main/java/com/example/project/SettingsFragment.kt` - Preferences (language/theme/notifications)

## Requirements
- Android Studio
- JDK 11 or 17
- Android SDK (compileSdk 34)
- Minimum Android version: API 26

## Setup
1. Clone the repo and open it in Android Studio.
2. Let Gradle sync finish.
3. Run the `app` configuration on an emulator or device.

### Command Line Build
```bash
./gradlew assembleDebug
```

## Notes
- User accounts and calendar events are stored in a local SQLite database.
- Credit, debit, savings, emergency values, and preferences are stored locally in SharedPreferences.
- A Firebase Auth dependency is included in `app/build.gradle`, but the current flows use local storage.

## Screens and Resources
App name is `EXPENZO` and resources include multiple locale strings under `app/src/main/res/values-*`.

## Daily Maintenance Log

- 2026-06-26 10:30:41 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-06-27 09:35:24 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-07-01 10:50:22 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-07-02 10:15:22 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-07-06 11:45:06 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-07-07 10:33:44 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-07-11 09:00:35 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-07-12 09:20:19 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-07-16 09:31:49 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-07-17 09:23:16 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-07-21 09:44:27 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-07-22 09:42:28 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-07-26 09:27:23 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-07-27 10:51:29 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-07-31 10:00:39 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-08-01 09:26:31 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-08-05 10:00:35 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-08-06 10:02:45 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-08-10 08:53:07 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-08-11 08:16:06 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-08-15 07:47:01 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-08-16 07:48:46 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-08-20 08:00:08 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-08-21 08:00:45 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-08-25 08:02:43 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-08-26 08:03:26 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-08-30 12:59:19 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-08-31 15:10:50 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-09-04 12:09:54 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-09-05 11:17:54 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-09-09 12:22:46 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-09-10 12:16:13 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-09-14 14:13:43 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-09-15 12:43:57 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-09-19 11:57:30 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-09-20 12:28:35 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-09-24 12:46:03 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-09-25 12:49:20 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-09-29 14:08:26 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-09-30 13:53:40 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-10-04 13:17:54 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-10-05 16:10:13 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-10-09 14:25:45 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-10-10 13:50:41 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-10-14 12:55:19 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-10-15 12:42:36 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-10-19 14:45:12 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-10-20 12:47:21 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-10-24 12:03:49 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-10-25 12:37:49 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-10-29 14:28:35 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-10-30 14:19:11 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-11-03 15:18:56 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-11-04 15:31:47 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-11-08 14:22:00 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-11-09 17:39:06 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-11-13 15:29:58 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-11-14 14:17:31 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-11-18 16:32:52 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-11-19 16:38:47 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-11-23 19:19:34 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-11-24 18:57:34 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-11-28 16:15:45 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-11-29 16:22:10 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-12-03 09:11:27 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-12-04 16:05:13 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-12-08 19:37:05 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-12-09 22:33:51 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-12-12 23:12:19 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-12-13 22:56:44 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-12-16 18:06:17 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-12-18 14:02:38 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-12-19 13:23:48 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-12-23 14:58:38 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-12-24 14:55:50 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-12-28 17:56:28 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2026-12-29 15:51:34 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
- 2027-01-02 14:39:42 UTC: automated maintenance check-in for `Hardeeh03/expense-management`.
