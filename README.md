# Mini Auto Clicker

Free auto clicker for Windows 10/11 (64-bit) and macOS. Record mouse, keyboard and scroll actions once. Replay them with one click, as many times as you need.

- Free for everyone, forever.
- No payment, no account, no sign-up.
- Released under CC0 1.0 Universal (public domain).

## Downloads

| File | What it is |
| --- | --- |
| `MiniAutoClicker-Release.zip` | Full release package: the Windows app, C# source, macOS Swift source and build script, README, PDF guide and CC0 license. |
| `MiniAutoClicker-Documentation.pdf` | The 15-page user guide (A4). |

## Windows

1. Download `MiniAutoClicker-Release.zip` and extract it.
2. Run `MiniAutoClicker.exe` from any folder or USB drive. No installer is needed.
3. If Windows SmartScreen warns, click **More info** and then **Run anyway**.

The app is portable. It makes no registry writes, has no network access and collects no data. It saves one small file, `MiniAutoClicker.ini`, beside the app.

## macOS

The `macOS` folder in the ZIP holds the Swift source and `build-macos.command`. Open the folder in Terminal and run `./build-macos.command`. It needs macOS 12 or newer with Xcode Command Line Tools.

## Features

- Record mouse moves, left/right/middle clicks, drags, vertical and horizontal scroll, keys and key + mouse combinations.
- Replay with repeat count or repeat forever, loop delay and play speed from 0.25x to 4.00x.
- Edit intervals, test one action, delete rows, save and open action lists.
- Start, finish and stop chimes; random timing; shutdown after finish; hidden scheduler.
- Light, dark and transparent themes; always-on-top; custom hotkeys (F5 / F6 / F7 by default).

## License

CC0 1.0 Universal. See `LICENSE`.
