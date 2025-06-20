Follow these steps to get **Kerbal Star Systems 2** up and running in your KSP install.

---

## 🖥️ System Requirements

* **KSP Version**: `1.12.x`
* **RAM**: `16 GB` minimum
* **GPU**: `1–2 GB VRAM` recommended

---

## 📁 Step 1: Download KSS2 Files

Before installing, remove any **older versions** of `KSS2` or `Galaxies Unbound` from your `GameData` folder.

Download the following `.zip` files from the [[KSS2 GitHub](https://github.com/StarCrusher96/Kerbal-Star-Systems-2)](https://github.com/StarCrusher96/Kerbal-Star-Systems-2) or via Discord:

* `KSS2_Core.zip`
* One or more system packs (e.g. `SystemAlphaCentauri`, `SystemLuhman16`, etc.)
* *(Optional)* `ContractPack.zip` for extra career contracts

---

## 🗂️ Step 2: Install KSS2

Each `.zip` contains a `GameData` folder. To install:

1. Open each `.zip` and drag the **contents** of the `GameData` folder into your main `Kerbal Space Program/GameData` directory.
2. Let the files merge into **a single `KSS2` folder**.

> ✅ You should end up with just one `KSS2` folder in `GameData`
>
> ❌ Do **not** leave folders like `KSS2_Core`, `SystemAlphaCentauri`, etc., as separate entries.
> Everything should be merged inside `GameData/KSS2`.

Your `GameData` folder should look like this:

![KSS2Folder](https://github.com/user-attachments/assets/14c91616-038d-4200-998f-61d7afcf2de6)

> 💡 **Tip:** KSS2 supports **Volumetric EVE** only. Legacy EVE is not compatible.

---

## 🔗 Step 3: Install Required Dependencies

Install **all** of the following mods:

* 🔗 [`[Kopernicus](https://github.com/kopernicus/kopernicus/releases)`](https://github.com/kopernicus/kopernicus/releases) *(v217 or newer)*
* 🌌 [`[KopernicusExpansion-ER](https://github.com/VabienArt/KopernicusExpansion-Continueder/releases)`](https://github.com/VabienArt/KopernicusExpansion-Continueder/releases) *(for wormholes and FX)*
* 🛠️ [`[KSP Community Fixes](https://github.com/KSPModdingLibs/KSPCommunityFixes/releases)`](https://github.com/KSPModdingLibs/KSPCommunityFixes/releases) *(patches core bugs)*
* 🧩 [`[NiakoUtils](https://github.com/pkmniako/Kopernicus_VertexMitchellNetravaliHeightMap/releases)`](https://github.com/pkmniako/Kopernicus_VertexMitchellNetravaliHeightMap/releases) *(already bundled)*
* 🌀 [`[VertexHeightOblateAdvanced](https://github.com/jamespglaze/VertexHeightOblateAdvanced/releases)`](https://github.com/jamespglaze/VertexHeightOblateAdvanced/releases) *(already bundled)*

---

## 🌅 Step 4: Visual Enhancements *(Optional but Recommended)*

> ⚠️ **Use Volumetric EVE only.**
> Do **not** install **Legacy EVE** or **EVE Redux** — they are incompatible and will break visuals.

### 🔱 Core Visual Mods

* ☁️ [`[Volumetric EVE](https://www.patreon.com/c/blackrack/posts)`](https://www.patreon.com/c/blackrack/posts) – Volumetric clouds, auroras, geysers *(paid mod)*
* 🌅 [`[Scatterer](https://github.com/LGhassen/Scatterer/releases)`](https://github.com/LGhassen/Scatterer/releases) – Atmospheric scattering and oceans
* 🪨 [`[Parallax Continued](https://github.com/Gameslinx/Parallax-Continued/releases/tag/1.0.1)`](https://github.com/Gameslinx/Parallax-Continued/releases/tag/1.0.1) – High-detail terrain and tessellation *(strongly recommended)*

### ✨ Optional Enhancements

* 🌌 [`[Singularity](https://github.com/LGhassen/Singularity)`](https://github.com/LGhassen/Singularity) – Visuals for black holes and wormholes
* 🔥 [`[Firefly](https://spacedock.info/mod/3813/Firefly)`](https://spacedock.info/mod/3813/Firefly) – Re-entry visual effects
* 🌠 [`[INSTANTIATOR](https://github.com/TheWhiteGuardian/Unofficial_INSTANTIATOR)`](https://github.com/TheWhiteGuardian/Unofficial_INSTANTIATOR) – Pulsar and custom FX
* 🔭 [`[Distant Object Enhancement](https://github.com/net-lisias-ksp/DistantObject)`](https://github.com/net-lisias-ksp/DistantObject) – Long-range object visibility
* ✨ [`[PlanetShine](https://forum.kerbalspaceprogram.com/topic/173138)`](https://forum.kerbalspaceprogram.com/topic/173138) – Adds glow from nearby planets/moons
* 💡 [`[Deferred Rendering](https://github.com/LGhassen/Deferred/releases/tag/1.2.6.0)`](https://github.com/LGhassen/Deferred/releases/tag/1.2.6.0) – Enhanced lighting engine *(optional)*

---

## ⚙️ Step 5: Configure Your Experience

Open `KSS2Settings.cfg` inside the `KSS2` folder to adjust gameplay settings.

### 🔧 Core Options

* `KerbolRevamp = True/False` – Revamps the stock system *(in development)*
* `HomeSwitch = True/False` – Sets **Alva** as the starting planet
* `DistanceFactor = 1` – Changes system spacing (e.g. `0.5`, `10`, etc.)
* `Rescale = 1` – Planet size/rescale factor *(requires Sigma Dimensions)*

### 🌍 Expansions

* `PandorExpansion = True/False` – Adds **Pandor**, a habitable moon
* `HabitableProximaB = True/False` – Makes **Proxima b** a playable homeworld

### 🛰️ Gameplay Features

* `Wormholes = True/False` – Enables interstellar travel
* `KerbolWormhole = True/False` – Connects **Kerbol ↔ Alpha Centauri**
* `Anomalies = True/False` – Unlocks deep-space mysteries *(requires Blueshift)*
* `Exotics = True/False` – Adds rare and extreme systems
* `SunAsteroids / ExtraSolarAsteroids = True/False` – Enables asteroid belts

### 📡 CommNet Support

* `InterstellarCommNet = True/False` – Adds long-distance relay functionality

---

## 🧪 Known Issues

* ❌ **Legacy EVE is not supported**
* ⚠️ **Maneuver Tool Bug** – KSP 1.12’s stock maneuver planner may break timewarp

→ Use [`[KSP Community Fixes](https://github.com/KSPModdingLibs/KSPCommunityFixes)`](https://github.com/KSPModdingLibs/KSPCommunityFixes)

![screenshot](https://raw.githubusercontent.com/KSPModdingLibs/KSPCommunityFixes/master/Screenshots/settings.gif)

* 🌑 **Dark Planet Bug** – Set *Texture Quality* to **Full** in KSP settings to avoid black planets

---

## 💬 Need Help?

Join the [🌐 **KSS2 Discord**](https://discord.com/invite/8mKywDaujE) for support, bug reports, and development previews.

---
