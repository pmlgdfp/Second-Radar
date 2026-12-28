# Second Radar

A second map inside the radar.

**English** · [Português](README.pt.md) · [Download](https://github.com/pmlgdfp/Second-Radar/releases/latest) · [Manual in PDF](manual/Second-Radar-Manual-EN.pdf)

![Downloads](https://img.shields.io/github/downloads/pmlgdfp/Second-Radar/total?label=downloads)

![Second Radar](images/second-radar.png)

## Install and use, in short

1. Download [`Second-Radar-Quick.exe`](https://github.com/pmlgdfp/Second-Radar/releases/latest/download/Second-Radar-Quick.exe), close EuroScope and double-click it. It installs everything by itself.
2. Open EuroScope: it is already on.
3. The window appears on the radar. Type `.LFR2ND` and press <kbd>Enter</kbd> to close it or open it again.

There is also the normal installer, the `.zip` and the single files: see [Installation](#installation).

## Introduction

### What it is

The **Second Radar** opens another radar in a window, on top of the main radar. It has its own zoom, position and levels.

### What it is for

- Have the final on one map and the sector on the other.
- Look far away without losing the zoom of the main map.

### What you need

- EuroScope 3.2 (Windows) with the package of your vACC working.

## Installation

### What there is to download

Everything is on the project page, in [Releases](https://github.com/pmlgdfp/Second-Radar/releases/latest). Choose **one** of these files:

| File | What it is for |
|---|---|
| [`Second-Radar-Quick.exe`](https://github.com/pmlgdfp/Second-Radar/releases/latest/download/Second-Radar-Quick.exe) | Quick. Double-click it and it is done: it finds EuroScope, installs the tool and switches it on. Double-click it again to take it out. |
| [`Second-Radar-Setup.exe`](https://github.com/pmlgdfp/Second-Radar/releases/latest/download/Second-Radar-Setup.exe) | Normal. Installer where you choose the folder. |
| [`Second-Radar.zip`](https://github.com/pmlgdfp/Second-Radar/releases/latest/download/Second-Radar.zip) | The plug-in, this manual and the licences, to copy by hand. |
| [`Second-Radar.dll`](https://github.com/pmlgdfp/Second-Radar/releases/latest/download/Second-Radar.dll) | Only the plug-in. |

### The quick way

1. Close EuroScope.
2. Double-click **Second-Radar-Quick.exe** and accept the permission request of Windows. If Windows says “Windows protected your PC”, click **More info** and then **Run anyway**: the program does not have a paid signature.
3. When it says **Done**, open EuroScope: **Second Radar** is already on in every profile of the package of your vACC.

> [!TIP]
> To take it out, open **Second-Radar-Quick.exe** again and answer **Yes**. If the vACC sends a new package and the tool no longer appears, open it too: it switches the tool on again.

### The normal way, with the installer

1. Close EuroScope.
2. Open **Second-Radar-Setup.exe**.
3. Choose the **Plugins** folder of the package of your vACC, inside the EuroScope folder (for example, `EuroScope\LPPC\Plugins`).
4. Press **Install** and wait until it ends. Then load the plug-in in EuroScope, as shown below.

### By hand

1. Close EuroScope.
2. Copy **Second-Radar.dll** to the **Plugins** folder of the package of your vACC. Do not rename the file: the name tells the plug-in which part to switch on.

### Loading the plug-in in EuroScope

Only for the normal way and by hand. The quick way already does this.

1. Open EuroScope and press **OTHER SET**, then **Plug-ins...**
2. Press **Load** and choose **Second-Radar.dll**.
3. Click **Second Radar** in the list at the top. Below it, move the displays where you want to see it (for example, **Standard ES radar screen**) from the list **Forbidden to draw on types** to the list **Allowed to draw on types**, with the **<<** button.
4. Press **Close**. When you close EuroScope, accept saving the profile.

> [!TIP]
> You can have several parts loaded at the same time: they join by themselves and do not disturb each other. If you want all of them at once, use the project **Radar-Tools**, which has everything in one file.

### Updating and removing

**To update:** open **Second-Radar-Quick.exe** of the new version, or close EuroScope and install over it. The positions of the windows are kept.

**To remove:** open **Second-Radar-Quick.exe** again and answer **Yes**. By hand: in **OTHER SET** > **Plug-ins...**, select **Second Radar**, press **Unload** and delete the file. EuroScope goes back to what it was.

## The window

### The main radar and the small one

![The main radar and the small one](images/second-radar-numbered.png)

| No. | What it is |
|---|---|
| **1** | The main radar, the usual one. |
| **2** | The second radar: a small window. Drag it by its title bar. |
| **3** | Here it shows a wider area. The zoom is its own. |
| **4** | Pull the corner to change the size. |

## Step by step

### Opening and closing

1. Type `.LFR2ND` and press <kbd>Enter</kbd>. The window appears.
2. Drag the title bar to where you want it.
3. Next time it opens in the same place, open or closed as you left it.

### Working with the map

1. Drag the map to move it and use the mouse wheel to zoom.
2. **S000-315** changes the levels you see.
3. **RROff** switches the range rings on.
4. Pull the bottom corner to change the size.
5. The aircraft have the same label and the same menus on both radars.

## Commands

| Command | What it does |
|---|---|
| `.LFR2ND` | Opens or closes the second radar. |

## If something goes wrong

| Problem | What to do |
|---|---|
| Nothing appears on the radar. | In **OTHER SET** > **Plug-ins...** check that the display you are using is in the list **Allowed to draw on types**. |
| EuroScope says that it cannot load the plug-in. | Right-click the `.dll` file > **Properties** > tick **Unblock** > **OK**. Windows blocks files that come from the internet. |

If none of this helps, open an **Issue** on the project page (https://github.com/pmlgdfp/Second-Radar/issues) with the EuroScope version, what you did and what appeared. A picture of the screen helps a lot.

## Source code

The code is in [`src`](src). All the tools come from the same code: the name of the DLL tells which part is switched on (the table is in `core/parts.h`).

To build it: Python 3 with `pip install ziglang`, the file `EuroScopePlugIn.h` (EuroScope plug-in development files) in the folder `src/inc`, and then

```
bash src/build.sh Second-Radar
```

The installers are in [`installer`](installer) (NSIS). [`plugon.cpp`](installer/plugon.cpp) is what switches the plug-ins on in the EuroScope profiles.

## Licence

GPL-3.0: [LICENSE](LICENSE). The work of other people is in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). For flight simulation only.
