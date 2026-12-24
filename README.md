# Headfit

Fits a clean head, such as a MetaHuman head, onto a high-poly head. You click matching spots on both, press Fit, and get the clean head in its new shape. Every vertex, their order and the UVs stay as they are.

This repository holds only the installers and the update feed. The source is private.

## Install it

**[Download for Windows](https://github.com/Evolvee1/headfit-releases/releases/latest/download/Headfit-win-Setup.exe)** or **[Download for Mac](https://github.com/Evolvee1/headfit-releases/releases/latest/download/Headfit.dmg)**

- **Windows:** run the installer. If the browser holds the file back, click the three dots next to it, then **Keep**, **Show more**, **Keep anyway**. If a blue box says Windows protected your PC, click **More info**, then **Run anyway**.
- **macOS 14 or newer, on Apple chips (M1 and later):** open the disk image, drag Headfit onto Applications and open it there. The first time macOS refuses. Click **Done**, not Move to Trash. Then go to System Settings, Privacy & Security, scroll down, click **Open Anyway** and confirm with your password.

  **Does the icon only jump in the Dock?** Then that question from macOS is waiting, maybe behind another window. This also gets rid of it: open **Terminal**, paste this line and press Enter. It tells macOS that you trust this one app. You need it once per Mac.

  ```
  pkill -9 -f Headfit.app; xattr -dr com.apple.quarantine /Applications/Headfit.app; open /Applications/Headfit.app
  ```

The files ending in `.nupkg` and `.json` on the release page belong to the updates. Headfit loads them by itself. An app taken out of them does not start.

The two warnings appear because the app has no paid certificate. Your heads stay on your computer. Headfit only goes online to look for updates.

## Update it

Headfit looks for a new version at every start. Click **Update to …** when it appears. It loads while you work. To install it, close all Headfit windows and start Headfit again.

## Fit a head

1. **Open** the clean head on the left and the high-poly on the right. OBJ, FBX, GLB, PLY and STL work.
2. **Click** a spot on the clean head, then the same spot on the high-poly. Eye corners, lids, nostrils, nose tip, mouth corners, chin and ears matter most. 8 pairs are enough to fit, 20 are better.
3. **Fit head.** Check the result with **Lines** and **Gap map**.
4. **Export OBJ.**
5. **Save points**, so the next high-poly only needs clicks on the right side.
