# CalcPort

A One UI style calculator for phones that are not made by Samsung. Built for Android 17.

**CalcPort is an unofficial port of Samsung's Calculator app, by Essam.** It is Samsung's app with the changes needed to run on other phones, plus a quick-settings tile. It is not made, endorsed or supported by Samsung.

Some phone calculators read `1,000,000−5%` as 1,000,000 minus 0.05 and answer `999,999.95`. This one reads it as "5% off" and answers `950,000`. No root needed.

> **Status:** running on an Honor Win2 (MagicOS 11, Android 17): it installs and runs, and the quick-settings tile works there (checked with v2; v3 only enlarges the tile's icon). The detailed feature checks listed below were done on an emulator. Other phones are untested; if you try it, please open an issue and say how it went.

## Download

Get the APK from the [latest release](../../releases/latest).

| File | Based on | Port version |
|---|---|---|
| `CalcPort-12.6.00.26-v3.apk` | Samsung Calculator 12.6.00.26 | v3 |

SHA-256: `7fdf5fdbaaa9d974f219307e299aa6062bf1e56373fa20d15b384d3026cb69ba`

It does not install on Android 15 or older. That is the original app's own minimum for this version.

## Screenshots

| `1,000,000−5%` = `950,000` | Scientific keys | History | Dark mode |
|---|---|---|---|
| ![Main keypad showing 1,000,000 minus 5 percent with the result 950,000](screenshots/percent.jpg) | ![Scientific keypad in portrait](screenshots/scientific.jpg) | ![History panel with earlier calculations](screenshots/history.jpg) | ![Scientific keypad in dark mode](screenshots/dark-scientific.jpg) |

| Unit converter | Unit list | Tip calculator | Converter in dark mode |
|---|---|---|---|
| ![Unit converter, area tab](screenshots/converter.jpg) | ![List of length units](screenshots/converter-units.jpg) | ![Tip calculator tab](screenshots/converter-tip.jpg) | ![Tip calculator in dark mode](screenshots/dark-converter.jpg) |

Scientific panel in landscape:

![Scientific panel in landscape](screenshots/scientific-landscape.jpg)

Quick-settings tile:

![Calculator tile in the quick-settings panel](screenshots/tile.jpg)

## What works

- **Arithmetic and percent.** Operator order, brackets, thousands separators, long numbers, and the percent cases: `1,000,000−5%` = `950,000`, `200+10%` = `220`, `200×10%` = `20`.
- **Scientific keys**, in portrait and in the landscape panel: sin, cos, tan, ln, log, roots, powers, π, e.
- **History.** Earlier calculations are listed; tap one to use it again; clear the list.
- **Unit converter.** All nine tabs: area, length, temperature, volume, mass, data, speed, time, tip.
- **Light and dark mode**, rotation, copy and paste, and a half-height multi-window.
- **Quick-settings tile** (added by the port). A "Calculator" button for the pull-down panel that opens the app. Add it from your panel's edit screen.

## Install

1. Download the APK from the release and open it. Your phone will ask you to allow installing from that source.
2. It installs next to your phone's own calculator and does not replace it. You will have two apps called "Calculator"; this one has the green icon.
3. Optional: open your quick-settings panel, tap edit, and add the "Calculator" tile.

New versions from this repository are signed with the same key, so they update the app in place.

## What differs from a Galaxy phone

- **No key press sound.** The app plays Samsung's system sound files, which other phones do not have.
- **Touch feedback** is Android's standard keyboard tap, not Samsung's own patterns.
- **No blur** behind toasts and pop-ups. The app's plain backgrounds are used instead.
- **The one-time hint is not shown.** On a Galaxy phone a bubble over the brackets key says "Touch and hold for +/-." on the first launches. The long press itself works.
- **Split screen** is treated as a plain multi-window.

## Known limitations

- **Checked on one phone.** Other phones and other system themes may show something that looks or behaves differently.
- **No home-screen widgets.** The original's widgets are made for Samsung's lock screen and cover screen, so a normal home screen does not offer them.
- **Samsung-only extras are absent:** fold and cover-screen layouts, DeX, S Pen hover previews, Smart Switch backup of the history, the lock-screen shortcut.
- **The mortgage tab does not appear.** The original enables it on Chinese firmware only.
- TalkBack, right-to-left languages, large font sizes, tablets and foldables were not tested.
- Tapping the tile while the phone is locked was not tested.

## What was changed

The calculation code and the permissions are the original's, untouched, and the screens are the original's own. The changes:

- Small stand-in classes answer for the Samsung system parts the app asks about (fold state, S Pen, blur and similar). They all answer "this phone does not have that", and the app already has a plain path for each case.
- Three icons stored in a Samsung-only picture format were converted to standard Android vector icons.
- Two fixes for the standard Android theme: history entries and "Clear history" did not react to taps, and the unit list had square corners behind its rounded card.
- A quick-settings tile was added. It only opens the app.
- The original signature is replaced by the port's own key, as with any modified app.

No permission was added and no network code was added.

## Privacy

The calculator does not need network access, so you can block it for this app if you want. The original's internet permission and analytics library are still inside. As far as the code shows they stay idle without Samsung's system software, and no network traffic from the app was seen during testing.

## Support my work

This build is free. If it helps you, you can support my work:

- [Buy me a coffee on Ko-fi](https://ko-fi.com/essam474)
- [Donate on Liberapay](https://liberapay.com/essam474)

Thank you!

## Disclaimer

Unofficial. This is a modified build of Samsung's Calculator app, signed with a private key, not Samsung's. "Samsung", "Galaxy" and "One UI" are trademarks of Samsung Electronics; they are used here only to say what this port is based on. Not affiliated with or endorsed by Samsung. Use at your own risk.
