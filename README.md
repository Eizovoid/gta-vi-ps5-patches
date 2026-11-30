<h1 align="center">GTA VI · PS5 Patch Collection</h1>

<p align="center">
  <code>PPSA38500</code> · <code>01.002.001</code> and <code>01.002.002</code> · PS5 and PS5 Pro
</p>

Choose **one ZIP for your installed GTA VI game version**. Extract the file named `PPSA38500.xml`.

## Downloads

| GTA VI version | All patches | In-game FPS counter | Mission AutoSaves with Cheats | Close Game Hang Fix | HSgod FPS presets |
| --- | --- | --- | --- | --- | --- |
| **01.002.002** | [18 entries](https://github.com/Eizovoid/gta-vi-ps5-patches/releases/download/v1.3.0/GTA-VI-01.002.002-All-Patches.zip) | [FPS counter (ZIP)](https://github.com/Eizovoid/gta-vi-ps5-patches/releases/download/v1.3.0/GTA-VI-01.002.002-In-game-FPS-Counter.zip) | [Autosave XML (ZIP)](https://github.com/Eizovoid/gta-vi-ps5-patches/releases/download/v1.3.0/GTA-VI-01.002.002-Mission-AutoSaves-with-Cheats.zip) | — | [6 presets](https://github.com/Eizovoid/gta-vi-ps5-patches/releases/download/v1.3.0/GTA-VI-01.002.002-HSgod-FPS-Unlocker-v1.15.zip) |
| **01.002.001** | [21 entries](https://github.com/Eizovoid/gta-vi-ps5-patches/releases/download/v1.3.1/GTA-VI-All-Patches.zip) | [FPS counter (ZIP)](https://github.com/Eizovoid/gta-vi-ps5-patches/releases/download/v1.3.0/GTA-VI-01.002.001-In-game-FPS-Counter.zip) | [Autosave XML (ZIP)](https://github.com/Eizovoid/gta-vi-ps5-patches/releases/download/v1.3.0/GTA-VI-01.002.001-Mission-AutoSaves-with-Cheats.zip) | [1 fix](https://github.com/Eizovoid/gta-vi-ps5-patches/releases/download/v1.3.0/GTA-VI-Close-Game-Hang-Fix.zip) | [6 presets](https://github.com/Eizovoid/gta-vi-ps5-patches/releases/download/v1.3.0/GTA-VI-HSgod-FPS-Unlocker-v1.15.zip) |

The **Close Game**, **Weather fix**, and **Uncensored** entries are available for **01.002.001** only. The existing camera, visual and FPS entries shared by both builds use the same addresses and values. Their 01.002.002 XML passed structural validation. In-game results for those entries remain unverified.

## Install

1. Download **one** ZIP from the table above and extract `PPSA38500.xml`. Choose **All patches** for the complete set for your version. If you already have a customized file with that name, back it up before replacing it.
2. Copy the file to `/data/user/patches/xml_prospero/PPSA38500.xml` on the PS5.
3. With **PS Patch System** running, open its **PS5** tab, select **Grand Theft Auto VI**, and check the patches you want.
4. Launch the game. If GTA VI was already open, close it and launch it again for the new selections to take effect.

## In-game FPS counter

The compact counter appears at the bottom of the GTA VI screen. **FPS** shows the game’s frame-update rate. **CPU** and **GPU** show frame times in milliseconds. The counter can run alongside a frame-rate preset.

The HUD was tested on **01.002.002**. All seven patch locations and the HUD update routine match in **01.002.001**. An in-game test of the counter on that version is pending.

## Mission AutoSaves with Cheats

Use this patch if you want GTA VI to autosave story progress after you enter a controller cheat. Install the standalone XML for your game version or enable the entry in **All patches**. In Patch Manager, look for **Keep cheatsactive off when entering cheat codes. lets u AutoSave mission**. The usual cheat warning can still appear.

On **01.002.002**, we activated the money cheat, completed *Gear Up*, and loaded the new **(Autosave)** slot. The mission stayed complete. On **01.002.001**, the two target routines match the tested build byte for byte. Gameplay verification for that version is pending.

To unlock all 61 controller cheat codes early on a selected story save, use [GTA VI 61 CheatCodes Unlocker](https://github.com/Eizovoid/GTA-VI-61-CheatCodes-Unlocker).

## Close Game error fix · 01.002.001 only

Enable **Close Game error fix** if GTA VI plays normally but hangs on the PS menu’s **Close Game** command after loading story progress. In the **01.002.001** test on PS5 firmware **13.60**, the console waited about 39 seconds before reporting `CE-108255-1`.

The patch changes how GTA opens its disposable `SAVEDATA00` test slot. Opening it read-only lets the game finish the check without leaving a temporary write pending. In the console test, GTA loaded an existing manual save and closed normally from the controller. The manual save’s checksum matched before and after the test.

## All Patches collection

Both bundles open with **In-game FPS counter v0.7** and **Mission AutoSaves with Cheats v0.3**. The 18 entries for **01.002.002** appear in the same order on **01.002.001**, which adds the Close Game and Weather fixes and the Uncensored patch for a total of 21. [Download the ZIP for your version](#downloads).

| Patch | In-game effect | Author |
| --- | --- | --- |
| **In-game FPS counter (CPU and GPU in ms)** | Displays FPS and CPU/GPU frame times at the bottom of the screen. [Counter details](#in-game-fps-counter) | EizoVoid |
| **Mission AutoSaves with CheatCodes Enabled** | Lets GTA VI autosave mission progress after you enter a built-in cheat. [Patch Manager entry and test results](#mission-autosaves-with-cheats) | EizoVoid |
| **Close Game error fix** (01.002.001 only) | Fixes the hang when closing GTA VI from the PS menu after loading story progress. | EizoVoid |
| **First person** | While on foot, press **R3 + D-pad Right** to switch between first- and third-person views. | ZiZc3 |
| **No Vignette** | Keeps the edges of the screen clear while aiming or driving at speed. | ZiZc3 |
| **No depth of field** | Keeps background detail in focus by disabling depth-of-field blur. | ZiZc3 |
| **Skip intro logos** | Goes directly to the loading sequence at startup. | ZiZc3 |
| **Weather fix** (01.002.001 only) | Brings back rain, storms, hurricanes, fog and the four seasons when the game gets stuck on clear skies. | idarius, ZiZc3 |
| **No clothing** | Hold **D-pad Down**, then press **R3** to toggle clothing for Jason or Lucia. Repeat to switch back. | ZiZc3 |
| **Mandy replaces Lucia** | Changes Lucia’s character model and outfit to Mandy’s. Use a new game for this mod, as recommended in ZiZc3’s README. | ZiZc3 |
| **Uncensored** (01.002.001 only) | Restores cut story-mode content on Australian and New Zealand copies. Restored items have no inventory icons. | [ZiZc3](https://github.com/ZiZc3/VI-Patch) |
| **No lens flare** | Removes lens flares from the sun and lights. | ZiZc3 |
| **1080p** | Renders the game at 1080p instead of 1440p. | ZiZc3, HSgod |
| **60 FPS** | Targets 60 FPS on a 120 Hz display. [Setup](#40-fps-and-60-fps) | Criminal |
| **40 FPS** | Targets 40 FPS on a 120 Hz display. [Setup](#40-fps-and-60-fps) | ZiZc3, Criminal, HSgod |
| **HSgod v1.15 FPS presets** (6 entries) | Choose from three presets for PS5 / Slim and three for PS5 Pro. [Compare all six presets](#hsgod-v115-fps-presets) | HSgod (graphics), local XML conversion |

The camera, character and visual mods come from [@ZiZc3’s VI-Patch](https://github.com/ZiZc3/VI-Patch). The six XML presets are based on [@HSgod’s GTA VI FPS Unlocker](https://github.com/HSgod/ps5-fpsunlocker-gta6).

## 40 FPS and 60 FPS

The full collection also includes **60 FPS** (Criminal) and **40 FPS** (ZiZc3, Criminal and HSgod). Choose one frame-rate option per launch. These two entries require a 120 Hz screen and forced 120 Hz output in PS Patch System.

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

- **EizoVoid** maintains this collection and created the in-game FPS counter patch, Mission AutoSaves with Cheats and the Close Game fix. [GitHub](https://github.com/Eizovoid)
- **Camera, visual, weather, and character mods** by [@ZiZc3](https://github.com/ZiZc3) · [VI-Patch](https://github.com/ZiZc3/VI-Patch)
- **Standalone frame-rate entries** are credited to Criminal (60 FPS) and ZiZc3, Criminal and HSgod (40 FPS).
- **FPS unlocker and graphics presets** by [@HSgod](https://github.com/HSgod) · [GTA VI FPS Unlocker](https://github.com/HSgod/ps5-fpsunlocker-gta6)
- **illusionyy** developed the patch manager that loads this collection. [PS Patch System](https://github.com/illusionyy/ps-patch-system)
