# DOWNLOAD AMBIENT
<a href="https://github.com/a777-rfc0182/ambient/releases">
  <img src="https://img.shields.io/badge/Download-AMBIENT_v3-8B0000?style=for-the-badge" height="45" alt="Download AMBIENT v3">
</a>

# AMBIENT

AMBIENT is a minimalist, customizable text launcher for Rainmeter on Windows. It shows your shortcuts as a quiet vertical list of names on the desktop, and you manage them through a built-in graphical manager.\

**Updated to Version 3.**


## What’s new in v3

Compared with 2.7 Alpha:

- **Focused hover zoom.** Only the name under your mouse grows and brightens. Its neighbors stay the same size and in place.
- **Click feedback.** A clicked name briefly grows a little more.
- **Cleaner look.** The oval background glow, the cursor-proximity zoom and the elastic movement have been removed.
- **Welcome guide.** A short first-run guide shows you how to use AMBIENT and its manager.
- **New default shortcuts.** This PC, Settings, Recycle Bin, Task Manager, Power Off and Mute.
- **Better manager.** New banner, clearer buttons, text colors, a draggable option and Restore defaults.

## Features

- Minimal text-only launcher
- Shortcuts for applications, files, folders, websites, commands and special Windows locations
- Graphical manager to add, edit, delete and reorder shortcuts
- Smooth hover animation
- Layout generated automatically from your shortcut list
- Shows the title “AMBIENT” when there are no shortcuts
- Draggable by default (change it in the manager or in Rainmeter), snaps to screen edges and stays on screen

## Installation

1. Install [Rainmeter](https://www.rainmeter.net/) 5.0.2 or newer.
2. Download `AMBIENT_V3.rmskin` from the Releases page.
3. Double-click the file and install it through Rainmeter Skin Installer.
4. Follow the welcome guide. You can also load `AMBIENT\AMBIENT.ini` from Rainmeter’s Manage window.

## Managing shortcuts

Load `AMBIENT\Manager\AMBIENT-Manager.ini` to open the AMBIENT Manager. It uses Windows PowerShell.

1. Add, edit, delete or reorder your shortcuts.
2. Optionally set your text colors.
3. Click **Save changes** to update the desktop launcher.

If something goes wrong, click **Restore defaults** to bring back the original shortcuts. This replaces your own shortcuts.

| Type | Target example |
| --- | --- |
| Application | `chrome`, or browse to an `.exe` |
| File | Browse to any file |
| Folder | `%USERPROFILE%\Downloads` |
| Website | `github.com` |
| Command | A PowerShell command, run in a hidden window |
| Special | `shell:RecycleBinFolder` |

Command shortcuts run with your user permissions, so only add commands you understand and trust.

## Editing shortcuts and appearance

**Use the AMBIENT Manager to edit your shortcuts and text colors. Avoid editing the `.inc` files by hand.** `Shortcuts.inc` is generated automatically, so manual changes to it are overwritten.

## Coming in later versions

- Fonts, including custom fonts
- Font size
- Spacing
- Animation settings
- Scrolling for long shortcut lists

## License

AMBIENT is created by RFC0182/Suhaan Ahmed and released under the [MIT License](LICENSE). You can modify and share it, but copies must keep the copyright and license notice.
