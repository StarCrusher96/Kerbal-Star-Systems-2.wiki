![KSP Version](https://img.shields.io/badge/KSP-1.12.x-brightgreen)
![RAM](https://img.shields.io/badge/RAM-16GB+-orange)
![GPU](https://img.shields.io/badge/GPU-2GB%20VRAM-purple)
![CKAN](https://img.shields.io/badge/CKAN-NOT%20SUPPORTED-red)
![Install](https://img.shields.io/badge/Install-Manual%20Only-blue)
![License](https://img.shields.io/badge/License-CC%20BY--NC--ND%204.0-blue)

Follow these steps to get **Kerbal Star Systems 2** up and running in your KSP install.

---

## 🖥️ System Requirements

* **KSP Version**: `1.12.x`  
* **RAM**: 16 GB minimum  
* **GPU**: 1–2 GB VRAM recommended

---

> 🛑 **Important:** KSS2 is not distributed via CKAN.  
> Please do not redistribute or attempt to index this mod without permission. Manual installation ensures correct file handling and system compatibility.

## 📁 Step 1: Download KSS2 Files

Before installing, remove any **older versions** of `KSS2` or `Galaxies Unbound` from your `GameData` folder.

Download the following `.zip` files from the [KSS2 GitHub](https://github.com/StarCrusher96/Kerbal-Star-Systems-2/releases):

* `KSS2_Core.zip`  
* One or more system packs (e.g. `SystemAlphaCentauri`, `SystemLuhman16`, etc.)  
* *(Optional)* `ContractPack.zip` for extra career contracts

---

## 🗂️ Step 2: Install KSS2

📺 Need help? This video shows how to install the `.zip` files properly:

[![Watch the video](https://img.youtube.com/vi/FBqJF5BtcIE/0.jpg)](https://www.youtube.com/watch?v=FBqJF5BtcIE)

> 🎥 **Video by [SPACEMAN_98](https://www.youtube.com/@SPACEMAN_98):** [KSS2 install Guide](https://www.youtube.com/watch?v=FBqJF5BtcIE)

---

Each `.zip` contains a `GameData` folder. To install:

1. Open each `.zip` and drag the **contents** of the `GameData` folder into your main `Kerbal Space Program/GameData` directory.  
2. Let the files merge into **a single `KSS2` folder**.

> ✅ You should end up with just one `KSS2` folder in `GameData`  
>  
> ❌ Do **not** leave folders like `KSS2_Core`, `SystemAlphaCentauri`, etc., as separate entries.  
> Everything should be merged inside `GameData/KSS2`.

Your `KSS2` folder should look like this:

![KSS2Folder](https://github.com/user-attachments/assets/14c91616-038d-4200-998f-61d7afcf2de6)

> 🧠 **Tip:** Install your KSS2 star systems *first*, before layering on other visual or gameplay mods (like EVE, Scatterer, partmods, etc.).
This helps avoid conflicts and makes troubleshooting much easier.

---

## 🔗 Step 3: Install Required Dependencies

Install **all** of the following mods:

* 🔗 [Kopernicus](https://github.com/kopernicus/kopernicus/releases) *(v217 or newer)*  
* 🌌 [KopernicusExpansion-ER](https://github.com/VabienArt/KopernicusExpansion-Continueder/releases) *(for wormholes and FX)*  
* 🛠️ [KSP Community Fixes](https://github.com/KSPModdingLibs/KSPCommunityFixes/releases) *(patches core bugs)*  
* 🧩 [VertexMitchellNetravaliHeightMap](https://github.com/pkmniako/Kopernicus_VertexMitchellNetravaliHeightMap) 
* 🌀 [VertexHeightOblateAdvanced](https://github.com/jamespglaze/VertexHeightOblateAdvanced/releases)
* 🌀 [VertexColorMapEmissive](https://github.com/jamespglaze/VertexColorMapEmissive/releases/tag/v1.1.0)

### 🔧 Sigma Mods (Now Manual)

These were previously bundled with KSS2 but must now be installed manually:

* 🔀 [Sigma Binary](https://github.com/Sigma88/Sigma-Binary) – Enables accurate binaries  
* 🌡️ [Sigma HeatShifter](https://github.com/Sigma88/Sigma-HeatShifter) – Modifies heat behavior in atmospheres  
* 🖼️ [Sigma LoadingScreens](https://github.com/Sigma88/Sigma-Replacements/releases/tag/B_v0.5.1) – Customizes loading screens  
* 🌌 [Sigma Replacements – SkyBox](https://github.com/Sigma88/Sigma-Replacements) – Custom skybox visuals  

---

## 🌅 Step 4: Visual Enhancements *(Optional but Recommended)*

> ⚠️ **Use Volumetric EVE only.**  
> Do **not** install **Legacy EVE** or **EVE Redux** — they are incompatible and will break visuals.

### 🔱 Core Visual Mods

* ☁️ [Volumetric EVE](https://www.patreon.com/c/blackrack/posts) – Volumetric clouds, auroras, geysers *(paid mod)*  
* 🌅 [Scatterer](https://github.com/LGhassen/Scatterer/releases) – Atmospheric scattering and oceans  
* 🪨 [Parallax Continued](https://github.com/Gameslinx/Parallax-Continued/releases/tag/1.0.1) – High-detail terrain and tessellation *(strongly recommended)*

[![Parallax Continued: CKAN broken — manual install](https://img.shields.io/badge/Parallax%20Continued-CKAN%20broken%20—%20manual%20install-red?style=for-the-badge)](https://github.com/Gameslinx/Parallax-Continued/releases/tag/1.0.1)

### ✨ Optional Enhancements

* 🌌 [Singularity](https://github.com/LGhassen/Singularity) – Visuals for black holes and wormholes  
* 🔥 [Firefly](https://spacedock.info/mod/3813/Firefly) – Re-entry visual effects  
* 🌠 [INSTANTIATOR](https://github.com/TheWhiteGuardian/Unofficial_INSTANTIATOR) – Pulsar effects 
* 🔭 [Distant Object Enhancement](https://github.com/net-lisias-ksp/DistantObject) – Long-range object visibility (redundant with Scatterer)
* ✨ [PlanetShine](https://forum.kerbalspaceprogram.com/topic/173138) – Adds glow from nearby planets/moons  
* 💡 [Deferred Rendering](https://github.com/LGhassen/Deferred/releases/tag/1.2.6.0) – Enhanced lighting engine *(optional)*

---

## ⚙️ Step 5: Configure Your Experience

Open `KSS2Settings.cfg` inside the `KSS2` folder to adjust gameplay settings.

### 🔧 Core Gameplay

* `HomeSwitch = False/Alva`
  Sets your starting planet: keep **Kerbin** or start on **Alva** (Nova Kirbani).

  ⚠️ *Not compatible with stock-altering mods.*

* `DistanceFactor = 1`
  Scales interstellar distances.
  Options: `0.5`, `1` *(default)*, `10`, `100`

* `Rescale = 1`
  Resizes planetary bodies.
  Requires: **Sigma Dimensions**
  Options: `1` *(stock)*, `2.5`, `10`

### 🌍 Expansions

*Require the Alpha Centauri system to be installed.*

* `PandorExpansion = True/False`
  Adds **Pandor**, a lush habitable moon of Novin.

* `BlaloExpansion = True/False`
  Adds the iconic **Blalo**, now a polluted, ancient world.

* `HabitableProximaB = True/False`
  Makes **Proxima b** a viable homeworld.

### 🎨 Visual & Aesthetic

* `StarProperties = Stock/Realistic`
  Sets star sizes and visuals.

* `DisableSkybox = True/False`
  Enables or disables the custom KSS2 skybox.

* `FlareOverride = True/False`
  Replaces all other sunflares with KSS2’s own.

* `StockIcons = True/False`
  Enables KSS2’s custom icons in map view.

### 🛰️ Space Features

* `Wormholes = True/False`
  Activates the interstellar wormhole travel network.

* `KerbolWormhole = True/False`
  Enables a wormhole linking **Kerbol** to **Alpha Centauri**.

* `Anomalies = True/False`
  Adds hidden deep-space content *(requires Blueshift)*.

* `Exotics = True/False`
  Unlocks rare and extreme challenges in special systems.

### 📡 CommNet Support

* `InterstellarCommNet = True/False`
  Adds relay stations for cross-system communication.

### ☄️ Asteroids

* `SunAsteroids = True/False`
  Enables asteroid belts in the **Kerbol system**.

* `ExtraSolarAsteroids = True/False`
  Enables asteroid belts in **KSS2 systems**.

---

## 🧪 Known Issues

* ❌ **Legacy EVE is not supported**  
* ⚠️ Green Flashes at Luhman 16 A & B – Caused by TUFX HDR. Disabling HDR in TUFX settings will fix it.
* ⚠️ **Maneuver Tool Bug** – KSP 1.12’s stock maneuver planner may break timewarp

→ Use [KSP Community Fixes](https://github.com/KSPModdingLibs/KSPCommunityFixes)

![screenshot](https://raw.githubusercontent.com/KSPModdingLibs/KSPCommunityFixes/master/Screenshots/settings.gif)

* 🌑 **Dark Planet Bug** – Set *Texture Quality* to **Full** in KSP settings to avoid black planets

---

## 💬 Need Help?

Join the [KSS2 Discord](https://discord.com/invite/8mKywDaujE) for support, bug reports, and development previews.