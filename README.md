# Focus Planner: build the Android app

## On your phone, once installed
- Allow notifications when asked.
- Android 12 and later: Settings > Apps > Focus Planner > Alarms & reminders > Allow. Without this, alerts can arrive late.
- Some phones (Xiaomi, Oppo, Vivo, Samsung) stop apps in the background. Set Focus Planner battery use to "Unrestricted" so alerts still fire.

## Changing the app later
Edit www/index.html, then run: npx cap sync
and press Run again in Android Studio.

## How alerts work
Every time you add, change or finish a task, time block or timer, the app clears and re-schedules alerts with Android's own alarm system. Alerts are set for task reminder times, 5 minutes before and at the start of each time block, and the end of a running Pomodoro.
