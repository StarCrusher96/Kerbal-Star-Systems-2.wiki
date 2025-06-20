
Follow these steps to get **KSS2** up and running in your Kerbal Space Program installation.

---

## 🖥️ System Requirements

* **KSP Version**: `1.12.x`
* **RAM**: 16 GB minimum
* **GPU**: 1–2 GB VRAM recommended

---

## 📁 Step 1: Download KSS2 Files

> 🧼 Before installing, delete any **old versions** of `KSS2` or `Galaxies Unbound` from your `GameData` folder.

Download the latest `.zip` files from the [[KSS2 GitHub](https://github.com/StarCrusher96/Kerbal-Star-Systems-2)](https://github.com/StarCrusher96/Kerbal-Star-Systems-2) or via the KSS2 Discord:

* `KSS2_Core.zip`
* One or more system packs (e.g. `SystemAlphaCentauri`, `SystemLuhman16`, etc.)
* *(Optional)* `ContractPack.zip` – Adds extra career-mode contracts

---

## 🗂️ Step 2: Install KSS2

Each `.zip` contains a `GameData` folder.

### To install:

1. Open each `.zip`
2. Drag the **contents** of the included `GameData` folder into your main `Kerbal Space Program/GameData` directory
3. Merge all files into **one single `KSS2` folder**

> ✅ Final result: only **one** folder named `KSS2` inside `GameData`
>
> ❌ Do **not** leave folders like `KSS2_Core`, `SystemAlphaCentauri`, etc., as separate entries.

**Example folder layout:**

![KSS2Folder](https://github.com/user-attachments/assets/14c91616-038d-4200-998f-61d7afcf2de6)

---

## 🔗 Step 3: Install Required Dependencies

Install **all** of the following mods:

* 🔗 [[Kopernicus](https://github.com/kopernicus/kopernicus/releases)](https://github.com/kopernicus/kopernicus/releases) – *(v217 or newer required)*
* 🌌 [[KopernicusExpansion-ER](https://github.com/VabienArt/KopernicusExpansion-Continueder/releases)](https://github.com/VabienArt/KopernicusExpansion-Continueder/releases) – For wormholes and effects
* 🛠️ [[KSP Community Fixes](https://github.com/KSPModdingLibs/KSPCommunityFixes/releases)](https://github.com/KSPModdingLibs/KSPCommunityFixes/releases) – Fixes core KSP bugs
* 🧩 `NiakoUtils` – Already bundled with KSS2
* 🌀 `VertexHeightOblateAdvanced` – Already bundled with KSS2

---

## 🌅 Step 4: Visual Enhancements *(Optional but Recommended)*

> ⚠️ **Use only Volumetric EVE**
> Do **not** install **Legacy EVE** or **EVE Redux** — they are incompatible and will break visuals.

### 🔱 Core Visual Mods

* ☁️ [[Volumetric EVE](https://www.patreon.com/c/blackrack/posts)](https://www.patreon.com/c/blackrack/posts) – Clouds, auroras, geysers *(paid mod)*
* 🌅 [[Scatterer](https://github.com/LGhassen/Scatterer/releases)](https://github.com/LGhassen/Scatterer/releases) – Atmosphere and ocean effects
* 🪨 [[Parallax Continued](https://github.com/Gameslinx/Parallax-Continued/releases/tag/1.0.1)](https://github.com/Gameslinx/Parallax-Continued/releases/tag/1.0.1) – High-detail terrain (strongly recommended)

### ✨ Optional Enhancements

* 🌌 [[Singularity](https://github.com/LGhassen/Singularity)](https://github.com/LGhassen/Singularity) – Black hole and wormhole visuals
* 🔥 [[Firefly](https://spacedock.info/mod/3813/Firefly)](https://spacedock.info/mod/3813/Firefly) – Re-entry effects
* 🌠 [[INSTANTIATOR](https://github.com/TheWhiteGuardian/Unofficial_INSTANTIATOR)](https://github.com/TheWhiteGuardian/Unofficial_INSTANTIATOR) – Pulsar and exotic effects
* 🔭 [[Distant Object Enhancement](https://github.com/net-lisias-ksp/DistantObject)](https://github.com/net-lisias-ksp/DistantObject) – Long-distance planet visibility *(optional)*
* ✨ [[PlanetShine](https://forum.kerbalspaceprogram.com/topic/173138)](https://forum.kerbalspaceprogram.com/topic/173138) – Surface glow from nearby objects
* 💡 [[Deferred Rendering](https://github.com/LGhassen/Deferred/releases/tag/1.2.6.0)](https://github.com/LGhassen/Deferred/releases/tag/1.2.6.0) – Optional lighting upgrade

---

## ⚙️ Step 5: Configure Your Experience

Open `KSS2Settings.cfg` located inside the `KSS2` folder to fine-tune your gameplay.

---

### 🔧 Core Gameplay Options

* `KerbolRevamp = True/False`
  Enable a revamped version of the stock Kerbol system
  ⚠️ *May break existing saves*

* `HomeSwitch = False/Alva`
  Choose your starting planet: default **Kerbin** or **Alva** in Nova Kirbani
  ⚠️ *Incompatible with other planet packs*

* `DistanceFactor = 1`
  Interstellar distance multiplier
  Options: `0.5`, `1` *(default)*, `10`, `100`

* `Rescale = 1`
  Rescale planets *(requires Sigma Dimensions)*
  Options: `1`, `2.5`, `10`

---

### 🌍 Expansion Settings

*(Require Alpha Centauri installed)*

* `PandorExpansion = True/False`
  Adds **Pandor**, a lush moon of Novin

* `HabitableProximaB = True/False`
  Makes **Proxima b** a playable starting world

---

### 🎨 Visual & Aesthetic Options

* `StarProperties = Stock/Realistic`
  Choose star size realism

* `DisableSkybox = True/False`
  Toggle KSS2’s custom skybox

* `FlareOverride = True/False`
  Replace all flares with KSS2’s visual style

* `StockIcons = True/False`
  Enable KSS2 custom map icons

---

### 🛰️ Space Features

* `Wormholes = True/False`
  Enables wormhole travel between systems

* `KerbolWormhole = True/False`
  Adds a wormhole between **Kerbol ↔ Alpha Centauri**

* `Anomalies = True/False` *(requires Blueshift)*
  Adds deep-space secrets

* `Exotics = True/False`
  Unlocks rare, exotic systems

---

### 📡 CommNet Support

* `InterstellarCommNet = True/False`
  Adds deep space relay stations

---

### ☄️ Asteroid Settings

* `SunAsteroids = True/False`
  Enables asteroid belts around **Kerbol**

* `ExtraSolarAsteroids = True/False`
  Enables asteroid belts in **KSS2 systems**

---

## 🧪 Known Issues

* ❌ **Legacy EVE is incompatible** – Do not install it
* ⚠️ **Maneuver Tool Bug** – Stock maneuver planner may break timewarp
  → Use [[KSP Community Fixes](https://github.com/KSPModdingLibs/KSPCommunityFixes)](https://github.com/KSPModdingLibs/KSPCommunityFixes)

![CommunityFixes](https://raw.githubusercontent.com/KSPModdingLibs/KSPCommunityFixes/master/Screenshots/settings.gif)

* 🌑 **Black Planet Bug** – Set *Texture Quality* to **Full** in graphics settings

---

## 💬 Need Help?

Join the [[KSS2 Discord](https://discord.com/invite/8mKywDaujE)](https://discord.com/invite/8mKywDaujE) for:

* 💡 Installation support
* 🐛 Bug reporting
* 🛠 Development previews

---

Let me know if you want this formatted for a GitHub Wiki or Discord channel post!