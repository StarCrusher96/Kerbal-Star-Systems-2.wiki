Follow these steps to get **Kerbal Star Systems 2** up and running in your KSP install.

---

## 🖥️ System Requirements

* **KSP Version**: 1.12.x
* **RAM**: 16 GB minimum
* **GPU**: 1–2 GB VRAM recommended

---

Sure — here’s a version where the instructions are smoothly integrated into the “Download KSS2” section **without calling it Step 1**, keeping the tone consistent with the rest of the guide:

---

## 📁 Step 1: Download KSS2

Before installing, remove any **older versions** of KSS2 or **Galaxies Unbound** from your `GameData` folder.

Download the following `.zip` files:

* `KSS2_Core.zip`
* One or more system packs (e.g. `SystemAlphaCentauri`, `SystemLuhman16`, etc.)
* *(Optional)* `ContractPack.zip` for career contracts

Each `.zip` contains a `GameData` folder. To install:

1. Open the `.zip` files and drag the contents of each `GameData` into your main `Kerbal Space Program/GameData` directory.
2. All files will merge into **one unified `KSS2` folder**.

> ✅ You should see only **one `KSS2` folder** in `GameData` — no separate `KSS2_Core`, `KSS2_AlphaCentauri`, etc.
> ❌ Do **not** install multiple KSS2-related folders side by side.

Your KSS2 install should look like this:

![KSS2Folder](https://github.com/user-attachments/assets/14c91616-038d-4200-998f-61d7afcf2de6)

> 💡 **Tip:** KSS2 supports **Volumetric EVE** only. Legacy EVE is not compatible.

---

## 🔗 Step 2: Install Required Dependencies

Install **all** of the following:

* 🔗 [Kopernicus](https://github.com/kopernicus/kopernicus/releases) *(v217 or newer)*
* 🌌 [KopernicusExpansion-ER](https://github.com/VabienArt/KopernicusExpansion-Continueder/releases) *(for wormholes and FX)*
* 🛠️ [KSP Community Fixes](https://github.com/KSPModdingLibs/KSPCommunityFixes/releases) *(patches core bugs)*
* 🧩 [NiakoUtils](https://github.com/pkmniako/Kopernicus_VertexMitchellNetravaliHeightMap/releases) *(already bundled)*
* 🌀 [VertexHeightOblateAdvanced](https://github.com/jamespglaze/VertexHeightOblateAdvanced/releases) *(already bundled)*

---

## 🌅 Step 3: Visual Enhancements *(Optional but Recommended)*

> ⚠️ **Important:** Use **Volumetric EVE** only.
> Do **not** use **Legacy EVE** or **EVE Redux** — they are **incompatible** and will cause bugs.

### 🔱 Core Visual Mods *(Recommended)*

* ☁️ **[Volumetric EVE](https://www.patreon.com/c/blackrack/posts)** – Volumetric clouds, auroras, and geysers *(paid mod)*
* 🌅 **[Scatterer](https://github.com/LGhassen/Scatterer/releases)** – Atmospheric scattering and ocean shaders
* 🪨 **[Parallax Continued](https://github.com/Gameslinx/Parallax-Continued/releases/tag/1.0.1)** – High-detail terrain with tessellation and scatters *(strongly recommended)*

### ✨ Optional Enhancements

* 🌌 **[Singularity](https://github.com/LGhassen/Singularity)** – Visuals for black holes and wormholes
* 🔥 **[Firefly](https://spacedock.info/mod/3813/Firefly)** – Realistic re-entry visual effects
* 🌠 **[INSTANTIATOR](https://github.com/TheWhiteGuardian/Unofficial_INSTANTIATOR)** – Pulsar effects
* 🔭 **[Distant Object Enhancement](https://github.com/net-lisias-ksp/DistantObject)** – Visibility of distant planets/moons *(redundant if using Scatterer)*
* ✨ **[PlanetShine](https://forum.kerbalspaceprogram.com/topic/173138)** – Ambient light and glow from nearby bodies
* 💡 **[Deferred Rendering](https://github.com/LGhassen/Deferred/releases/tag/1.2.6.0)** – Improves shader performance and lighting *(optional)*

---

## ⚙️ Step 4: Configure Your Experience

Open the `KSS2Settings.cfg` inside the `KSS2` folder to customize gameplay.

### 🔧 Core Settings

* `KerbolRevamp = True/False` – Enables stock system revamp *(in dev)*
* `HomeSwitch = True/False` – Sets **Alva** as homeworld instead of Kerbin
* `DistanceFactor = 1` – Spacing multiplier *(e.g. 0.5, 1, 10, 100)*
* `Rescale = 1` – Rescales systems *(requires Sigma Dimensions)*

### 🌍 Expansions

* `PandorExpansion = True/False` – Adds **Pandor**, a habitable moon of Novin
* `HabitableProximaB = True/False` – Makes **Proxima b** a viable homeworld

### 🛰️ Gameplay Features

* `Wormholes = True/False` – Enables interstellar wormholes
* `KerbolWormhole = True/False` – Connects **Kerbol ↔ Alpha Centauri**
* `Anomalies = True/False` – Deep space secrets *(requires Blueshift)*
* `Exotics = True/False` – Enables rare, high-difficulty systems
* `SunAsteroids / ExtraSolarAsteroids = True/False` – Asteroid belts

### 📡 CommNet

* `InterstellarCommNet = True/False` – Adds long-range relay coverage

---

## 🧪 Known Issues

* **Legacy EVE is not supported**. Use **Volumetric EVE** only.
* **Maneuver Tool Bug** – KSP 1.12’s stock planner can cause scene/timewarp issues.

  → Use [KSP Community Fixes](https://github.com/KSPModdingLibs/KSPCommunityFixes)

  ![screenshot](https://raw.githubusercontent.com/KSPModdingLibs/KSPCommunityFixes/master/Screenshots/settings.gif)

* **Visual Tip** – Set *Texture Quality* to **Full** to avoid the 'dark planet' bug.

---

## 💬 Questions or Issues?

Join the [🌐 **KSS2 Discord**](https://discord.com/invite/8mKywDaujE) for support, bug reports, and previews.

---
