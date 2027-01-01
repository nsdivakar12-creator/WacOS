# WacOS-with-original-apple-logo-and-MenuBar-fix-LATEST-74-BUILD-
# WacOS Sequoia update

**Community build for Windows 11 x64 · Based on WacOS Build 74**

This update brings a new window layout panel to the Sequoia theme and fixes **15+ glitches** across the Smart Menu Bar, window controls and file transfers.

## Installation

**The release ZIP includes every feature and fix listed below.** You don’t need to build WacOS, copy files into the installation folder or install Green Panel separately.

1. Download the updated WacOS Sequoia release ZIP.
2. Right-click the ZIP, choose **Extract All**, then open the extracted folder.
3. Open the installer and click **Install**.

Once installation finishes, open WacOS and hover over a window’s green button to try the new panel.

## Desktop and file fixes

| What changed | What you’ll see |
| --- | --- |
| Apple logo | I replaced the original WacOS menu bar logo with the Apple logo. |
| Smart Menu Bar | The Smart Menu Bar works again. |
| Wallpaper colours | The menu bar now adapts its colour to the desktop wallpaper. |
| Window controls | I fixed visual glitches in the red close, yellow minimise and green maximise icons. |
| File transfers | I resolved the issues affecting both uploads and downloads. |

<p align="center">
  <img src="./assets/menu-bar-comparison.png" width="840" alt="Illustration of the Apple logo, menu bar and three window controls against warm and cool wallpapers">
  <br>
  <em>Illustration of the menu bar and window controls with two example wallpapers.</em>
</p>

## Green Panel for Sequoia

I replaced the text menu with eight layout icons in two rows. A blue highlight follows the pointer. The panel uses a translucent **`#1B1B1B`** background at **74% opacity**, with blur, rounded corners and no white outline. At 100% display scaling, it measures 248 × 153 pixels.

| Standard layouts | Hold Alt | Full-screen options |
| :---: | :---: | :---: |
| ![Three-window layout highlighted in blue](./assets/sequoia-layouts.png) | ![Upper-right corner layout highlighted while holding Alt](./assets/sequoia-alt.png) | ![Full-screen submenu with left, right and restore options](./assets/sequoia-fullscreen.png) |

*These three images come from the interactive panel preview. The tint varies with the wallpaper behind the panel.*

The panel runs inside `WacOSShell.exe` and opens with WacOS. I removed the old text menu and added a check to prevent two panels from opening at once. The separate Green Panel tray app is no longer needed.

I added hover handling for Settings, Activity Monitor, Finder, Calculator, Preview, Archive Utility, Notes and Terminal. Maps and App Store still need live testing with the standard WacOS title-bar controls.

<details>
<summary>View the panel on a transparent background</summary>

<p align="center">
  <img src="./GreenPanel-1B1B1B.png" width="372" alt="The Sequoia panel without a wallpaper or active selection">
</p>

</details>

### How to use it

| Action | Result |
| --- | --- |
| Hover over the green window button | Open the panel |
| Select a top-row icon | Move the window to the left, right, top or bottom half |
| Select a second-row icon | Fill the workspace or arrange windows in two, three or four sections |
| Hold **Alt** | Show alternate layouts, including corners and centring |
| Select the bottom row | Open full-screen, side-by-side and restore options |
| Right-click in the submenu | Return to the main panel |
| Press **Esc** | Close the panel |

## Credits

> **Congratulations, [@renzyxreal](https://github.com/renzyxreal), on the original [WacOS implementation](https://github.com/renzyxreal/WacOS)!** Thank you for sharing the source. Your work on window positioning and the green button gave me a starting point for the Sequoia panel.

This is an independent community update. The original WacOS implementation belongs to its authors and remains subject to the [WacOS license](https://github.com/renzyxreal/WacOS/blob/build-74/LICENSE).
