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
5. **Save** the project (Ctrl+S, on a Mac Cmd+S). One `.hfit` file holds both heads, points, mask, options, the color and the result. It opens on Windows and on a Mac alike: copy it over, then **Project**, **Open**, or drop it into the window. Use the same version of Headfit on both. The start page lists your recent projects, and **Project**, **New** goes on with the next character. What you did not save before you closed Headfit is on that list as well.
6. Always the same clean head? Options, **Save as preset**. The file holds the head, its points, the mask and the options, and Headfit starts with it from then on. Give it to others, they drop it in once.

**Relax:** Headfit repairs lips and lids that have slipped into each other by itself after every fit. If red spots are left, press **Relax** (R) in the Fitted view. **Fix all** repairs them. Where the high-poly itself is the trouble, such as lashes melted into a lid, the skin lets go of it there and takes the form of the clean head. **Next spot** flies to the next one. Or paint: the brush gives the lines under it the flow of the clean head back, so lumps go and layers come apart. The skin lights up yellow where it moves, and the line at the bottom left says by how much. Tick **Stay on the high-poly** if the lines are only to slide along the scan. Shift does the other one of the two. Undo works here too. All of this only moves the clean head. The high-poly is the guide and never changes. Many red spots mean that points are missing there: go back to **Original**, add two or three, and fit again. A new fit starts from the points, so relax last.

**Leave parts out:** press **Mask** (M). **Brush** (B) paints faces, **Loop** (L) takes the ring of faces under the mouse (Alt+click does it with every tool), **Fill** (G) fills the area inside of a masked ring. Shift takes away. Masked faces are red, they keep their shape and follow their surroundings. Their border stays with the fit, so a single ring leaves nothing out. **Feather** sets how far the fit fades in around them, so that no hard edge is left.

**Hollow eyes:** open eye sockets, such as those of a MetaHuman head, are masked by themselves, so they stay hollow and an eye of its own fits in. **Clear** removes what you have painted and leaves the sockets masked. A second click removes them too, a third brings them back.

**Color, if you want it:** a high-poly with a texture shows up in its colors, which helps with placing points too. The tick **Color** above it switches to grey. After the fit, the tab **Color** shows your head with the color of the high-poly, in its own UVs. **Export color** saves it as a PNG in 2K or 4K. **Clean up** turns clothes at the neck into skin and leaves the eye sockets black. From Tripo take the GLB: it has the picture inside, the FBX often only names it. Is the high-poly open already, or the head fitted? Press **Add color** and choose the picture or the GLB, or drop the picture into the window. The fit stays as it is.

**Look around:** drag turns the head, right drag moves it, the wheel zooms. **Reset view** (F) brings everything back. Click the coloured balls or press 1 for the front, 3 for the right, 7 for the top, with Shift the opposite side, as on Blender's number pad. Shift+drag jumps from side to side.
