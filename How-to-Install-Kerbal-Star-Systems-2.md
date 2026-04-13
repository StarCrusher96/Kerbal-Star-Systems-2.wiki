Follow this guide to install Kerbal Star Systems 2 (KSS2) correctly for Kerbal Space Program 1.12.x.
Manual installation is required - [CKAN is not supported](https://github.com/StarCrusher96/Kerbal-Star-Systems-2/wiki/Transparency-&-Asset-Policy#-absence-on-ckan).

---

## System Requirements

Component | Minimum | Recommended
-- | -- | --
KSP Version | 1.12.x | Latest 1.12.x release
RAM | 16 GB | 16-32 GB for heavy mod setups
GPU | 2 GB VRAM | 4 GB+ VRAM
Disk Space | 5 GB | 10 GB with all packs installed
Platform | Windows | macOS/Linux untested

> 🛑 **Important:** KSS2 is not distributed via CKAN.  
> Please do not redistribute or attempt to index this mod without permission.  
> Manual installation ensures correct file handling and compatibility.

---

## Step-by-Step Installation
### 1. Download the latest release

* Visit [GitHub Releases](https://github.com/StarCrusher96/Kerbal-Star-Systems-2/releases)
* Download the newest .zip files (Core_Configs, Core_Textures + at least 1 system)

### ➡ Installation Video Guide
[![KSS2 Installation Tutorial](https://img.youtube.com/vi/FBqJF5BtcIE/0.jpg)](https://www.youtube.com/watch?v=bGw612trMy4)

### 2. Unzip KSS2
* Extract the download and place the `KSS2` folder(s) directly into your `GameData` directory.

Result:
`Kerbal Space Program/GameData/KSS2`

<img width="153" height="306" alt="folder" src="https://github.com/user-attachments/assets/d14fe36c-07c2-4d3f-9dea-e5d9ff6eccea" />


### 3. Install dependencies
* Required mods (specific versions listed on their pages):

| Dependency | Source | Purpose |
|-------------|---------|---------|
| Kopernicus | [GitHub](https://github.com/Kopernicus/Kopernicus/releases) | Required framework for custom planetary systems |
| HarmonyKSP | [GitHub](https://github.com/KSPModdingLibs/HarmonyKSP/releases) | Required framework for custom planetary systems |
| KSPTextureLoader | [GitHub](https://github.com/Phantomical/KSPTextureLoader/releases) | Optimizes texture loading and memory usage |
| ModuleManager | [KSP Forum](https://forum.kerbalspaceprogram.com/topic/50533-18x-112x-module-manager-423-july-03th-2023-fireworks-season/) | Applies config patches at game load |
| KopernicusExpansion-ER | [Github](https://github.com/VabienArt/KopernicusExpansion-Continueder/releases) | Enables wormholes and special FX |
| KSP Community Fixes | [Github](https://github.com/KSPModdingLibs/KSPCommunityFixes/releases) | Critical bugfix pack |
| VertexMitchellNetravaliHeightMap | [Github](https://github.com/pkmniako/Kopernicus_VertexMitchellNetravaliHeightMap) | Advanced terrain detail |
| VertexHeightOblateAdvanced | [Github](https://github.com/jamespglaze/VertexHeightOblateAdvanced/releases) | Oblate planet shapes |
| VertexColorMapEmissive | [Github](https://github.com/jamespglaze/VertexColorMapEmissive/releases) | Adds emissive color mapping |

* recommended enhancements (optional)

| Mod | Source | Purpose |
|-----|---------|--------------|
| Parallax Continued | [GitHub](https://github.com/Gameslinx/Parallax-Continued/releases) | High-detail terrain and tessellation *(manual install required)* |
| Scaled Decorator | [GitHub](https://github.com/Sushutt/ScaledDecorator/releases) | Unity Effects |
| Sigma Binary | [GitHub](https://github.com/Sigma88/Sigma-Binary) | Accurate binary celestial behavior |
| Sigma HeatShifter | [GitHub](https://github.com/Sigma88/Sigma-HeatShifter) | Realistic atmospheric heating |
| Sigma LoadingScreens | [GitHub](https://github.com/Sigma88/Sigma-LoadingScreens/releases/tag/v0.5.0) | Custom loading screens |
| Sigma Replacements – SkyBox | [GitHub](https://github.com/Sigma88/Sigma-Replacements/releases/tag/B_v0.5.1) | Custom skybox for deep-space environments |
| Volumetric EVE (v5 only!) | [Patreon](https://www.patreon.com/c/blackrack/posts) | Volumetric clouds, auroras, geysers *(requires Scatterer)* |
| Scatterer                | [GitHub](https://github.com/LGhassen/Scatterer/releases)  | Atmospheres, ocean shaders, and light scattering *(used by Volumetric EVE)* |

* extra visual options

| Mod | Source | Purpose |
|-----|---------|--------------|
| Singularity | [GitHub](https://github.com/LGhassen/Singularity) | Black hole and wormhole rendering |
| Firefly | [SpaceDock](https://spacedock.info/mod/3813/Firefly) | Realistic re-entry and plasma effects |
| Distant Object Enhancement | [GitHub](https://github.com/net-lisias-ksp/DistantObject) | Long-range object visibility *(may overlap with Scatterer)* |
| PlanetShine | [Forum](https://forum.kerbalspaceprogram.com/topic/173138) | Reflected glow from planets and moons |
| Deferred Rendering | [GitHub](https://github.com/LGhassen/Deferred/releases/tag/1.2.6.0) | Optional global lighting overhaul | 

### 4. Launch KSP
* Start the game normally.
* The first load may take several minutes.

---

## ⚠️ Important Notes

* CKAN is not supported - install manually to prevent path errors.
* Do not rename folders (configs reference exact paths).
* The first load may take 2-5 minutes due to Kopernicus caching.
* Avoid legacy visual packs (e.g. Stock EVE, Astronomer’s Visual Pack).

---

## ✅ Verify Installation

1. The KSS2 splash art appears on startup.
2. In the Tracking Station, additional star systems are visible.
3. If you only see Kerbol:
* Check that Kopernicus and ModularFlightIntegrator are installed.
* Confirm you don’t have a nested GameData/GameData/ folder.
* Confirm you got only 1 KSS2 folder in GameData
* Confirm you installed Core + at least 1 system

---

## 🧪 Troubleshooting
Issue | Cause | Fix
-- | -- | --
Black planets | Texture Quality set to Half | Set to Full in KSP graphics settings
Missing atmospheres | Scatterer missing | Reinstall Scatterer
Crash on load | Out of RAM | Remove heavy visual mods or increase paging file
Long loading times | Normal behavior | Wait 2-5 minutes for Kopernicus cache

> 💬 Need help? Join our [Discord](https://discord.com/invite/8mKywDaujE)
 for installation support.

