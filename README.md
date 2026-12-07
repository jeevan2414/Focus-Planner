# Focus Planner: build the Android app

You need: Node.js (https://nodejs.org) and Android Studio (https://developer.android.com/studio).

1. Open a terminal in this folder and run:
   npm install @capacitor/core @capacitor/cli @capacitor/android @capacitor/local-notifications
2. Create the Android project:
   npx cap add android
3. Open this file: android/app/src/main/AndroidManifest.xml
   Inside the <manifest> tag (above <application>), add these two lines:
   <uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
   <uses-permission android:name="android.permission.SCHEDULE_EXACT_ALARM" />
4. Copy the web app into the project:
   npx cap sync
5. Open Android Studio:
   npx cap open android
   Wait for Gradle to finish syncing (first time takes a few minutes).
6. Get the app onto your phone:
   - Easiest: turn on Developer options and USB debugging on your phone, plug it in, and press the green Run button in Android Studio.
   - Or make an APK: Build > Build Bundle(s) / APK(s) > Build APK(s). Copy app-debug.apk to your phone and open it (allow "install unknown apps" when asked).

## On your phone, once installed
- Allow notifications when asked.
- Android 12 and later: Settings > Apps > Focus Planner > Alarms & reminders > Allow. Without this, alerts can arrive late.
- Some phones (Xiaomi, Oppo, Vivo, Samsung) stop apps in the background. Set Focus Planner battery use to "Unrestricted" so alerts still fire.

## Changing the app later
Edit www/index.html, then run: npx cap sync
and press Run again in Android Studio.

## How alerts work
Every time you add, change or finish a task, time block or timer, the app clears and re-schedules alerts with Android's own alarm system. Alerts are set for task reminder times, 5 minutes before and at the start of each time block, and the end of a running Pomodoro.
