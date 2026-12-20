# Mini Auto Clicker

**Free auto clicker and macro recorder for Windows 10/11 (64-bit) and macOS.**

Record mouse clicks, moves, drags, scroll and keyboard actions once. Then replay them with one click, as many times as you need.

- Free for everyone, forever.
- No payment, no account, no sign-up.
- No installer, no registry writes, no network, no telemetry.
- Released under CC0 1.0 Universal (public domain).

---

## What is Mini Auto Clicker?

Mini Auto Clicker is a small portable program that watches what you do with your mouse and keyboard, stores each action in a list, and plays the list back for you.

It is useful when you must repeat the same small task many times:

- Clicking the same button again and again in a game or an app.
- Filling the same form fields on many pages.
- Running a long series of clicks in a test or a demo.
- Repeating a keyboard shortcut or a scroll action at a set time.
- Keeping a program awake with small periodic clicks.

You do **not** need to write code or scripts. Just press **Record**, do the task once, and then press **Play**.

The app is one file, `MiniAutoClicker.exe`. Copy it to any folder or a USB drive and run it. Nothing is installed.

---

## Screenshots

| Main window | Recording |
| --- | --- |
| ![Main window with recorded actions](images/screenshot-light.png) | ![Recording state with Stop Rec button](images/screenshot-recording.png) |
| **Settings** | **Hidden scheduler** |
| ![Settings card with hotkeys, timing, sound and hidden options](images/screenshot-settings.png) | ![Scheduler card with start and stop modes](images/screenshot-schedule.png) |
| **Dark theme** | **Playing** |
| ![Dark theme](images/screenshot-dark.png) | ![Playing state with Stop button](images/screenshot-playing.png) |

---

## How to use it

### Quick start in five steps

1. **Start the app.** Double-click `MiniAutoClicker.exe`. A small window opens.
2. **Click Record** (red) or press **F5**. The button changes to *Stop Rec* and the status line shows RECORDING.
3. **Do the task once.** Move the mouse, click, drag, scroll and type in the program you want to automate. Actions over the Mini Auto Clicker window itself are not recorded.
4. **Stop recording.** Click *Stop Rec* or press **F5** / **F7**. Each action now appears as one row in the table.
5. **Click Play** (green) or press **F6**. The app repeats your actions. Set **Repeat** times or click the blue **∞** button to repeat forever. Press **F7** to stop.

> **Tip:** Keep the target window in the same place and size as when you recorded. Playback uses the recorded screen positions.

### What gets recorded

- Mouse moves with their screen position.
- Left, right and middle clicks.
- Drags (mouse button down and up).
- Vertical and horizontal mouse scroll, with the wheel amount.
- Keys (key down and key up), including shortcuts such as **Ctrl + click**.
- Any mix of keys and mouse actions, in the same order.

### The action list

Every action is one row with four columns: **#**, **Action**, **Mouse position / key**, and **Interval (ms)** (the time since the row before it).

- **Double-click a row's #, Action or position cell** to test only that one action.
- **Double-click the Interval cell** to change the delay. Type the new number and press Enter.
- **Click a row and press Delete** to remove it.
- **Floppy disk icon** saves the list to a file. **Folder icon** opens a saved list. **Trash can** clears the list.
- A new recording starts with an empty list. Save first if you need the old list.

### Playing back

- **Repeat times:** play the list 1 to 2,000,000,000 times.
- **Repeat forever (∞):** loop the list until you stop it. Blue means on.
- **Loop delay:** pause between loops (in Settings).
- **Play speed:** 0.25x to 4.00x. 1.00x is the recorded speed.
- **Chimes:** a rising chime starts playback, a three-note chime marks a normal finish, and a lower chime marks a manual or scheduled stop.
- **Test one action:** double-click the row. The app performs only that action.

### Settings and hidden options

Open Settings with the gear icon. Hidden options stay here so the main card stays clean.

- **Hotkeys:** Record, Play and Stop. Defaults are **F5**, **F6** and **F7**. Click a field, then press any key or key combination. Esc cancels. Right-click the big Record or Play button to change its hotkey quickly.
- **Loop delay (ms)** and **Play speed**.
- **Sound:** On or Off for clicks and chimes.
- **Randomize timing:** adds about ±20% variation to action gaps and loop delay.
- **Shutdown after finish:** turns off the computer after playback finishes all loops normally. Off by default. You get a warning when you turn it on. Manual stop and Repeat forever never shut down.
- **Schedule:** opens the hidden scheduler (also the clock icon in the top bar). It starts and/or stops playback at a set date and time or after a delay. Click **Arm schedule** to arm it and **Disarm** to cancel. Keep the app open while a schedule is armed.
- **Reset hotkeys:** back to F5, F6 and F7.

### Window and themes

- Top bar, left to right: **Scheduler** (clock), **Theme** (half-circle: Light → Dark → Transparent), **Pin** (always on top), **Settings** (gear), **Minimize**, **Close**.
- Every button, icon, number field and the table has a tooltip. Hover over it and wait a moment.
- Settings and your hotkeys are saved in `MiniAutoClicker.ini` beside the app. Delete that file to return to the defaults.

### Saved files

- **Action list:** plain text, suggested extension `.mac` (`.txt` also works). First line `MiniAutoClickerList 3`, then one action per line with fields `Kind X Y Vk Ext TimeMs HoldMs Delta`.
- **Settings:** `MiniAutoClicker.ini` beside the app (theme, sound, repeat, delay, speed, pin, hotkeys, random timing, shutdown).

---

## Downloads

| File | What it is |
| --- | --- |
| [MiniAutoClicker-Release.zip](MiniAutoClicker-Release.zip) | Full release package: Windows app, C# source, macOS Swift source and build script, README, PDF guide and CC0 license. |
| [MiniAutoClicker-Documentation.pdf](MiniAutoClicker-Documentation.pdf) | The 15-page user guide (A4) with every window and option explained. |

### Windows

1. Download `MiniAutoClicker-Release.zip` and extract it.
2. Run `MiniAutoClicker.exe` from any folder or USB drive. No installer and no admin rights are needed.
3. If Windows SmartScreen warns, click **More info** and then **Run anyway**. The app is not code-signed.
4. To remove it, delete the app file and `MiniAutoClicker.ini`.

### macOS

The `macOS` folder in the ZIP holds the Swift source and `build-macos.command`. It is source and a build script, not a prebuilt app.

1. Install Xcode Command Line Tools: `xcode-select --install`
2. In the `macOS` folder, run `./build-macos.command`. It creates `MiniAutoClicker.app`.
3. Open the app and allow Accessibility and Input Monitoring in System Settings → Privacy & Security.

---

## What is in the release ZIP

| Path | Contents |
| --- | --- |
| `MiniAutoClicker.exe` | The Windows app, portable, x64. |
| `source/` | C# source (`app.cs`, `ui.cs`), `build.cmd` and `icon.ico`. |
| `macOS/` | Swift source (`MiniAutoClicker.swift`), `build-macos.command` and notes. |
| `README.txt` | Plain-text help file. |
| `MiniAutoClicker-Documentation.pdf` | The 15-page illustrated user guide. |
| `LICENSE.txt` | CC0 1.0 Universal license text. |

---

## Good to know

- **No data leaves your computer.** The app has no network access, no telemetry, no accounts and no logs. It reads only the system theme and writes only its settings file.
- **Use it where automation is allowed.** Many online games and services ban auto clickers and macro recorders. Check the rules first.
- **Windows timer accuracy** is about 1–15 ms. Very small gaps may not be exact.
- **If a key or button stays held,** press the Stop hotkey once, or press that key by hand.
- **Turn off Randomize timing** when a task needs exact timing.
- **SmartScreen warning:** click More info → Run anyway only if you trust where you got the file.
- **Keep the same display scaling and monitor setup** as when you recorded.

---

## License

CC0 1.0 Universal (public domain). You may use, copy, share, change and sell it. No permission needed. See [LICENSE](LICENSE).
