# Liquid Island
A Dynamic Island style overlay for Android 12+, tuned for the Galaxy A15 (Kotlin, Jetpack Compose).

**Status:** source complete, **not yet compiled or tested on a device**. The first cloud build is the first real compile.

## Get the APK (no computer tools needed, about 10 minutes of your time)
1. Create a free account at github.com and make a new **private** repository.
2. Unzip this project and upload **everything inside the `LiquidIsland` folder**, including the hidden `.github` folder.
   A computer browser is easiest: "uploading an existing file", then drag the files in.
   If `.github` does not upload, use "Add file > Create new file", name it `.github/workflows/build.yml`, and paste that file's contents.
3. Open the **Actions** tab. "Build APK" runs by itself (or press "Run workflow").
4. Green tick: open the run and download **LiquidIsland-APK** under Artifacts. Unzip it on your phone.
5. Red cross: open the failed step, copy the lines starting with `e:` or `What went wrong`, and send them to Claude.

With Android Studio instead: open the folder and choose Build > Build APK(s) for the release variant.

## Install on the Galaxy A15
1. If installation is blocked: Settings > Security and privacy > **Auto Blocker** > off (turn it back on afterwards).
2. Open the APK and allow your file manager to install unknown apps.
3. Open Liquid Island > **Finish setup** and follow the steps.
4. If a permission is greyed out: App info > ⋮ > **Allow restricted settings**.
5. Some banking apps refuse to run while a third-party accessibility service is on. If yours does, turn the service off and use "Display over other apps".

## Test checklist
| Try | Expect |
|---|---|
| Tap the idle island | Quick panel with timer buttons |
| Play music | Artwork and bars; tap for controls and seek |
| Send yourself a message | Banner; tap for text and actions |
| Call the phone | Answer and decline card |
| Plug in the charger | Charging animation |
| Press volume keys | Volume bar (system panel also shows) |
| Connect Bluetooth headphones | Connected banner |
| Start a timer | Countdown, then alarm notification |
| Navigate in Google Maps | Distance and turn icon |
| Quick settings tile "Island clipboard" | Copied text on the island |

## How it is built
| Folder | Role |
|---|---|
| `core/` | State, priority, settings, timer, permissions |
| `service/` | Notification listener, media, system events, the two overlay hosts, clipboard |
| `overlay/` | The floating window |
| `ui/island/` | Liquid Glass surface and island layouts |
| `ui/` | App screens |

Priority: incoming call, alert, active call, navigation, timer, playing music, progress, paused music.

## Known limits
- Clipboard is read only on request (Android 10+ rule).
- The system volume panel cannot be replaced.
- Calls are detected from the calling app's notification. Speaker and mute are not offered.
- Timers from other apps show only if they use a standard Android chronometer notification; Samsung Clock may not.
- Navigation text depends on what the maps app publishes.
- No blur of only the area behind the pill; optional full-screen blur when expanded, if the phone allows it.
- In compact mode the wider pill can cover some status bar icons. Reduce the width if it bothers you.
- Volume detection uses a system broadcast that Android does not officially document.

## Signing key
`app/personal.keystore` lets new builds update the installed app. Keep your repository private.
