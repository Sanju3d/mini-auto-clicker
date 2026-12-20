# Usage

## Quick start in five steps

1. **Start the app.** Double-click `MiniAutoClicker.exe`. A small window opens.
2. **Click Record** (red) or press **F5**. The button changes to *Stop Rec* and the status line shows RECORDING.
3. **Do the task once.** Move the mouse, click, drag, scroll and type in the program you want to automate. Actions over the Mini Auto Clicker window itself are not recorded.
4. **Stop recording.** Click *Stop Rec* or press **F5** / **F7**. Each action now appears as one row in the table.
5. **Click Play** (green) or press **F6**. The app repeats your actions. Set **Repeat** times or click the blue **∞** button to repeat forever. Press **F7** to stop.

> **Tip:** Keep the target window in the same place and size as when you recorded. Playback uses the recorded screen positions.

## What gets recorded

- Mouse moves with their screen position.
- Left, right and middle clicks.
- Drags (mouse button down and up).
- Vertical and horizontal mouse scroll, with the wheel amount.
- Keys (key down and key up), including shortcuts such as **Ctrl + click**.
- Any mix of keys and mouse actions, in the same order.

## The action list

Every action is one row with four columns: **#**, **Action**, **Mouse position / key**, and **Interval (ms)** (the time since the row before it).

- **Double-click a row's #, Action or position cell** to test only that one action.
- **Double-click the Interval cell** to change the delay. Type the new number and press Enter.
- **Click a row and press Delete** to remove it.
- **Floppy disk icon** saves the list to a file. **Folder icon** opens a saved list. **Trash can** clears the list.
- A new recording starts with an empty list. Save first if you need the old list.

## Playing back

- **Repeat times:** play the list 1 to 2,000,000,000 times.
- **Repeat forever (∞):** loop the list until you stop it. Blue means on.
- **Loop delay:** pause between loops (in Settings).
- **Play speed:** 0.25x to 4.00x. 1.00x is the recorded speed.
- **Chimes:** a rising chime starts playback, a three-note chime marks a normal finish, and a lower chime marks a manual or scheduled stop.
- **Test one action:** double-click the row. The app performs only that action.
