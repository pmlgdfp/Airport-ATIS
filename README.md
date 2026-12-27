# LPFR ATIS

The Faro ATIS, made and updated by itself.

**English** · [Português](README.pt.md) · [Download](download) · [Manual in PDF](manual/LPFR-ATIS-Manual-EN.pdf)

![LPFR ATIS](images/lpfr-atis.png)

### What it is

**LPFR ATIS** writes the Faro ATIS and keeps it up to date by itself: weather, runway in use, information lines and contacts.

### What it is for

- Not having to write the ATIS.
- Change by hand only what you want.

### What you need

- EuroScope 3.2 (Windows) with the package of your vACC working.

## Installation

### What there is to download

Everything is on the project page, in the folder [`download`](download). Choose **one** of these files:

| File | What it is for |
|---|---|
| [`LPFR-ATIS-Setup.exe`](download/LPFR-ATIS-Setup.exe?raw=true) | Installer. This is the easiest way. |
| [`LPFR-ATIS.zip`](download/LPFR-ATIS.zip?raw=true) | The plug-in, this manual and the licences, to copy by hand. |
| [`LPFR-ATIS.dll`](download/LPFR-ATIS.dll?raw=true) | Only the plug-in. |

### With the installer

1. Close EuroScope.
2. Open **LPFR-ATIS-Setup.exe**. If Windows says “Windows protected your PC”, click **More info** and then **Run anyway**: the program does not have a paid signature.
3. Choose the **Plugins** folder of the package of your vACC, inside the EuroScope folder (for example, `EuroScope\LPPC\Plugins`).
4. Press **Install** and wait until it ends.

### By hand

1. Close EuroScope.
2. Copy **LPFR-ATIS.dll** to the **Plugins** folder of the package of your vACC. Do not rename the file: the name tells the plug-in which part to switch on.

### Loading the plug-in in EuroScope

1. Open EuroScope and press **OTHER SET**, then **Plug-ins...**
2. Press **Load** and choose **LPFR-ATIS.dll**.
3. Click **LPFR ATIS** in the list at the top. Below it, move the displays where you want to see it (for example, **Ground Radar display**) from the list **Forbidden to draw on types** to the list **Allowed to draw on types**, with the **<<** button.
4. Press **Close**. When you close EuroScope, accept saving the profile.

> [!TIP]
> You can have several parts loaded at the same time: they join by themselves and do not disturb each other. If you want all of them at once, use the project **Radar-Tools**, which has everything in one file.

### Updating and removing

**To update:** close EuroScope and install over it, or replace **LPFR-ATIS.dll** with the new one. The positions of the windows are kept.

**To remove:** in **OTHER SET** > **Plug-ins...**, select **LPFR ATIS**, press **Unload** and delete the file. EuroScope goes back to what it was: none of its files are changed.

## The window

### The ATIS window

![The ATIS window](images/lpfr-atis-numbered.png)

| No. | What it is |
|---|---|
| **1** | **SEND NEW ATIS**: sends what you changed. It turns yellow when there are changes to send. |
| **2** | **BACK TO AUTO**: everything goes back to automatic. |
| **3** | **TEXT**: shows the full text. |
| **4** | Tells whether the ATIS is connected. |
| **5** | Runway in use and type of approach. |
| **6** | Information lines. What you wrote is in red. |
| **7** | Wind, visibility, clouds, temperatures and QNH come from the METAR. |

## Step by step

### Putting the ATIS on air

1. Connect the ATIS as usual, in the ATIS window of EuroScope.
2. The text is made and updated by itself: a new METAR, runway or NOTAM gives the next letter.

### Changing by hand

1. Open the window with `.LFRATIS` or on **ATIS:** in the bar of the ground radar.
2. Click the field and type. To add a line, click **+ ADD LINE**.
3. Press **SEND NEW ATIS**.

> [!NOTE]
> The wind cannot be changed by hand. What you write in the weather fields is valid until the next METAR.

## Commands

| Command | What it does |
|---|---|
| `.LFRATIS` | Opens or closes the window. |

## If something goes wrong

| Problem | What to do |
|---|---|
| Nothing appears on the radar. | In **OTHER SET** > **Plug-ins...** check that the display you are using is in the list **Allowed to draw on types**. |
| EuroScope says that it cannot load the plug-in. | Right-click the `.dll` file > **Properties** > tick **Unblock** > **OK**. Windows blocks files that come from the internet. |

If none of this helps, open an **Issue** on the project page (https://github.com/pmlgdfp/LPFR-ATIS/issues) with the EuroScope version, what you did and what appeared. A picture of the screen helps a lot.

## Source code

The code is in [`src`](src). All the tools come from the same code: the name of the DLL tells which part is switched on (the table is in `mod199.h`).

To build it: Python 3 with `pip install ziglang`, the file `EuroScopePlugIn.h` (EuroScope plug-in development files) in the folder `src/inc`, and then

```
bash src/build.sh LPFR-ATIS
```

## Licence

GPL-3.0: [LICENSE](LICENSE). The work of other people is in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). For flight simulation only.
