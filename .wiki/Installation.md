# Installation

## Windows

1. Download `MiniAutoClicker-Release.zip` and extract it.
2. Run `MiniAutoClicker.exe` from any folder or USB drive. No installer and no admin rights are needed.
3. If Windows SmartScreen warns, click **More info** and then **Run anyway**. The app is not code-signed.
4. To remove it, delete the app file and `MiniAutoClicker.ini`.

## macOS

The `macOS` folder in the ZIP holds the Swift source and `build-macos.command`. It is source and a build script, not a prebuilt app.

1. Install Xcode Command Line Tools: `xcode-select --install`
2. In the `macOS` folder, run `./build-macos.command`. It creates `MiniAutoClicker.app`.
3. Open the app and allow Accessibility and Input Monitoring in System Settings → Privacy & Security.
