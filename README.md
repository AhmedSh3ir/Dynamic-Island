# Dynamic Island for Windows

Control playback, adjust app volume and check the next prayer time from a compact widget that sits above your desktop. Expand it for more controls or move it out of the way when it covers a tab.

**[Download 3.6.4 for Windows x64](https://github.com/AhmedSh3ir/Dynamic-Island/releases/download/v3.6.4/Dynamic-Island-3.6.4-Windows-x64.zip)** · [Release notes](https://github.com/AhmedSh3ir/Dynamic-Island/releases/tag/v3.6.4)

<p align="center">
  <img src="screenshots/compact.png" width="310" alt="Compact Graphite island showing the next prayer, countdown and clock"><br>
  <img src="screenshots/graphite.png" width="420" alt="Expanded Graphite island with the prayer schedule, playback controls and app volume">
</p>
<p align="center"><sub>Graphite · Compact and expanded views in 3.6.3 with sample data.</sub></p>

**[What’s new in 3.6.4](https://github.com/AhmedSh3ir/Dynamic-Island/releases/tag/v3.6.4)** · The timeline stays at the live edge on KICK in Brave. Drag left to rewind one step. The widget also checks the media title before seeking when tabs switch.

## Getting started

1. Extract the Windows ZIP to a writable folder and run `island.exe`. Keep the `sounds` folder beside it.
2. Allow Windows location access or set your location manually for prayer times.
3. Click the island to expand it. Hold it for half a second and drag to move it. Use the arrow to return it to the top centre.

**Updating?** Exit the old widget first. Replace the executable and sounds in the same folder and keep `island.settings.json` to preserve your preferences.

## Visibility and displays

| Action | How |
| --- | --- |
| Hide or restore the island | Press **Ctrl + Alt + I**. If the shortcut is taken, click the moon in the notification area to restore the widget. |
| Hide during full-screen games and videos | Enabled by default on the island’s display. Right-click the island or tray moon to toggle **إخفاء عند ملء الشاشة**. The keyboard shortcut has its own switch. |
| Move to another monitor | Right-click and choose **نقل إلى شاشة**, or hold and drag. The island remembers its position and adapts to display scaling. |
| Disconnect a display | The island falls back to the primary display until the selected monitor returns. |

Hiding the island keeps adhan reminders active. Right-click the tray moon to stop the adhan while the island is hidden. A borderless window covering the entire display can also trigger automatic hiding.

## Graphite and animation

Graphite highlights the next prayer and the play/pause button in warm gold. The clock, prayer schedule and media controls appear in sequence as the panel springs open. Version 3.6.2 reduces CPU work by reusing the background during transitions and grouping identical pixel changes. It releases temporary drawing buffers when the animation ends.


## Playback and volume

<p align="center"><img src="screenshots/players.png" width="420" alt="Amethyst theme with separate Spotify and Chrome playback controls and a volume slider"></p>

Each supported player gets its own controls. Drag the timeline and release to seek. For KICK in Brave, keep the tab in front and focus the video before dragging back from live. The player sets the rewind step and determines how far you can seek through Windows.

The app name comes first in the volume row. **Spotify 1/2** means Spotify is selected out of two active audio sessions. The index appears only when Windows reports more than one active audio session, while the percentage shows the selected app's volume. The bar under the prayer schedule shows how much time has passed since the previous prayer.

The volume row also works with apps that have no playback controls. Click the app name to cycle through active audio sessions. Drag the slider or scroll over the row to change volume by two percentage points per wheel notch. Windows may remember this level for the app.

## Screenshots and recording

<p align="center"><img src="screenshots/recorder.png" width="460" alt="Recording toolbar with separate microphone and system audio levels, pause and stop"></p>

Right-click the island to capture the display it sits on. The capture menu also opens your saved files.

| Capture | Format | Folder |
| --- | --- | --- |
| Screenshot | JPG, quality 95 | Pictures / Dynamic Island |
| Screen recording | MP4, H.264 video and stereo AAC audio | Videos / Dynamic Island |

Recording starts after a three-second countdown. Drag the timer to move it. Pause, resume or mute either source from the toolbar. The two lower sliders adjust system audio and microphone levels in the recorded mix only. Both sources share one stereo track.

## Prayer times and adhan

Check the next prayer countdown, daily schedule and dhikr. Right-click **مواقيت الصلاة والأذان** to adjust the schedule for your location.

- Choose the Egyptian, Muslim World League, ISNA, Karachi or Umm al-Qura preset, or set custom Fajr and Isha angles. Selecting an angle activates the custom method.
- Choose the standard or Hanafi Asr calculation, show or hide sunrise, and toggle rounding up to the next minute.
- Enable the adhan for individual prayers or switch it off globally. Click the tray moon to set volume and quiet hours, including periods that cross midnight.

Check the resulting times against your local prayer schedule.

## Desktop preferences

<p align="center"><img src="screenshots/preferences.png" width="410" alt="Eight themes, adhan volume, quiet hours and widget size"></p>

Click the tray moon to choose a theme and compact sizing. CPU and RAM readings are optional. New installations start automatically at sign-in. Right-click the island and uncheck **التشغيل مع الويندوز** to turn this off.


## Requirements

Windows 10 version 1809 or newer, x64. Windows N editions need the Media Feature Pack for recording. To record your microphone, allow microphone access for desktop apps.

This repository distributes the Windows build only. Choose the Windows x64 ZIP under Releases. GitHub’s automatic source archives contain the README and screenshots.

License: free to use; see LICENSE.

## Credits

The adhan audio bundled in the release (`sounds/adhan.mp3`) is recited by Mishary Rashid Alafasy.
