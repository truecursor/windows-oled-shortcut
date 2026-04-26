# OLED Black Screen Shortcut for Windows

A simple Windows setup that lets you instantly launch the built-in blank screensaver with a keyboard shortcut.
I made this for OLED monitor users who want a quick way to black out the screen when stepping away from the PC without putting the whole computer to sleep.
This is not a full app. It is a lightweight shortcut method using Windows' built-in screensaver system.

## What This Does

This shortcut starts the Windows blank screensaver immediately.
It is useful for:

- OLED monitor users
- Quick breaks
- Hiding static desktop windows
- Keeping the PC awake while the screen is black
- Quickly blanking the screen without installing extra software
- Reducing the amount of time static content stays on-screen

## Requirements

- Windows 10 or Windows 11
- A keyboard
- No extra apps required

## Setup Guide

### Step 1: Create a New Shortcut

Right-click on your desktop.

Choose:

```txt
New > Shortcut
```

![Create Shortcut](screenshots/01-create-shortcut.png)

### Step 2: Enter the Screensaver Command

When Windows asks for the location of the item, paste this:

```txt
C:\Windows\System32\scrnsave.scr /s
```

Then click **Next**.

![Shortcut Target](screenshots/02-shortcut-target.png)

### Step 3: Name the Shortcut

Name it something simple, such as:

```txt
ScreenSaver
```

Then click **Finish**.

### Step 4: Add a Keyboard Shortcut

Right-click the new shortcut and choose:

```txt
Properties
```

Go to the **Shortcut** tab.

Make sure the target is:

```txt
C:\Windows\System32\scrnsave.scr /s
```

Click inside the **Shortcut key** box.

Press the key combination you want to use.

Recommended shortcut:

```txt
Ctrl + Alt + B
```

B stands for Black Screen or Blank Screen.

Then click **Apply**, then **OK**.

![Shortcut Properties](screenshots/03-shortcut-properties.png)

### Step 5: Test It

Press your keyboard shortcut.

Example:

```txt
Ctrl + Alt + B
```

Your screen should go black.

Move your mouse or press any key to exit the screensaver.

## How to Undo It

Delete the shortcut from your desktop.

That removes the keyboard shortcut too.

## Troubleshooting

### The shortcut does not work

Make sure the target is exactly:

```txt
C:\Windows\System32\scrnsave.scr /s
```

Make sure there is a space before `/s`.

### The keyboard shortcut does not work

Try using a different shortcut combination. Some key combinations may already be used by Windows, your keyboard software, or another app.

### The screen is only black

That is normal. This uses the Windows blank screensaver, so the screen is supposed to go black. (duh)

### The shortcut only works when it is on the desktop

Windows shortcut hotkeys usually work best when the shortcut is on the desktop or in the Start Menu folder. If the hotkey stops working, try keeping the shortcut on the desktop. There is a short delay when launching it.

## Notes for OLED Users

This shortcut is meant for quick breaks. For longer breaks, it is still better to let the monitor sleep or turn it off. This setup is mainly for people who want a fast black-screen shortcut without installing a redundant background app.

## Why I Made This

I use an OLED monitor and wanted a simple way to black out my screen when stepping away from my desk + my built-in monitor autosleep is janky. I did not want to install a full utility just to do something this basic, so I used Windows' built-in blank screensaver and added a keyboard shortcut to it.

## Project Status

This repo is intentionally simple. The goal is to document a quick Windows shortcut method for launching the blank screensaver without needing extra software. I may experiment with a full OLED utility later, but this repo is mainly meant to stay as a lightweight guide.
