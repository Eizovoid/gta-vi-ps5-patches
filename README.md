<h1 align="center">GTA VI · PS5 Patch Collection</h1>

<p align="center">
  <code>PPSA38500</code> · <code>01.002.001</code> · PS5 and PS5 Pro
</p>

Choose one download for **Grand Theft Auto VI**. Each ZIP contains a single file named `PPSA38500.xml`, ready to copy to your PS5.

## Downloads

| Download | What’s inside |
| --- | --- |
| [All Patches (.zip)](https://github.com/Eizovoid/gta-vi-ps5-patches/releases/latest/download/GTA-VI-All-Patches.zip) | All 14 entries, including the Close Game fix, seven ZiZc3 mods including first-person mode, and six HSgod FPS presets. |
| [Close Game Hang Fix (.zip)](https://github.com/Eizovoid/gta-vi-ps5-patches/releases/latest/download/GTA-VI-Close-Game-Hang-Fix.zip) | Just the fix for GTA hanging when you use **Close Game**. |
| [HSgod FPS Unlocker v1.15 (.zip)](https://github.com/Eizovoid/gta-vi-ps5-patches/releases/latest/download/GTA-VI-HSgod-FPS-Unlocker-v1.15.zip) | Just the six FPS presets for PS5 and PS5 Pro. |

## Install

1. Download **one** ZIP from the table above and extract `PPSA38500.xml`. Choose **All Patches** if you want to combine the fix, mods, and FPS presets. If you already have a customized file with that name, back it up before replacing it.
2. Copy the file to `/data/user/patches/xml_prospero/PPSA38500.xml` on the PS5.
3. With **PS Patch System** running, open its **PS5** tab, select **Grand Theft Auto VI**, and check the patches you want.
4. Launch the game. If GTA VI was already open, close it and launch it again for the new selections to take effect.

## Close Game error fix

Enable **Close Game error fix** if GTA VI plays normally but hangs on the PS menu’s **Close Game** command after loading story progress. On the tested PS5 running firmware **13.60**, the console waited about 39 seconds before reporting `CE-108255-1`.

The patch changes how GTA opens its disposable `SAVEDATA00` test slot. Opening it read-only lets the game finish the check without leaving a temporary write pending. In the console test, GTA loaded an existing manual save and closed normally from the controller. The manual save’s checksum matched before and after the test.

## Camera, visual, and character mods

All seven patches in this section come from **ZiZc3’s VI-Patch** and are credited to ZiZc3 in the XML. [@ZiZc3](https://github.com/ZiZc3) · [VI-Patch](https://github.com/ZiZc3/VI-Patch)

| Patch Manager entry | In-game effect |
| --- | --- |
| **First person** | While on foot, press **R3 + D-pad Right** to switch between first- and third-person views. |
| **No Vignette** | Keeps the edges of the screen clear while aiming or driving at speed. |
| **No depth of field** | Keeps background detail in focus by disabling depth-of-field blur. |
| **Skip intro logos** | Goes directly to the loading sequence at startup. |
| **Lens flear removed** | removes lens flares from the sun and lights. |
| **1080p** | renders the game at 1080p instead of 1440p. |
| **Weather fix** | This brings back rain, storms, hurricanes, fog and the four seasons when the game gets stuck on clear skies. |
| **No clothing** | Hold **D-pad Down**, then press **R3** to toggle clothing for Jason or Lucia. Repeat to switch back. |
| **Mandy replaces Lucia** | Changes Lucia’s character model and outfit to Mandy’s. Use a new game for this mod, as recommended in ZiZc3’s README. |

## HSgod v1.15 FPS presets

These six presets are XML conversions of **HSgod’s GTA VI FPS Unlocker v1.15**. HSgod wrote the original graphics patches. [@HSgod](https://github.com/HSgod) · [GTA VI FPS Unlocker](https://github.com/HSgod/ps5-fpsunlocker-gta6)

Choose **one** preset for each launch. PS Patch System applies the selected settings at startup, so you can leave the standalone FPS unlocker ELF unloaded. The FPS values are targets. Actual frame rate varies with the scene.

| Console | Preset | FPS target | Internal scale | Display and output |
| --- | --- | ---: | ---: | --- |
| PS5 / Slim | Balanced | 60 | 50% | 60 Hz, stock output |
| PS5 / Slim | 120 Hz display | 40 | 55% | 120 Hz, stock output |
| PS5 / Slim | 1440p monitor | 60 | Stock | 60 Hz, 1440p output |
| PS5 Pro | Balanced | 60 | 55% | 60 Hz, stock output |
| PS5 Pro | 120 Hz display | 40 | 60% | 120 Hz, stock output |
| PS5 Pro | Performance, half-res RT | 60 | 50% | 60 Hz, stock output with half-resolution ray-traced reflections |

**For 40 FPS**, use a 120 Hz display and enable 120 Hz output in PS Patch System. Both 40 FPS presets depend on an active 120 Hz signal. The **1440p monitor** and **half-res RT** presets use features marked experimental by HSgod. [FPS unlocker v1.15 release notes](https://github.com/HSgod/ps5-fpsunlocker-gta6/releases/tag/v1.15)

## Credits

- **Eizovoid** maintains this collection and tested the Close Game fix on PS5.
- **Camera, visual, weather, and character mods** by [@ZiZc3](https://github.com/ZiZc3) · [VI-Patch](https://github.com/ZiZc3/VI-Patch)
- **FPS unlocker and graphics presets** by [@HSgod](https://github.com/HSgod) · [GTA VI FPS Unlocker](https://github.com/HSgod/ps5-fpsunlocker-gta6)
- **illusionyy** developed the patch manager that loads this collection. [PS Patch System](https://github.com/illusionyy/ps-patch-system)
