# Dynamic Island for Windows

Control playback, adjust app volume and check the next prayer time from a compact widget that sits above your desktop. Expand it for more controls or move it out of the way when it covers a tab.

**[Download 3.5.2 for Windows x64](https://github.com/AhmedSh3ir/Dynamic-Island/releases/download/v3.5.2/Dynamic-Island-3.5.2-Windows-x64.zip)** · [Release notes](https://github.com/AhmedSh3ir/Dynamic-Island/releases/tag/v3.5.2)

## Getting started

1. Extract the Windows ZIP to a writable folder and run `island.exe`. Keep the `sounds` folder beside it.
2. Allow Windows location access or set your location manually for prayer times.
3. Click the island to expand it. Hold it for half a second and drag to move it. Use the arrow to return it to the top centre.

**Updating?** Exit the old widget first. Replace the executable and sounds in the same folder and keep `island.settings.json` to preserve your preferences.

## Playback and volume

Each supported player gets its own controls. Drag the timeline and release to seek. The timeline appears when the player supports seeking.

The volume row also works with apps that have no playback controls. Click the app name to cycle through active audio sessions. Drag the slider or scroll over the row to change volume by two percentage points per wheel notch. Windows may remember this level for the app.

## Screenshots and recording

Right-click the island to capture the display it sits on. The capture menu also opens your saved files.

| Capture | Format | Folder |
| --- | --- | --- |
| Screenshot | JPG, quality 95 | Pictures / Dynamic Island |
| Screen recording | MP4, H.264 video and stereo AAC audio | Videos / Dynamic Island |

Recording starts after a three-second countdown. Drag the timer to move it. Pause, resume or mute either source from the toolbar. The two lower sliders adjust system audio and microphone levels in the recorded mix only. Both sources share one stereo track.

## Prayer times and preferences

- Check local prayer times, the countdown to the next prayer and dhikr. Press Stop to silence the adhan.
- Click the moon in the system tray to choose a theme or adjust preferences. CPU and RAM readings are optional.
- New installations start automatically at sign-in. Right-click the island and uncheck **التشغيل مع الويندوز** to turn this off.

## Requirements

Windows 10 version 1809 or newer, x64. Windows N editions need the Media Feature Pack for recording. To record your microphone, allow microphone access for desktop apps.

This repository distributes the Windows build only. Choose the Windows x64 ZIP under Releases. GitHub’s automatic source archives contain repository documentation.
