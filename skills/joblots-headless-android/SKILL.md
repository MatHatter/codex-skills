---
name: joblots-headless-android
description: Connect to the JobLots headless Pixel 5 emulator on Windows with PowerShell and ADB, reload the native app from live Expo Metro, and capture QA screenshots.
---

# JobLots headless Android on Windows

Use PowerShell and Android SDK tools. A headless emulator has no window. Android Studio may show a launch button even when a headless QEMU process owns the AVD. Check ADB and the AVD name before trying to launch another instance.

```powershell
$adb = "$env:LOCALAPPDATA\Android\Sdk\platform-tools\adb.exe"
& $adb devices -l
& $adb -s emulator-5554 emu avd name
```

The established device is `Pixel_5_API_30_AVD`, previously `emulator-5554`. Use the observed serial. If it is offline, run `adb reconnect offline` and verify it changes to `device`. If the sandbox prevents ADB from starting on port 5037 or prevents writes under the Android profile directory (error 5 creating the emulator lock), retry the necessary SDK command using the approved host execution path. Avoid deleting locks or clearing app data. If no instance owns the AVD and a launch is needed, use the installed emulator directly:

```powershell
& "$env:LOCALAPPDATA\Android\Sdk\emulator\emulator.exe" -avd Pixel_5_API_30_AVD -no-window -no-snapshot -gpu swiftshader -feature -Vulkan
```

## Connect live Metro

Start from the repo's `mobile` directory. For the existing isolated QA stack, the API is on host port 38220 and the web origin is on 38221. Confirm those services before sign-in. The normal local environment file may point at a deployed backend, so explicitly set the QA origins in the Metro process.

```powershell
$env:CI = '1'
$env:EXPO_PUBLIC_API_BASE_URL = 'http://127.0.0.1:38220'
$env:EXPO_PUBLIC_PUBLIC_WEB_ORIGIN = 'http://127.0.0.1:38221'
node node_modules/expo/bin/cli start --dev-client --localhost --port 8091 --max-workers 1
```

CI mode avoids the observed Windows watcher startup failure. Hot reload is disabled. Keep Metro running. In a separate PowerShell session, define `$adb` as above and set `$serial` to the observed serial:

```powershell
curl.exe --max-time 8 -sS http://127.0.0.1:8091/status
& $adb -s $serial reverse tcp:8091 tcp:8091
& $adb -s $serial reverse tcp:38220 tcp:38220
& $adb -s $serial reverse tcp:38221 tcp:38221
& $adb -s $serial shell am start -a android.intent.action.VIEW -d 'exp+joblots://expo-development-client/?url=http%3A%2F%2Flocalhost%3A8091' -p com.joblots
```

`packager-status:running` establishes only that Metro is listening. Wait for the Android bundle request to finish and confirm the native app screen with `uiautomator dump` or a screenshot. The first bundle previously took about 75 seconds. ADB reverse plus localhost resolved the earlier `10.0.2.2` timeout. Confirm the Metro port in the intent and its bundle log. The older cached QA bundle on device port 8086 is a separate setup.

## Capture the two roles

Use an existing QA test gig. The seeded painting gig ID is `5eed2700-0000-4000-8000-000000000002`, with Devon Wright as host and Maria Alvarez as winner. Existing QA services are described in `.local/gig-interview-privacy/qa-live/start-win.ps1` when that local folder is present. Demo identities are in the seed migration. Avoid printing credentials. Use the app's profile picker to sign out between roles, then verify the active profile and the workspace role before capturing. Open `joblots:///gigs/<id>` for the listing and append `/coordination-issues` for Operational Coordination. Capture through `adb shell screencap -p /sdcard/joblots-capture.png` and `adb pull`. Opening an editor or suggestion form suffices for a read-only walkthrough. Leave inputs and submit controls alone.

If a listing photo is blank, check the QA API's `/api/demo-media/gig-interior-painting.png` for HTTP 200. The isolated backend serves `public/demo-media` under its working directory. The corresponding original assets are under `mobile/assets/demo-media`. Restoring missing static assets in the QA checkout does not require editing the gig.


## Recover a signed-out QA session
The seed migration backend/src/database/migrations/20260707160000-SeedDemoProfilesGigsJobsPosts.ts documents the demo login shared by the two seeded accounts. Read it locally and use it only against the isolated QA API. Keep credentials out of logs and screenshots. An accepted API login proves the credentials, not the active Android identity.

Open joblots:/// and wait until Home renders Explore opportunities and Log in. Tap Log in from Home. A direct /login intent previously produced a navigation warning. If the form disappears or the accessibility tree is empty, compare a fresh screenshot with the tree. Recheck the focused input after the keyboard resizes. Before typing the password, verify that the email matches and the password field is focused. After submit, verify the Home profile name, then the painting title and Gig Worker (Maria) or Gig Owner (Devon) on coordination. Treat any missing check as incomplete.
Verified recovery: Home > Log in worked for Maria. ADB bulk typing truncated the email at 23 characters. If the entered text is an exact prefix, append the missing suffix one character at a time with 400 ms pauses. Verify the full email and password focus, type the seed password with 500 ms pauses, dismiss the keyboard, refresh the bounds and tap Sign in. The painting gig then displayed YOUR ROLE / Gig Worker.

For alert matrix runs, verify both sides of the connection. Confirm the listening QA API process working directory matches the feature checkout (this run used a second API on 38232). A branch Metro pointed at the old 38220 backend could open existing notices and update preferences while new call actions wrote only workspace history. Check a fresh event ID in the recipient inbox. Register the active role after each account switch, wait for Settings confirmation, and verify the active device count before testing push. Record inbox taps, outbox rows, provider receipts, and actual Android tray taps separately.
