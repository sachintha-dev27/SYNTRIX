<p align="center"><img src="images/logo.png" width="160" alt="SYNTRIX"></p>
<h1 align="center">SYNTRIX</h1>
<p align="center">Lights, cooler screen and sensors of your PC in one dark, quiet Windows app.</p>
<p align="center"><a href="../../releases/latest"><b>Download SYNTRIX-Setup.exe</b></a></p>

![Lighting](images/lighting.png)

## What it does

- **Every fan by itself.** Effects for all lights together, for each fan, or for the left and right side of one fan. Take a colour with the pencil and click on the side that should get it.
- **From the power button on.** A boot effect that the lighting hub keeps in its own memory, then your lighting when Windows is ready.
- **Screen of the cooler.** Your pictures and videos, sensors, clock, text and moving backgrounds, shown whole and not cut.
- **Colour templates.** Keep up to ten sets with all colours of your PC, and change between them with one click.
- **AsiaHorse Matrix Pro.** Left line, fan blades and right line each with their own effect and colours. Not tried on real fans yet.
- **Pump and memory modules.** Their lights follow the fans or have their own effect.
- **Sensors.** Temperatures, loads, clocks and fan speeds of the PC.
- **Profiles** with a backup.

| Boot effects | Screen of the cooler |
|---|---|
| ![Boot effects](images/boot.png) | ![Screen of the cooler](images/lcd.png) |
| **Light of the pump** | **Sensors on the screen** |
| ![Light of the pump](images/pump.png) | ![Sensors on the screen](images/sensors.png) |

**Colour templates, and the three parts of a Matrix Pro**

![Colour templates and Matrix Pro](images/templates.png)

The pictures show the program with test values.

## Hardware

Tried on real hardware, on one PC:

| Device | What works |
|---|---|
| Nollie 8 lighting hub (firmware 2.2.0) | Lights, effects in its memory |
| Lian Li Galahad II LCD (Vision) | Screen, light of the pump |
| Corsair Vengeance RGB DDR5 | Lights, effect in its memory. Needs the PawnIO driver |

Other devices are not supported yet. SYNTRIX does not show what your PC does not have. It reads fan speeds and does not change them.

## Install

1. Exit L-Connect 3, iCUE, OpenRGB, SignalRGB and the Nollie app. Two programs cannot control one device.
2. Download `SYNTRIX-Setup.exe` from [Releases](../../releases/latest) and start it.
3. Follow the wizard. .NET is included.

Windows 11, 64-bit. It may also run on Windows 10 from version 2004 on, but this was not tried.

**Windows shows a warning**, because the installer has no paid signature. Every release names the SHA-256 of its file. Compare it before you start the file:

```powershell
Get-FileHash .\SYNTRIX-Setup.exe
```

The CPU temperature, fan speeds and the lights of memory modules need the free driver [PawnIO](https://pawnio.eu/). SYNTRIX does not install it for you.

## Update

SYNTRIX looks here once a day, downloads a new version and tells you. Press **Install** and then **Yes** in the question of Windows. Or press **Check for updates** on the page Settings at any time. Your profiles, pictures and settings stay.

- Every update has two signatures, ECDSA P-384 and the post-quantum ML-DSA-65. A file that was changed or comes from somebody else is not used. Windows versions before 11 24H2 can check only the first one.
- Without the internet on that PC: download `SYNTRIX-Setup.exe` **and** `syntrix-update.json` of the same release into one folder, for example on a USB drive, and choose the installer under **Update from a file**.
- Versions before 0.16.0 cannot do this yet. Download the new `SYNTRIX-Setup.exe` once and start it.

## Privacy

No account, no advertising, no statistics. Settings, pictures and logs stay on your PC. SYNTRIX uses the internet only for its updates: it asks GitHub once a day for a new version. GitHub then sees your IP address, as every website does. The request contains no name of you, the program or the PC, no version and no cookie. Switch it off on the page Settings with "Update by itself". Then SYNTRIX connects only when you press the button.

## Licence

SYNTRIX is free to use and closed source. The licence is shown before the installation, and the licences of the free libraries inside are in the file THIRD-PARTY-NOTICES.txt in the program folder.

SYNTRIX is not made or supported by Nollie, Lian Li, Corsair or AsiaHorse. Their names belong to them.
