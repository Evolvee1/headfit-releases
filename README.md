# Headfit

Fits a clean head, such as a MetaHuman head, onto a high-poly head. Headfit finds matching spots on both, or you click them. Press Fit, and you get the clean head in its new shape. Every vertex, their order and the UVs stay as they are.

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

## The quick way

With your clean head and its points on the left, as Headfit starts once you have opened a preset (step 0 further down):

1. Drop the high-poly into the window.
2. **Find points.** After a few seconds all points stand on it. Rings are points that nobody has checked yet. Drag the ones that are off, the corners of the mouth are worth a look.
3. **Fit head.** Then hold **C**: the high-poly stands in place of the fitted head, so you see how alike they are.
4. **Export all…** puts the fitted head, the high-poly for baking, every map and the project into one folder, called like the character. **Show in Finder** (Windows: **Show in folder**) on the card opens it.

## Many heads at once

1. Put the scans into one folder. Have the clean head with its points open, and set what should count for all of them: the options, the mask, 2K or 4K, Clean up.
2. **Project**, **Whole folder…**, and choose that folder. Take the tick away from scans you do not want. What was done before has none.
3. **Start.** Headfit does the points, the fit, the maps and the export for one after the other, about a minute for each. You can work in other programs meanwhile. **Stop** ends it, and what is finished stays.
4. Everything lies beside your scans in the folder **Headfit**, one folder for each head: the fitted head, the high-poly for baking, the maps and the project.
5. Green is done. Orange wants a look and says why. Red was not done and says why. Click a head to open it, correct it, save, and press **Export all…**: it goes into the same folder.

Your scans never change. Files from before are only replaced if you tick a head that was done already. Only one Headfit window at a time can work through the same folder.

## Fit a head, step by step

0. **With a preset**, a file ending in `.headfit`, drop it into the window once. From then on Headfit starts with that clean head and its points. Drop the high-poly anywhere, click the numbered spots on the right side, and go on with step 3.
1. **Open** the clean head on the left and the high-poly on the right, or drop the files there. Both at once works too: the one with more vertices becomes the high-poly. OBJ, FBX, GLB, PLY and STL work.
2. **Click** a spot on the clean head, then the same spot on the high-poly. Eye corners, lids, nostrils, nose tip, mouth corners, chin and ears matter most. 8 pairs are enough to fit, 20 are better.
3. **Fit head.** Check the result with **Lines** and **Gap map**.
4. **Export all…** for the head, the high-poly for baking, all maps and the project, or **Export OBJ** for the head alone.
5. **Save** the project (Ctrl+S, on a Mac Cmd+S). It goes into the folder of the character too. One `.hfit` file holds both heads, points, mask, options, the color and the result. It opens on Windows and on a Mac alike: copy it over, then **Project**, **Open**, or drop it into the window. Use the same version of Headfit on both. The start page lists your recent projects, and **Project**, **New** goes on with the next character. What you did not save before you closed Headfit is on that list as well.
6. Always the same clean head? Options, **Save as preset**. The file holds the head, its points, the mask and the options, and Headfit starts with it from then on. Give it to others, they drop it in once.

**Relax:** Headfit repairs lips and lids that have slipped into each other by itself after every fit. If red spots are left, press **Relax** (R) in the Fitted view. **Fix all** repairs them. Where the high-poly itself is the trouble, such as lashes melted into a lid, the skin lets go of it there and takes the form of the clean head. **Next spot** flies to the next one. Or paint: the brush gives the lines under it the flow of the clean head back, so lumps go and layers come apart. The skin lights up yellow where it moves, and the line at the bottom left says by how much. Tick **Stay on the high-poly** if the lines are only to slide along the scan. Shift does the other one of the two. Undo works here too. All of this only moves the clean head. The high-poly is the guide and never changes. Many red spots mean that points are missing there: go back to **Original**, add two or three, and fit again. A new fit starts from the points, so relax last.

**Leave parts out:** press **Mask** (M). **Brush** (B) paints faces, **Loop** (L) takes the ring of faces under the mouse (Alt+click does it with every tool), **Fill** (G) fills the area inside of a masked ring. Shift takes away. Masked faces are red, they keep their shape and follow their surroundings. Their border stays with the fit, so a single ring leaves nothing out. **Feather** sets how far the fit fades in around them, so that no hard edge is left.

**Hollow eyes:** open eye sockets, such as those of a MetaHuman head, are masked by themselves, so they stay hollow and an eye of its own fits in. **Clear** removes what you have painted and leaves the sockets masked. A second click removes them too, a third brings them back.

**Color, if you want it:** a high-poly with a texture shows up in its colors, which helps with placing points too. The tick **Color** above it switches to grey. After the fit, the tab **Color** shows your head with the color of the high-poly, in its own UVs. **Export color** saves it as a PNG in 2K or 4K. **Clean up** turns clothes at the neck into skin and leaves the eye sockets black. From Tripo take the GLB: it has the picture inside, the FBX often only names it. Is the high-poly open already, or the head fitted? Press **Add color** and choose the picture or the GLB, or drop the picture into the window. The fit stays as it is.

**Look at the maps:** a GLB often brings more than its color. The switch at the top left of both views shows everything together (**Combined**) or one map alone, exactly as it is in its picture: **Base color**, **Normal**, **Roughness**, **Metallic**, **Occlusion**. It is one switch for both heads, so that you can compare them. The button **Export …** beside it saves the map you see, **Export all…** saves all of them. The normal map is made for Unreal, green points down in it. A project from before 0.7.0 only has the color: press **Change…** above the high-poly and choose its GLB again. The fit stays.

**Light:** the menu at the top right puts both heads into real surroundings: **Studio**, **Daylight**, **Sunset** or **Cloudy**. There you see how the skin shines and how deep the pores are. **Turn** moves the light around the heads, and so does a drag with Shift and the right mouse button. **Open HDRI** takes your own .hdr or .exr, such as those from [Poly Haven](https://polyhaven.com/hdris), or drop one into the window. The small x takes it off the list again. **Standard** is the plain light that Headfit starts with.

**Matcaps:** in the same menu there are eight balls: **Grey**, **Clay**, **Red wax**, **Skin**, **Porcelain**, **Dark metal**, **Bronze** and **Zebra**. A click puts one onto both heads. Its light is painted in, so nothing has to be set, and you see the shape at a glance. **Zebra** shows how smoothly a surface flows: a kink in a stripe is a kink in the head. **Open matcap** takes one of your own, the picture of a ball as PNG or JPG. **Lines** hides the mesh. **Normal map** puts the fine detail of the scan onto the fitted head, for a high-poly with its textures. A head in its colors takes them off for a matcap. A click on **Standard** or any other light brings them back.

**Save picture:** at the end of the menu Light, for either head. It saves what you see there, large, without the interface and with nothing behind the head, as a PNG.

**Is it done yet?** While something is exported or saved, a card at the bottom right shows how far it is. Then it says that it is done, with the name, the size and the folder of the file. It stays there until your next click. Leave Headfit open until then. If you close it before that, it stays open once and tells you.

**Where is it?** The first export asks for your output folder, and only that one. Every character gets a folder of its own in there, called like its project: the fitted head, the high-poly, the maps, the pictures and the project. **Show in Finder** (Windows: **Show in folder**) on the card opens it. If a file is there already the card asks: **Replace**, or **Keep both**, then the new one gets a number. A project that lies in a folder of its own name has everything else beside it. **Options**, **Output folder** changes the place, and a tick there has every export ask, as it was up to 0.8.0.

**After a crash:** while you work, Headfit keeps a copy by itself, whenever you pause for a few seconds and at least every two minutes. If it was not closed properly, the next start says so and has your work first on the list. Your own files are never touched, only you save those. The dot beside the name still means that you have not saved yet. Rest the mouse on the name to see when the last copy was made.

**It stays:** what you choose in the menu Light is on again in the next session, and so are the other settings of the window: Color, Turn together, the brush, Clean up and the size of the maps. Mirror and the options of the fit belong to each project.

**Baking in Substance Painter:** the fitted head and the file of your scan lie in different places and sizes, so a baker finds nothing and the normal map stays blank. **Export all…** makes two files that lie exactly on each other: `…_fit.fbx`, the fitted head, and `…_fit_highpoly.fbx`, your scan at its place and size, with every single face. In Painter take the first one for a new project and the second one under **High definition meshes**, and take the tick out of **Use low poly mesh as high poly mesh**. The file of your scan does not change. **Export high-poly** at the bottom of the right view makes only the second one. If a program cannot open that many faces, **Options**, **Reduce the exported high-poly** leaves 10 million. That tick is off.

**A program does not open the high-poly?** Up to 0.8.0 it was an OBJ. With 30 million faces that is a text of 2.6 GB, and many programs give up on it. Export it again: as an FBX it has half a gigabyte, and still every face. If a little cloud stands beside the file in the Finder, it is only in iCloud and not on your Mac: right-click it, choose **Download Now**, and wait until the cloud has gone. Best choose an output folder outside of iCloud Drive.

**Look around:** drag turns the head, right drag moves it, the wheel zooms. **Reset view** (F) brings everything back. Click the coloured balls or press 1 for the front, 3 for the right, 7 for the top, with Shift the opposite side, as on Blender's number pad. Shift+drag jumps from side to side.
