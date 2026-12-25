# Headfit

Fits a clean head, such as a MetaHuman head, onto a high-poly head. You click matching spots on both, press Fit, and get the clean head in its new shape. Every vertex, their order and the UVs stay as they are.

This repository holds only the installers and the update feed. The source is private.

## Install it

**[Download for Windows](https://github.com/Evolvee1/headfit-releases/releases/latest/download/Headfit-win-Setup.exe)** or **[Download for Mac](https://github.com/Evolvee1/headfit-releases/releases/latest/download/Headfit.dmg)**

- **Windows:** run the installer. If the browser holds the file back, click the three dots next to it, then **Keep**, **Show more**, **Keep anyway**. If a blue box says Windows protected your PC, click **More info**, then **Run anyway**.
- **macOS 14 or newer, on Apple chips (M1 and later):** open the disk image, drag Headfit onto Applications and open it there. The first time macOS says "Headfit" Not Opened. Click **Done** first, not Move to Trash. Only then go to System Settings, Privacy & Security, scroll down, click **Open Anyway** and confirm with your password.

  **Does the icon only jump in the Dock?** First look for the question "Not Opened". It can lie behind other windows, and Open Anyway only works once it is answered. If there is no question, the check that macOS runs on every new program is stuck. **Restart the Mac** and open Headfit again, that solves it.

The files ending in `.nupkg` and `.json` on the release page belong to the updates. Headfit loads them by itself. An app taken out of them does not start.

The two warnings appear because the app has no paid certificate. Your heads stay on your computer. Headfit only goes online to look for updates.

## Update it

Headfit looks for a new version at every start, and when you press the button under Options, **Version**. Click **Update to …** when it appears. It loads while you work. To install it, close all Headfit windows and start Headfit again.

## Fit a head

0. **With a preset**, a file ending in `.headfit`, drop it into the window once. From then on Headfit starts with that clean head and its points. Drop the high-poly anywhere, click the numbered spots on the right side, and go on with step 3.
1. **Open** the clean head on the left and the high-poly on the right, or drop the files there. Both at once works too: the one with more vertices becomes the high-poly. OBJ, FBX, GLB, PLY and STL work.
2. **Click** a spot on the clean head, then the same spot on the high-poly. Eye corners, lids, nostrils, nose tip, mouth corners, chin and ears matter most. 8 pairs are enough to fit, 20 are better.
3. **Fit head.** Check the result with **Lines** and **Gap map**.
4. **Export OBJ.**
5. **Save** the project (Ctrl+S, on a Mac Cmd+S). One `.hfit` file holds both heads, points, mask, options and the result. The start page lists your recent projects, and **Project**, **New** goes on with the next character. What you did not save before you closed Headfit is on that list as well.
6. Always the same clean head? Options, **Save as preset**. The file holds the head, its points, the mask and the options, and Headfit starts with it from then on. Give it to others, they drop it in once.

**Leave parts out:** press **Mask** (M). **Brush** (B) paints, **Loop** (L) takes the edge loop under the mouse (Alt+click does it with every tool), **Fill** (G) fills the area inside of a masked loop. Shift takes away. Masked parts keep their shape and follow their surroundings. **Feather** sets how far the fit fades in around them, so that no hard edge is left.

**Look around:** drag turns the head, right drag moves it, the wheel zooms. **Reset view** (F) brings everything back. Click the coloured balls or press 1 for the front, 3 for the right, 7 for the top, with Shift the opposite side, as on Blender's number pad. Shift+drag jumps from side to side.
