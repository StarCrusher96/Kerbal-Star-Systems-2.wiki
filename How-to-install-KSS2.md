# 📦 How to Install KSS2

Follow these steps to get **Kerbal Star Systems 2** up and running in your KSP install.

---

## 🖥️ System Requirements

* **KSP Version**: 1.12.x
* **RAM**: 16 GB minimum
* **GPU**: 1–2 GB VRAM recommended

---

## 📁 Step 1: Download KSS2

Remove any **older versions** of KSS2 or **Galaxies Unbound** before installing.

Install the following into your `GameData` folder:

* `KSS2_Core.2.0.zip`
* Your selected systems (e.g. `SystemAlphaCentauri`, `SystemLuhman16`, etc.)
* *(Optional)* `ContractPack.2.0.zip` for career contracts

Your KSS2 install should look like this:

```
GameData/
├── KSS2/
├── SystemAlphaCentauri/
├── SystemLuhman16/
├── ContractPacks/        ← optional
├── Kopernicus/
├── [dependencies...]
```

> ✅ Tip: KSS2 supports **Volumetric EVE** only. Legacy EVE is not compatible.

---

## 🔗 Step 2: Install Required Dependencies

Install **all** of the following:

* 🔗 [[Kopernicus](https://github.com/kopernicus/kopernicus/releases)](https://github.com/kopernicus/kopernicus/releases) *(v217 or newer)*
* 🌌 [[KopernicusExpansion-ER](https://github.com/VabienArt/KopernicusExpansion-Continueder/releases)](https://github.com/VabienArt/KopernicusExpansion-Continueder/releases) *(for wormholes and FX)*
* 🛠️ [[KSP Community Fixes](https://github.com/KSPModdingLibs/KSPCommunityFixes/releases)](https://github.com/KSPModdingLibs/KSPCommunityFixes/releases) *(patches core bugs)*
* 🧩 [[NiakoUtils](https://github.com/pkmniako/Kopernicus_VertexMitchellNetravaliHeightMap/releases)](https://github.com/pkmniako/Kopernicus_VertexMitchellNetravaliHeightMap/releases) *(already bundled)*
* 🌀 [[VertexHeightOblateAdvanced](https://github.com/jamespglaze/VertexHeightOblateAdvanced/releases)](https://github.com/jamespglaze/VertexHeightOblateAdvanced/releases) *(already bundled)*

---

## 🌅 Step 3: Visual Enhancements *(Optional but Recommended)*

> ⚠️ **Important:** Use **Volumetric EVE** only.
> Do **not** use **Legacy EVE** or **EVE Redux** — they are **incompatible** and will cause bugs.

### 🔱 Core Visual Mods *(Recommended)*

* ☁️ **[[Volumetric EVE](https://www.patreon.com/c/blackrack/posts)](https://www.patreon.com/c/blackrack/posts)** – Clouds, auroras, geysers *(paid mod)*
* 🌅 **[[Scatterer](https://github.com/LGhassen/Scatterer/releases)](https://github.com/LGhassen/Scatterer/releases)** – Atmospheres, ocean shaders
* 🪨 **[[Parallax Continued](https://github.com/Gameslinx/Parallax-Continued/releases/tag/1.0.1)](https://github.com/Gameslinx/Parallax-Continued/releases/tag/1.0.1)** – 3D terrain, tessellation *(strongly recommended)*

### ✨ Optional Enhancements

* 🌌 [[Singularity](https://github.com/LGhassen/Singularity)](https://github.com/LGhassen/Singularity) – Black hole & wormhole FX
* 🔥 [[Firefly](https://spacedock.info/mod/3813/Firefly)](https://spacedock.info/mod/3813/Firefly) – Realistic re-entry effects
* 🌠 [[INSTANTIATOR](https://github.com/TheWhiteGuardian/Unofficial_INSTANTIATOR)](https://github.com/TheWhiteGuardian/Unofficial_INSTANTIATOR) – Pulsar visuals
* 🔭 [[Distant Object Enhancement](https://github.com/net-lisias-ksp/DistantObject)](https://github.com/net-lisias-ksp/DistantObject) – Distant planet rendering *(optional if using Scatterer)*
* ✨ [[PlanetShine](https://forum.kerbalspaceprogram.com/topic/173138)](https://forum.kerbalspaceprogram.com/topic/173138) – Ambient lighting
* 💡 [[Deferred Rendering](https://github.com/LGhassen/Deferred/releases/tag/1.2.6.0)](https://github.com/LGhassen/Deferred/releases/tag/1.2.6.0) – Optional lighting/performance boost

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

* **Legacy EVE is not supported**
* **Maneuver Tool Bug** – Stock node planner can break scenes or timewarp
  → Use [[KSP Community Fixes](https://github.com/KSPModdingLibs/KSPCommunityFixes)](https://github.com/KSPModdingLibs/KSPCommunityFixes)

![settings](https://raw.githubusercontent.com/KSPModdingLibs/KSPCommunityFixes/master/Screenshots/settings.gif)

* **Dark Planets?**
  → Set **Texture Quality** to **Full** in graphics settings

---

## 💬 Questions or Issues?

Join the [🌐 **KSS2 Discord**](https://discord.com/invite/8mKywDaujE) for support, bug reports, and previews.

---
