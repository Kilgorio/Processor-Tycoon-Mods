# Processor Tycoon — Mod Pack v0.1.17 & Tutorial

A collection of **15 BepInEx 5 mods** for **Processor Tycoon** expanding hardware design, ISA evolution, fab tech, integrated graphics, escalating randomization, quality-of-life, performance, desktop customization, and menu appearance.

---

## Included Mods (15)

| Mod | Requires | What It Does |
| --- | --- | --- |
| **PTModdingAPI** | — | Core shared API (custom hardware menus, unified research tabs, owner-scoped hooks, save/load persistence, Inspector Mod Stats, JSON custom tech loader). **Required** by `DynamicISA`, `PTCoolerDesigner`, `PTMotherboardDesigner`, `PTFabTech`, `PTSmallChipletSocket`, `PTDieDesigner`, `PTiGPUDesigner`, and `PTMenuCustomizer`. |
| **PTModMenu** | — | In-game Mod Manager & live config editor (`F10` or Pause/Main Menu `Mods` button). Toggle mods on/off and tweak settings cleanly with automatic PTModdingAPI owner sync. |
| **DynamicISA** | `PTModdingAPI` | Design & evolve custom Instruction Set Architectures (ISAs), research the **ISA Tree** in the shared top research bar, manage licensing/royalties, and run a dynamic per-market ISA preference simulation. |
| **PTCoolerDesigner** | `PTModdingAPI` | Design custom CPU coolers, research the **Cooling** tech tree, attach coolers to PGA/LGA CPUs in CPU Creation, with AI budget-gated cooler parity and saved per-CPU Inspector stats. |
| **PTMotherboardDesigner** | `PTModdingAPI` | Design custom Reference Platforms / Motherboards (memory channels, VRM phases, chipsets), research the **Platform** tech tree, pair them with PGA/LGA CPUs, with AI parity and saved Inspector stats. |
| **PTFabTech** | `PTModdingAPI` | Adds the **Fab Tech** research tree (lithography, cleanroom, wafer throughput, multi-die packaging, node yield upgrades) and reports manufacturer Fab Tech stats in Inspector Mod Stats. |
| **PTSmallChipletSocket** | `PTModdingAPI` | Independent **Small Chiplet** toggle beside **Server** in Socket Creation for eligible 2015+ PGA/LGA sockets; quarters min and max die limits, persists across socket refinement, and supports live enable/disable. |
| **PTDieDesigner** | `PTModdingAPI` | 4-stage Automation-style CPU Creation workflow (`1. CPU Specs`, `2. Die Floorplan`, `3. Engineering Tuning`, `4. Package & IHS`) with 8-handle block resizing, `Apply Limits`, TIM/interconnect/decoupling options, fast AI floorplan cache, and saved per-CPU Inspector stats. |
| **PTiGPUDesigner** | `PTModdingAPI` (`PTDieDesigner` integration supported) | Post-2009 **iGPU** research tree, 2-stage iGPU designer with floorplan balance, hard-macro integration on `PTDieDesigner` CPU floorplans, real CPU die area/power/temp/yield/BOM effects, two-way player/AI IP royalties, native Laptop contracts, Mobile/Desktop ratings, and Inspector Mod Stats. |
| **PTCopyCPU** | — | Optional legacy utility for copying competitor CPUs into CPU Creation. **Disabled by default** because the base game now includes native CPU design copying. |
| **PTQuickRetire** | — | Adds a red **`X`** 1-click retire button next to the pencil icon on Production and Side Window CPU cards (with an amber **`!`** 2-click confirmation guard if retiring triggers contract fines). |
| **PTOptimizer** | — | Preserves fractional tick accumulation (`FixTickAccumulator`) so low tick ms never slows game time, caches `DataFinder` lookups, indexes contract sales, and staggers AI search evenly without market stagnation. Includes optional FPS & Tick ms HUD. |
| **PTLiquidWallpaper** | — | Interactive Navier-Stokes fluid simulation live wallpaper on the in-game PC desktop (color presets, rainbow mode, and automatic 0% CPU idle sleep). |
| **PTMenuCustomizer** | `PTModdingAPI` | Adds diagonal corner drag-to-resize handles to supported menus (with optional text scaling and main-menu opt-in) and lifecycle-driven panel/accent recoloring without text flicker. |
| **PTRandomizer** | `PTModdingAPI` | Escalating **Paranoia Randomizer**: Game Setup toggles for start-only Stages 1–5 (procedural Company Names, AI Behaviors, Tech Tree, Market/Contracts, CPU Stats) plus a live toggleable **Stage 6 Active Randomizer** with Slow/Med/Fast/Chaos intervals and an in-game HUD controller. |

---

## Part 1: How to Install (Players)

### Prerequisites
1. **Processor Tycoon** installed.
2. **BepInEx 5.x (x64)** installed in your Processor Tycoon folder:
   - Download **BepInEx 5.4.x (win_x64)** from [github.com/BepInEx/BepInEx/releases](https://github.com/BepInEx/BepInEx/releases).
   - Extract BepInEx into your game root folder (the folder containing `Processor Tycoon Beta.exe` and `UnityPlayer.dll`).
   - Launch the game once and close it so BepInEx generates `BepInEx/plugins` and `BepInEx/config`.

### Installing the Mod Pack (`ProcessorTycoon_ModPack_v0.1.17_Mods`)
1. Open the **`ProcessorTycoon_ModPack_v0.1.17_Mods`** folder.
2. Copy its **`BepInEx`** folder directly into your **Processor Tycoon** root folder (merge folders when prompted).
3. Launch the game!

### Linux / macOS Notes
The base game builds on itch.io must be Unity **Mono** builds (BepInEx 5 does not support IL2CPP). On macOS/Linux, install the matching BepInEx 5 package, make `run_bepinex.sh` executable (`chmod +x run_bepinex.sh`), launch once to generate folders, then copy the 15 plugin folders into `BepInEx/plugins/`.

> **Picking individual mods:** You can delete any mod subfolder under `BepInEx/plugins/` that you don't want. Keep **`PTModdingAPI`** for any dependent mods.

---

## Part 2: How to Use Each Mod In-Game

### 1. In-Game Mod Menu (`PTModMenu`)
- Open the **Mod Menu** from Main Menu / Pause Menu **`Mods`** button or press **`F10`**.
- Toggle mods on/off cleanly and tune settings live without restarting.

### 2. Research Trees (`DynamicISA`, `PTCoolerDesigner`, `PTFabTech`, `PTiGPUDesigner`, `PTMotherboardDesigner`)
- Open **Research** on the in-game desktop.
- Along the top tab bar next to **CPU Tech**, you'll see **ISA Tree**, **Cooling**, **Fab Tech**, **iGPU**, and **Platform**.
- Drag anywhere to pan in 2D, use the mouse wheel to zoom (`0.55x–1.50x`), use **`Hide`** / **`Show Research`** on the floating active research card, and adjust the linear **1%–100%** funding slider (expanding up to **500%** with **Innovation Effort** enabled).
- In **Inspector**, click **Mod Stats** to inspect saved per-CPU contributions from `DynamicISA`, `PTDieDesigner`, `PTiGPUDesigner`, `PTCoolerDesigner`, `PTMotherboardDesigner`, and `PTFabTech` alongside a closest-match peer comparison.

### 3. CPU Creation (`PTDieDesigner`, `PTiGPUDesigner`, `PTSmallChipletSocket`)
- **CPU Creation** flows through 4 steps on the bottom Automation chevron bar:
  1. **1. CPU Specs** — Choose package, architecture, node, cores, clock, cache, plus bottom-bar **Cooler** and **Platform** selectors (on PGA/LGA).
  2. **2. Die Floorplan** — Place and resize Core, L2, L3, IMC, I/O, and iGPU blocks; click **iGPU / IP** to open the iGPU designer/catalog or click **Apply Limits** to auto-fit constraints.
  3. **3. Engineering Tuning** — Tune pipeline width, branch prediction, V/F offset, cache priority, fabric topology, TIM, interconnect, and decoupling caps while checking the V/F & Thermal Dyno.
  4. **4. Package & IHS** — Select IHS material (`Copper`, `Vapor`, `Indium TIM`, `Liquid Metal TIM` unlock via **Cooling** tech; interconnects & 12–16L substrates via **Fab Tech**; `SP-CAP` & `Si-Caps` via **Platform** tech; Desktop Direct-Die trades +0.07 eff and +0.5 C safe temp for +75% relative failure risk and +$9 BOM), PCB tint, laser etchings, and click **Develop CPU**.
- **Socket Creation:** Check **Small Chiplet** next to **Server** on new 2015+ PGA/LGA sockets to quarter min and max die limits.

### 4. Paranoia Randomizer (`PTRandomizer`)
- On **Game Setup**, use the docked **Paranoia Randomizer** panel beside the setup window to toggle **Stages 1–5** independently (applied once at game start) and **Stage 6: Active Randomizer** + shift speed (**Slow 90d / Medium 30d / Fast 14d / Chaos 7d**).
- While playing, click the top-right **`RND: ON / RND: PAUSED`** pill to pause/resume Stage 6 live shifts, switch shift speeds, trigger an immediate shift, or reset active shift modifiers cleanly.

### 5. Building from Source (`ProcessorTycoon_ModPack_v0.1.17_Source`)
1. Copy `ModsSrc/` from **`ProcessorTycoon_ModPack_v0.1.17_Source`**.
2. Replace `E:\Games\Processor Tycoon` in `.csproj` files if your game is installed elsewhere.
3. Build `PTModdingAPI` first, then `PTSmallChipletSocket`, `PTDieDesigner`, `DynamicISA`, `PTCoolerDesigner`, `PTMotherboardDesigner`, `PTFabTech`, `PTCopyCPU`, `PTLiquidWallpaper`, `PTQuickRetire`, `PTOptimizer`, `PTiGPUDesigner`, `PTMenuCustomizer`, `PTModMenu`, and `PTRandomizer`.
   Each project outputs directly to `BepInEx\plugins\<ModName>\`.

---

## Troubleshooting
- **Mods not loading?** Check that `BepInEx\LogOutput.log` is created when launching the game. If not, install BepInEx 5 (x64) in the same folder as `Processor Tycoon Beta.exe`.
- **Resetting a mod's config:** Delete its `.cfg` file inside `BepInEx\config\` and relaunch.
- **Custom JSON Techs:** See `BepInEx\plugins\PTModdingAPI\CustomTech\EXAMPLE_CustomPlatformTech.json.txt`.
