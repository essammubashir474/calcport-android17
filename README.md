# Samsung Calculator for non-Samsung phones (Android 17)

Samsung's own Calculator from One UI, made to install and run on phones that are not made by Samsung.

**Port by Essam.**

Some phone calculators read `1,000,000−5%` as 1,000,000 minus 0.05 and answer `999,999.95`. Samsung's reads it as "5% off" and answers `950,000`. This port lets you have that calculator on another brand of phone. No root needed.

> **Status:** tested on an emulator only. It is built for the Honor Win2 (MagicOS 11, Android 17), but it has **not yet been confirmed on that phone or on any real device**. If you try it, please open an issue and say how it went.

## Download

Get the APK from the [latest release](../../releases/latest).

| App | File | Version |
|---|---|---|
| Samsung Calculator | `SamsungCalculator-12.6.00.26-port-v1.apk` | 12.6.00.26 |

SHA-256: `246debd14d620cf4b91f926c5ee82b3c4a30a466c1ab89d5a2f0fb4c60133b25`

It does not install on Android 15 or older. That is Samsung's own minimum for this version of the app.

## Screenshots

| `1,000,000−5%` = `950,000` | Scientific keys | History | Dark mode |
|---|---|---|---|
| ![Main keypad showing 1,000,000 minus 5 percent with the result 950,000](screenshots/percent.jpg) | ![Scientific keypad in portrait](screenshots/scientific.jpg) | ![History panel with earlier calculations](screenshots/history.jpg) | ![Scientific keypad in dark mode](screenshots/dark-scientific.jpg) |

| Unit converter | Unit list | Tip calculator | Converter in dark mode |
|---|---|---|---|
| ![Unit converter, area tab](screenshots/converter.jpg) | ![List of length units](screenshots/converter-units.jpg) | ![Tip calculator tab](screenshots/converter-tip.jpg) | ![Tip calculator in dark mode](screenshots/dark-converter.jpg) |

Scientific panel in landscape:

![Scientific panel in landscape](screenshots/scientific-landscape.jpg)

## What works

Checked on the emulator, by pressing the on-screen keys and reading the display:

- **Arithmetic and percent.** Operator order, brackets, thousands separators, long numbers, and the percent cases: `1,000,000−5%` = `950,000`, `200+10%` = `220`, `200×10%` = `20`.
- **Scientific keys**, in portrait and in the landscape panel: sin, cos, tan, ln, log, roots, powers, π, e.
- **History.** Earlier calculations are listed; tap one to use it again; clear the list.
- **Unit converter.** All nine tabs: area, length, temperature, volume, mass, data, speed, time, tip.
- **Light and dark mode**, rotation, copy and paste, and a half-height multi-window.

## Install

1. Download the APK from the release and open it. Your phone will ask you to allow installing from that source.
2. It installs next to your phone's own calculator and does not replace it. You will have two apps called "Calculator"; Samsung's has the green icon.

Later versions from this repository will be signed with the same key, so they will update it in place.

## What differs from a Galaxy phone

- **No key press sound.** The app plays Samsung's system sound files, which other phones do not have.
- **Touch feedback** is Android's standard keyboard tap, not Samsung's own patterns.
- **No blur** behind toasts and pop-ups. The app's plain backgrounds are used instead.
- **The one-time hint is not shown.** On a Galaxy phone a bubble over the brackets key says "Touch and hold for +/-." on the first launches. The long press itself works.
- **Split screen** is treated as a plain multi-window.

## Known limitations

- **Not confirmed on a real phone yet.** Testing was done on an emulator. Android 17, MagicOS's theme and real hardware are all still open, so expect that something may look or behave differently there.
- **No widgets.** The app's widgets are made for Samsung's lock screen and cover screen, so a normal home screen does not offer them.
- **Samsung-only extras are absent:** fold and cover-screen layouts, DeX, S Pen hover previews, Smart Switch backup of the history, the lock-screen shortcut.
- **The mortgage tab does not appear.** Samsung enables it on Chinese firmware only.
- TalkBack, right-to-left languages, large font sizes, tablets and foldables were not tested.

## What was changed

This is Samsung's app. Its calculation code and its permissions are untouched, and the screens are Samsung's own. The only changes are the ones needed to make it run without Samsung's system software:

- Small stand-in classes answer for the Samsung system parts the app asks about (fold state, S Pen, blur and similar). They all answer "this phone does not have that", and the app already has a plain path for each case.
- Three icons stored in a Samsung-only picture format were converted to standard Android vector icons.
- Two fixes for the standard Android theme: history entries and "Clear history" did not react to taps, and the unit list had square corners behind its rounded card.
- Samsung's signature is replaced by the port's own key, as with any modified app.

No permission was added and no network code was added.

## Privacy

The calculator does not need network access, so you can block it for this app if you want. This is Samsung's app, so its original internet permission and analytics library are still inside. As far as the code shows they stay idle without Samsung's system software, and no network traffic from the app was seen during testing.

## Support my work

This build is free. If it helps you, you can support my work:

- [Buy me a coffee on Ko-fi](https://ko-fi.com/essam474)
- [Donate on Liberapay](https://liberapay.com/essam474)

Thank you!

## Disclaimer

Unofficial. This is a modified build of a Samsung app, signed with a private key, not Samsung's. Not affiliated with or endorsed by Samsung. Use at your own risk.
