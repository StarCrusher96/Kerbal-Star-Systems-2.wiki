![KSP Version](https://img.shields.io/badge/KSP-1.12.x-brightgreen)
![RAM](https://img.shields.io/badge/RAM-16GB+-orange)
![GPU](https://img.shields.io/badge/GPU-2GB%20VRAM-purple)
![CKAN](https://img.shields.io/badge/CKAN-NOT%20SUPPORTED-red)
![Install](https://img.shields.io/badge/Install-Manual%20Only-blue)
![License](https://img.shields.io/badge/License-CC%20BY--NC--ND%204.0-blue)

# 🚀 Installing Kerbal Star Systems 2

Follow these steps to install **KSS2** into your Kerbal Space Program.

---

## 🖥️ System Requirements

* **KSP Version**: `1.12.x`  
* **RAM**: 16 GB minimum  
* **GPU**: 1–2 GB VRAM recommended  

> 🛑 **Important:** KSS2 is not distributed via CKAN.  
> Please do not redistribute or attempt to index this mod without permission.  
> Manual installation ensures correct file handling and compatibility.

---

## 📁 Step 1: Download KSS2 Files

Before installing, remove any **older versions** of `KSS2` or `Galaxies Unbound` from your `GameData` folder.  

Download the following `.zip` files from the [KSS2 GitHub Releases](https://github.com/StarCrusher96/Kerbal-Star-Systems-2/releases):

- `KSS2_Core.zip`  
- One or more system packs (e.g. `SystemAlphaCentauri`, `SystemLuhman16`, etc.)  
- *(Optional)* `ContractPack.zip` for extra career contracts  

---

## 🗂️ Step 2: Install KSS2

📺 Need help? Watch this step-by-step video tutorial:

[![Watch the video](https://img.youtube.com/vi/FBqJF5BtcIE/0.jpg)](https://www.youtube.com/watch?v=FBqJF5BtcIE)

🎥 **Video by [SPACEMAN_98](https://www.youtube.com/@SPACEMAN_98)**  

---

Each `.zip` contains a `GameData` folder. To install:

1. Open each `.zip` and drag the **contents** of the `GameData` folder into your main `Kerbal Space Program/GameData` directory.  
2. Allow the files to merge into **a single `KSS2` folder**.  

✅ You should end up with **one folder**: `GameData/KSS2`  
❌ Do **not** leave `KSS2_Core`, `SystemAlphaCentauri`, etc. as separate folders.  

Your `KSS2` folder should look like this:  

![KSS2Folder](https://github.com/user-attachments/assets/14c91616-038d-4200-998f-61d7afcf2de6)

> 🧠 **Tip:** Install KSS2 first, then layer on visual/gameplay mods (EVE, Scatterer, parts, etc.).  
This avoids conflicts and makes troubleshooting easier.  

---

## 🔗 Step 3: Dependencies & Enhancements

These mods enhance or enable KSS2, but not all are strictly required.  
Install in this order to reduce conflicts.  

---

### ✅ Required Mods (Install First)

| Mod | Minimum Version / Notes |
|---|---------------------------|
| [Kopernicus](https://github.com/kopernicus/kopernicus/releases) | v217+ — required for planets/stars |
| [KopernicusExpansion-ER](https://github.com/VabienArt/KopernicusExpansion-Continueder/releases) | Enables wormholes & special FX |
| [KSP Community Fixes](https://github.com/KSPModdingLibs/KSPCommunityFixes/releases) | Critical bugfix pack |
| [VertexMitchellNetravaliHeightMap](https://github.com/pkmniako/Kopernicus_VertexMitchellNetravaliHeightMap) | Advanced terrain detail |
| [VertexHeightOblateAdvanced](https://github.com/jamespglaze/VertexHeightOblateAdvanced/releases) | Oblate planet shapes |
| [VertexColorMapEmissive (v1.1.0)](https://github.com/jamespglaze/VertexColorMapEmissive/releases/tag/v1.1.0) | Adds emissive color mapping |

---

### 🛠 Recommended Enhancements (Optional)

| Mod | What It Adds |
|---|---------------|
| [Sigma Binary](https://github.com/Sigma88/Sigma-Binary) | Accurate binary star behavior |
| [Sigma HeatShifter](https://github.com/Sigma88/Sigma-HeatShifter) | Realistic atmospheric heating |
| [Sigma LoadingScreens](https://github.com/Sigma88/Sigma-Replacements/releases/tag/B_v0.5.1) | Custom loading screens |
| [Sigma Replacements – SkyBox](https://github.com/Sigma88/Sigma-Replacements) | Custom space skybox |
| [Volumetric EVE](https://www.patreon.com/c/blackrack/posts) | Clouds, auroras, geysers *(paid)* |
| [Scatterer](https://github.com/LGhassen/Scatterer/releases) | Atmospheres & oceans |
| [Parallax Continued](https://github.com/Gameslinx/Parallax-Continued/releases/tag/1.0.1) | High-detail terrain *(manual install required)* |

---

### ✨ Extra Visual Options

- [Singularity](https://github.com/LGhassen/Singularity) — black hole & wormhole rendering  
- [Firefly](https://spacedock.info/mod/3813/Firefly) — re-entry effects  
- [INSTANTIATOR](https://github.com/TheWhiteGuardian/Unofficial_INSTANTIATOR) — pulsar visuals  
- [Distant Object Enhancement](https://github.com/net-lisias-ksp/DistantObject) — long-range visibility (overlaps Scatterer)  
- [PlanetShine](https://forum.kerbalspaceprogram.com/topic/173138) — reflected glow from planets/moons  
- [Deferred Rendering](https://github.com/LGhassen/Deferred/releases/tag/1.2.6.0) — optional lighting overhaul  

---

### ⚠️ Installation Order & Conflicts

- Always install **Required Mods first**  
- Then install **Recommended Enhancements**  
- Add **Extra Visual Mods** last, if desired  
- Avoid **Legacy EVE** or **EVE Redux** (incompatible)  
- Be cautious with overlapping mods (e.g., Scatterer vs Distant Object)  

---

## ⚙️ Step 4: Configure Your Experience

Edit `KSS2Settings.cfg` in the `KSS2` folder to adjust gameplay, visuals, and expansions.

Key options include:  

- **HomeSwitch** → start on Kerbin or Alva  
- **DistanceFactor** → scale interstellar distances (0.5–100)  
- **Rescale** → resize planetary bodies (requires Sigma Dimensions)  
- **Expansions** → enable Pandor, Blalo, Proxima b, etc.  
- **Visual Options** → toggle skybox, flares, custom icons  
- **Space Features** → wormholes, anomalies, exotic challenges  
- **CommNet Support** → interstellar relays  
- **Asteroids** → enable Kerbol & extrasolar asteroid belts  

---

## 🧪 Known Issues

- ❌ Legacy EVE not supported  
- ⚠️ Green flashes at Luhman 16 A & B → disable HDR in TUFX  
- ⚠️ Maneuver Tool bug (stock issue) → use [KSP Community Fixes](https://github.com/KSPModdingLibs/KSPCommunityFixes)  
- 🌑 Dark planet bug → set *Texture Quality* to **Full** in KSP settings  

![screenshot](https://raw.githubusercontent.com/KSPModdingLibs/KSPCommunityFixes/master/Screenshots/settings.gif)

---

## 💬 Need Help?

- Join the [KSS2 Discord](https://discord.com/invite/8mKywDaujE) for support, bug reports, and dev previews  
- Watch [YouTube devlogs](https://www.youtube.com/@starcrusher96) for updates  

---
