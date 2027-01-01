# WacOS (Mac like UI in Windows)
# updated 74 build(latest)

<div align="center">

<img src="https://raw.githubusercontent.com/renzyxreal/WacOS/build-74/docs/logo-256.png" alt="WacOS Logo" width="150" height="150">

<h1>WacOS Enhanced Edition</h1>

<p>A refined macOS experience for Windows 11.</p>

<a href="https://github.com/nsdivakar12-creator/WacOS/releases/latest">
  <img src="https://img.shields.io/badge/Download-Latest_Version-0078D4?style=for-the-badge&logo=github&logoColor=white">
</a>

<a href="https://github.com/nsdivakar12-creator/WacOS/releases">
  <img src="https://img.shields.io/badge/View-All_Releases-24292F?style=for-the-badge&logo=github&logoColor=white">
</a>

<br><br>

<img src="https://img.shields.io/badge/Windows-11-0078D4?style=flat-square">
<img src="https://img.shields.io/badge/Build-74-success?style=flat-square">
<img src="https://img.shields.io/badge/Bug_Fixes-15+-orange?style=flat-square">

</div>

---

**Community update for Windows 11 x64 · Based on [WacOS Build 74](https://github.com/renzyxreal/WacOS/releases/tag/build-74)**

I built a dedicated window layout panel for Sequoia and a Smart Menu Bar that gets out of the way in full screen. I also fixed **15+ bugs and visual glitches**, including the delay when starting uploads and downloads.

## Smart Menu Bar

When a window enters full screen, the menu bar hides automatically. Move the pointer to the **top edge of the screen** to bring it back. You can use the menus without leaving full screen.

![The menu bar hides in full screen and reappears when the pointer reaches the top edge](smart-menu-bar.png)

*Illustration of the two full-screen menu states.*

## A dedicated panel for all versions

Hover over a window’s **green button** to open the panel. Eight icons show where your window will go, and a blue highlight follows the pointer. Hold **Alt** for corner layouts and centring, or select the bottom row for full-screen options.

| Standard layouts | Alternate layouts with Alt |
| :---: | :---: |
| ![Three-window layout highlighted in blue](sequoia-layouts.png) | ![Upper-right corner selected while holding Alt](sequoia-alt.png) |

| Full-screen options | Panel without wallpaper |
| :---: | :---: |
| ![Full-screen, left, right and restore options](sequoia-fullscreen.png) | ![Graphite panel with no active selection](GreenPanel-1B1B1B.png) |

*Screenshots from the interactive panel preview. The translucent background picks up colours from the wallpaper.*

I made the panel more efficient by moving it into `WacOSShell.exe`. It runs with WacOS, so there’s no separate tray app to keep open. I also removed the old text menu and prevented duplicate panels from opening.

The panel measures **248 × 153 pixels** at 100% scaling. It uses a blurred `#1B1B1B` background at 74% opacity, rounded corners and no outer border.

### Window shortcuts

| Action | Result |
| --- | --- |
| Select a top-row icon | Move the window to the left, right, top or bottom half |
| Select a second-row icon | Fill the workspace or arrange windows in two, three or four sections |
| Right-click inside the full-screen submenu | Return to the main panel |
| Press **Esc** | Close the panel |

I added hover handling for Settings, Activity Monitor, Finder, Calculator, Preview, Archive Utility, Notes and Terminal.

## Desktop and file transfer fixes

- **Apple logo.** I replaced the WacOS menu bar icon with the original Apple logo for a closer match to macOS.
- **Wallpaper colours.** The menu bar now adapts its colour to the desktop wallpaper.
- **Window controls.** I fixed visual glitches in the red close, yellow minimise and green maximise buttons.
- **Uploads and downloads.** I fixed the delay between choosing a file and the transfer starting.

![Apple logo and window controls with menu bar colours that adapt to warm and cool wallpapers](menu-bar-comparison.png)

*Illustration of the menu bar and window controls against two different wallpapers.*

## Installation

The **WacOS Sequoia release ZIP** includes all the features and fixes above. No separate panel installation or manual build is required.

1. Download the WacOS Sequoia release ZIP.
2. Right-click it, choose **Extract All**, then open the extracted folder.
3. Open the installer and click **Install**.

Once WacOS starts, hover over a green window button to try the panel. Enter full screen and move the pointer to the top edge to try the Smart Menu Bar.

## Credits

**Congratulations, [@renzyxreal](https://github.com/renzyxreal), on creating [WacOS](https://github.com/renzyxreal/WacOS)!** Thank you for sharing the source and making it possible to build on your work. Your window controls and layout system gave me the starting point for the Sequoia panel.

This is an independent community update. The original project remains subject to the [WacOS licence](https://github.com/renzyxreal/WacOS/blob/build-74/LICENSE).
