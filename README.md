<h1 align="center">GTA VI · PS5 Patch Collection</h1>

<p align="center">
  <code>PPSA38500</code> · <code>01.002.001</code> and <code>01.002.002</code> · PS5 and PS5 Pro
</p>

Choose **one ZIP for your installed GTA VI game version**. Extract the file named `PPSA38500.xml`.

## Downloads

| GTA VI version | All patches | In-game FPS counter | Story Missions with Cheats | Close Game Hang Fix | More standalone patches | HSgod FPS presets |
| --- | --- | --- | --- | --- | --- | --- |
| **01.002.002** | [39 entries](https://github.com/Eizovoid/gta-vi-ps5-patches/releases/download/v1.5.0/GTA-VI-01.002.002-All-Patches.zip) | [FPS counter (ZIP)](https://github.com/Eizovoid/gta-vi-ps5-patches/releases/download/v1.5.0/GTA-VI-01.002.002-In-game-FPS-Counter.zip) | [Story fixes (ZIP)](https://github.com/Eizovoid/gta-vi-ps5-patches/releases/download/v1.5.0/GTA-VI-01.002.002-Mission-AutoSaves-with-Cheats.zip) | — | [Never Die](https://github.com/Eizovoid/gta-vi-ps5-patches/releases/download/v1.5.0/GTA-VI-01.002.002-Never-Die.zip) · [All Weapons](https://github.com/Eizovoid/gta-vi-ps5-patches/releases/download/v1.5.0/GTA-VI-01.002.002-All-Weapons.zip) · [VI-Patch](https://github.com/Eizovoid/gta-vi-ps5-patches/releases/download/v1.5.0/GTA-VI-01.002.002-VI-Patch-Updates.zip) | [9 presets + 10 options](https://github.com/Eizovoid/gta-vi-ps5-patches/releases/download/v1.5.0/GTA-VI-01.002.002-HSgod-FPS-Unlocker-v1.21.zip) |
| **01.002.001** | [40 entries](https://github.com/Eizovoid/gta-vi-ps5-patches/releases/download/v1.5.0/GTA-VI-All-Patches.zip) | [FPS counter (ZIP)](https://github.com/Eizovoid/gta-vi-ps5-patches/releases/download/v1.5.0/GTA-VI-01.002.001-In-game-FPS-Counter.zip) | [Story fixes (ZIP)](https://github.com/Eizovoid/gta-vi-ps5-patches/releases/download/v1.5.0/GTA-VI-01.002.001-Mission-AutoSaves-with-Cheats.zip) | [1 fix](https://github.com/Eizovoid/gta-vi-ps5-patches/releases/download/v1.5.0/GTA-VI-Close-Game-Hang-Fix.zip) | [Never Die](https://github.com/Eizovoid/gta-vi-ps5-patches/releases/download/v1.5.0/GTA-VI-01.002.001-Never-Die.zip) · [All Weapons](https://github.com/Eizovoid/gta-vi-ps5-patches/releases/download/v1.5.0/GTA-VI-01.002.001-All-Weapons.zip) · [VI-Patch](https://github.com/Eizovoid/gta-vi-ps5-patches/releases/download/v1.5.0/GTA-VI-01.002.001-VI-Patch-Updates.zip) | [9 presets + 10 options](https://github.com/Eizovoid/gta-vi-ps5-patches/releases/download/v1.5.0/GTA-VI-HSgod-FPS-Unlocker-v1.21.zip) |

The standalone **Close Game error fix** is available for **01.002.001**. Both versions include the two weather options and ZiZc3’s **Uncensored** patch for Australian and New Zealand story-mode copies.

## Install

1. Download **one** ZIP from the table above and extract `PPSA38500.xml`. Choose **All patches** for the complete set for your version. If you already have a customized file with that name, back it up before replacing it.
2. Copy the file to `/data/user/patches/xml_prospero/PPSA38500.xml` on the PS5.
3. With **PS Patch System** running, open its **PS5** tab, select **Grand Theft Auto VI**, and check the patches you want.
4. Launch the game. If GTA VI was already open, close it and launch it again for the new selections to take effect.

## In-game FPS counter

The compact counter starts visible at the bottom of the screen. **Hold R1 and click R3** (press the right stick) to hide FPS, CPU and GPU together. Release R3 and click it again while holding R1 to show the panel. You can toggle it throughout gameplay.

**FPS** shows the game’s frame-update rate. **CPU** and **GPU** show frame times in milliseconds. Enable one counter entry in Patch Manager and relaunch GTA VI once after switching from an older counter. The counter can run alongside one FPS preset.

The R1 + R3 counter was tested in gameplay on **01.002.002**. The controller mapping and HUD routines match on **01.002.001**. In-game testing on that version is pending.

<a id="mission-autosaves-with-cheats"></a>

## Story Missions with Cheats

Enable **Story Missions with Cheats (All-in-One) v0.5** to keep mission autosaves and follow-up map markers available after using cheats. It also enables cheat input during missions where the individual code is supported and suppresses the local cheat-use stat and session flag. This single entry replaces the earlier autosave, marker, in-mission input and local-state patches. The game may still display its usual cheat warning.

## Cheat replacements

Open the in-game phone, hold **L1 + R1**, and enter the directions on the D-pad.

| Patch | Button sequence | Effect |
| --- | --- | --- |
| **Never Die v0.2.2** | ↓ ↑ ↑ ↑ ↑ ↑ ↑ ↑ ↓ | Replaces **No Fall Damage** with player damage protection. Enter it again to turn it off. Activating another cheat that shares its slot can turn it off too. |
| **All Weapons v0.8** | → ↑ ← ↑ → ↑ ← ↑ ↑ | Replaces **Hauners H-AT**. Fills empty weapon-wheel slots, adds the remaining weapons to the personal vehicle trunk, and refills ammo. Re-enter it to restore missing weapons while keeping equipped choices and existing attachments. Brass knuckles fill **Melee**. The regular bat goes in the trunk. |

The original bytes at all 31 write locations for these three patches match in both executables. Gameplay verification on **01.002.001** is pending.

To unlock all 61 controller cheat codes early on a selected story save, use [GTA VI 61 CheatCodes Unlocker](https://github.com/Eizovoid/GTA-VI-61-CheatCodes-Unlocker).

## Close Game error fix · 01.002.001 only

Enable **Close Game error fix** if GTA VI plays normally but hangs on the PS menu’s **Close Game** command after loading story progress. In the **01.002.001** test on PS5 firmware **13.60**, the console waited about 39 seconds before reporting `CE-108255-1`.

The patch changes how GTA opens its disposable `SAVEDATA00` test slot. Opening it read-only lets the game finish the check without leaving a temporary write pending. In the console test, GTA loaded an existing manual save and closed normally from the controller. The manual save’s checksum matched before and after the test.

## All Patches collection

The full collection has **39 entries for 01.002.002** and **40 for 01.002.001**, which also includes the standalone Close Game fix. The HSgod FPS presets and graphics options are the last 19 entries in each bundle.

| Patch | In-game effect | Author |
| --- | --- | --- |
| **In-game FPS counter (R1 + R3 to show or hide)** | Hold **R1** and click **R3** to show or hide the frame rate and CPU/GPU frame times. [Counter details](#in-game-fps-counter) | EizoVoid |
| **Story Missions with Cheats v0.5** | Keeps mission autosaves and follow-up markers available and enables supported in-mission cheat input. [Story fixes](#story-missions-with-cheats) | EizoVoid |
| **Never Die** | Toggles damage protection using the original No Fall Damage code. [Button sequence](#cheat-replacements) | EizoVoid |
| **All Weapons** | Refills the weapon wheel and personal vehicle trunk using the original H-AT code. [Button sequence](#cheat-replacements) | EizoVoid |
| **Close Game error fix** (01.002.001 only) | Fixes the hang when closing GTA VI from the PS menu after loading story progress. | EizoVoid |
| **First person** | While on foot, press **R3 + D-pad Right** to switch between first- and third-person views. | ZiZc3 |
| **No Vignette** | Keeps the edges of the screen clear while aiming or driving at speed. | ZiZc3 |
| **No depth of field** | Keeps background detail in focus by disabling depth-of-field blur. | ZiZc3 |
| **Skip intro logos** | Goes directly to the loading sequence at startup. | ZiZc3 |
| **Weather fix v3.3** | Restores seasonal weather based on the current story chapter. Choose one weather fix. | ZiZc3, TaPiOn-, idarius |
| **Weather fix Classic** | Restores weather and seasons independently of the story chapter. | ZiZc3 |
| **No clothing v2.2** | Hold **D-pad Down** and press **R3** to toggle clothing for Jason, Lucia, Mandy or Vicky. Fixes story scripts re-dressing Lucia. | ZiZc3 |
| **Mandy replaces Lucia v1.1** | Applies Mandy’s face and outfit in new games and after loading a save. | ZiZc3 |
| **Uncensored** | Restores cut story-mode content on Australian and New Zealand copies. Restored items have no inventory icons. | [ZiZc3](https://github.com/ZiZc3/VI-Patch) |
| **No lens flare** | Removes lens flares from the sun and lights. | ZiZc3 |
| **No Bloom** | Removes the glow around bright lights. Can be used with No lens flare. | ZiZc3 |
| **No Motion Blur** | Disables motion blur. | ZiZc3 |
| **No Dark Edges** | Removes dark shading around the screen edges. Can be used with No Vignette. | OverkillLabs3 |
| **1080p** | Renders the game at 1080p instead of 1440p. | ZiZc3, HSgod |
| **60 FPS** | Targets 60 FPS on a 120 Hz display. [Setup](#40-fps-and-60-fps) | Criminal |
| **40 FPS** | Targets 40 FPS on a 120 Hz display. [Setup](#40-fps-and-60-fps) | ZiZc3, Criminal, HSgod |
| **HSgod v1.21 FPS presets and graphics options** | Choose one of nine presets. Ten optional settings adjust shadows, reflections, volumetrics, BVH, motion blur, upscaling and draw distance. [Preset list and selection guide](#hsgod-v121-fps-presets) | HSgod and EizoVoid |

The camera, character and visual mods come from [@ZiZc3’s VI-Patch](https://github.com/ZiZc3/VI-Patch). The v1.21 graphics presets are based on [@HSgod’s GTA VI FPS Unlocker](https://github.com/HSgod/ps5-fpsunlocker-gta6).

## 40 FPS and 60 FPS

The full collection also includes **60 FPS** (Criminal) and **40 FPS** (ZiZc3, Criminal and HSgod). Choose one frame-rate option per launch. These two entries require a 120 Hz screen and forced 120 Hz output in PS Patch System.

## HSgod v1.21 FPS presets

Choose **one FPS preset** for your model and leave the separate **1080p**, **40 FPS**, and **60 FPS** overrides off. Each preset includes HSgod’s Close Game fix and frame-timing correction. FPS is a target and varies with the scene. [HSgod’s v1.21 release](https://github.com/HSgod/ps5-fpsunlocker-gta6/releases/tag/v1.21)

| Console | Preset in Patch Manager order | FPS target | Internal resolution | Game output |
| --- | --- | ---: | --- | --- |
| PS5 Fat / Slim | EizoVoid 768×432 | 60 | 768×432 | 1080p |
| PS5 Fat / Slim | Balanced | 60 | 1920×1080 | Stock 4K |
| PS5 Fat / Slim | Balanced (1080p output) | 60 | 960×540 | 1080p |
| PS5 Fat / Slim | Active 120 Hz | 40 | 2112×1188 | Stock 4K |
| PS5 Fat / Slim | 60 Hz TV | 30 | 1920×1080 | Stock 4K |
| PS5 Fat / Slim | 1440p monitor | 60 | Stock scale | 1440p |
| PS5 Pro | Balanced | 60 | 2112×1188 | Stock 4K |
| PS5 Pro | Active 120 Hz | 40 | 2304×1296 | Stock 4K |
| PS5 Pro | Half-res RT | 60 | 1920×1080 | Stock 4K |

The **40 FPS presets require an active 120 Hz output signal**. On a 60 Hz screen, choose a 60 Hz preset. Automatic HDMI negotiation and fallback, background monitoring, and the experimental above-stock render-heap modes are features of HSgod’s ELF. [Upstream settings](https://github.com/HSgod/ps5-fpsunlocker-gta6/blob/v1.21/SETTINGS.md)

**Optional graphics settings**

- **Shadows** — choose one level or leave all three off. Level 2 adds fast soft shadows. Level 3 also disables dynamic and distant ray-traced shadows.
- **Draw distance** — choose 75% or 80%, or leave both off for stock draw distance.
- **Low reflections**, **Low volumetrics**, **Low BVH quality**, and **Motion blur off** can be selected independently.
- **TAA2U upscaler** is an optional PS5 Pro setting.

EizoVoid converted HSgod’s graphics patches to XML and added the **768×432** and **Balanced (1080p output)** Fat / Slim presets. Both custom presets target a 1920×1080 game output buffer. The former renders fewer internal pixels for more performance headroom. The 768×432 preset has been tried in gameplay on **01.002.002**. Its patch sites were checked against the **01.002.001** executable.

## Credits

- **EizoVoid** maintains this collection and created the in-game FPS counter patch, Story Missions with Cheats, Never Die, All Weapons and the Close Game fix. [GitHub](https://github.com/Eizovoid)
- **Camera, visual, weather, and character mods** by [@ZiZc3](https://github.com/ZiZc3) · [VI-Patch](https://github.com/ZiZc3/VI-Patch)
- **No Dark Edges** by OverkillLabs3. **Weather fix v3.3** by ZiZc3, TaPiOn- and idarius.
- **Standalone frame-rate entries** are credited to Criminal (60 FPS) and ZiZc3, Criminal and HSgod (40 FPS).
- **FPS unlocker and graphics presets** by [@HSgod](https://github.com/HSgod) · [GTA VI FPS Unlocker](https://github.com/HSgod/ps5-fpsunlocker-gta6)
- **illusionyy** developed the patch manager that loads this collection. [PS Patch System](https://github.com/illusionyy/ps-patch-system)
