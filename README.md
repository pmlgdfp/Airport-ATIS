# Airport ATIS

The ATIS of any airport, made and updated by itself.

**English** · [Português](README.pt.md) · [Download](https://github.com/pmlgdfp/Airport-ATIS/releases/latest) · [Manual in PDF](manual/Airport-ATIS-Manual-EN.pdf)

![Downloads](https://img.shields.io/github/downloads/pmlgdfp/Airport-ATIS/total?label=downloads)

![Airport ATIS](images/airport-atis.png)

## Install and use, in short

1. Download [`Airport-ATIS-Quick.exe`](https://github.com/pmlgdfp/Airport-ATIS/releases/latest/download/Airport-ATIS-Quick.exe), close EuroScope and double-click it. It installs everything by itself.
2. Open EuroScope: it is already on.
3. The window appears on the radar. Type `.LFRATIS` and press <kbd>Enter</kbd> to close it or open it again.

There is also the normal installer, the `.zip` and the single files: see [Installation](#installation).

## Introduction

### What it is

**Airport ATIS** writes the ATIS of the airport you connect in EuroScope and keeps it up to date by itself: weather, runway in use, information lines and contacts. The text always has the same format, and you can change it by hand.

### What it is for

- Not having to write the ATIS.
- Change by hand only what you want.
- Have up to four airports at the same time.

### What you need

- EuroScope 3.2 (Windows) with the package of your vACC working.

## Installation

### What there is to download

Everything is on the project page, in [Releases](https://github.com/pmlgdfp/Airport-ATIS/releases/latest). Choose **one** of these files:

| File | What it is for |
|---|---|
| [`Airport-ATIS-Quick.exe`](https://github.com/pmlgdfp/Airport-ATIS/releases/latest/download/Airport-ATIS-Quick.exe) | Quick. Double-click it and it is done: it finds EuroScope, installs the tool and switches it on. Double-click it again to take it out. |
| [`Airport-ATIS-Setup.exe`](https://github.com/pmlgdfp/Airport-ATIS/releases/latest/download/Airport-ATIS-Setup.exe) | Normal. Installer where you choose the folder. |
| [`Airport-ATIS.zip`](https://github.com/pmlgdfp/Airport-ATIS/releases/latest/download/Airport-ATIS.zip) | The plug-in, this manual and the licences, to copy by hand. |
| [`Airport-ATIS.dll`](https://github.com/pmlgdfp/Airport-ATIS/releases/latest/download/Airport-ATIS.dll) | Only the plug-in. |

### The quick way

1. Close EuroScope.
2. Double-click **Airport-ATIS-Quick.exe** and accept the permission request of Windows. If Windows says “Windows protected your PC”, click **More info** and then **Run anyway**: the program does not have a paid signature.
3. When it says **Done**, open EuroScope: **Airport ATIS** is already on in every profile of the package of your vACC.

> [!TIP]
> To take it out, open **Airport-ATIS-Quick.exe** again and answer **Yes**. If the vACC sends a new package and the tool no longer appears, open it too: it switches the tool on again.

### The normal way, with the installer

1. Close EuroScope.
2. Open **Airport-ATIS-Setup.exe**.
3. Choose the **Plugins** folder of the package of your vACC, inside the EuroScope folder (for example, `EuroScope\LPPC\Plugins`).
4. Press **Install** and wait until it ends. Then load the plug-in in EuroScope, as shown below.

### By hand

1. Close EuroScope.
2. Copy **Airport-ATIS.dll** to the **Plugins** folder of the package of your vACC. Do not rename the file: the name tells the plug-in which part to switch on.

### Loading the plug-in in EuroScope

Only for the normal way and by hand. The quick way already does this.

1. Open EuroScope and press **OTHER SET**, then **Plug-ins...**
2. Press **Load** and choose **Airport-ATIS.dll**.
3. Click **Airport ATIS** in the list at the top. Below it, move the displays where you want to see it (for example, **Ground Radar display**) from the list **Forbidden to draw on types** to the list **Allowed to draw on types**, with the **<<** button.
4. Press **Close**. When you close EuroScope, accept saving the profile.

> [!TIP]
> You can have several parts loaded at the same time: they join by themselves and do not disturb each other. If you want all of them at once, use the project **Radar-Tools**, which has everything in one file.

### Updating and removing

**To update:** open **Airport-ATIS-Quick.exe** of the new version, or close EuroScope and install over it. The positions of the windows are kept.

**To remove:** open **Airport-ATIS-Quick.exe** again and answer **Yes**. By hand: in **OTHER SET** > **Plug-ins...**, select **Airport ATIS**, press **Unload** and delete the file. EuroScope goes back to what it was.

## The window

### The ATIS window

![The ATIS window](images/airport-atis-numbered.png)

| No. | What it is |
|---|---|
| **1** | **SEND NEW ATIS**: sends what you changed. It turns yellow when there are changes to send. |
| **2** | **BACK TO AUTO**: everything goes back to automatic. |
| **3** | **TEXT**: shows the full text. |
| **4** | Tells whether the ATIS is connected. |
| **5** | Runway in use and type of approach. |
| **6** | Information lines. What you wrote is in red. |
| **7** | Wind, visibility, clouds, temperatures and QNH come from the METAR. |

### Two airports at the same time

![Two airports at the same time](images/atis-two-numbered.png)

| No. | What it is |
|---|---|
| **1** | One button for each airport. Green: ATIS connected. Blue: the one you are seeing. |
| **2** | The airport of the window. |

### Where each line comes from

| What you see | Meaning |
|---|---|
| **RWY IN USE** | Active runways in EuroScope. With none active, the one into the wind. If arrivals and departures use different runways: **ARR RWY** and **DEP RWY**. |
| **EXP ... APCH** | ILS. On the Portuguese runways without ILS, RNP. One click changes it. |
| **TRL** | QNH and transition altitude: in Portugal the one of the AIP, elsewhere the one set in EuroScope. |
| **TWY ... CLSD** | NOTAM, at the Portuguese airports. |
| **CTC ...** | Positions online: DELIVERY, GROUND, TOWER, APP or the centre. |
| The rest | METAR of the airport. |

## Step by step

### Putting the ATIS on air

1. In the ATIS window of EuroScope, set the airport and connect, as usual.
2. The text is made and updated by itself: a new METAR, runway or NOTAM gives the next letter.
3. With more than one airport, choose it with the buttons on the left of the window.

### Changing by hand

1. Open the window with `.LFRATIS`.
2. Click the field and type. To add a line, click **+ ADD LINE**.
3. At an airport with many runways, type them: `27L`, `27L 27R`, or `27L/27R` for arrivals and departures.
4. Press **SEND NEW ATIS**.

### With another controller

1. What you send with **SEND NEW ATIS** appears within a few seconds in the window of the other controllers of the same airport who also have the plug-in.

> [!NOTE]
> The wind cannot be changed by hand. What you write in the weather fields is valid until the next METAR.

## Commands

| Command | What it does |
|---|---|
| `.LFRATIS` | Opens or closes the window. |
| `.LFRSYNC` | Switches the sharing with the other controllers on or off. |

## If something goes wrong

| Problem | What to do |
|---|---|
| The text of the ATIS is another one. | Wait a few seconds: without a METAR, EuroScope uses its own text. Check also that the field **ATIS maker URL** is not empty. |
| Nothing appears on the radar. | In **OTHER SET** > **Plug-ins...** check that the display you are using is in the list **Allowed to draw on types**. |
| EuroScope says that it cannot load the plug-in. | Right-click the `.dll` file > **Properties** > tick **Unblock** > **OK**. Windows blocks files that come from the internet. |

If none of this helps, open an **Issue** on the project page (https://github.com/pmlgdfp/Airport-ATIS/issues) with the EuroScope version, what you did and what appeared. A picture of the screen helps a lot.

## Source code

The code is in [`src`](src). All the tools come from the same code: the name of the DLL tells which part is switched on (the table is in `core/parts.h`).

To build it: Python 3 with `pip install ziglang`, the file `EuroScopePlugIn.h` (EuroScope plug-in development files) in the folder `src/inc`, and then

```
bash src/build.sh Airport-ATIS
```

The installers are in [`installer`](installer) (NSIS). [`plugon.cpp`](installer/plugon.cpp) is what switches the plug-ins on in the EuroScope profiles.

## Licence

GPL-3.0: [LICENSE](LICENSE). The work of other people is in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). For flight simulation only.
