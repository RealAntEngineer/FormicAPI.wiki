# 🐜 Formic API

**Formic API** is a modular library providing tools for simulation, formatting, and structure management in Minecraft Forge mods.  
It’s organized into five main systems:

---

### 📊 [Math](./Math)
Core mathematical utilities for simulation and physical modeling:
- 1D & 2D tabulated functions for data interpolation  
- Numerical solvers and derivation helpers  

---

### 🧮 [Units & Formatting](./Units)
A unit-aware text formatting system:
- Customizable physical units (`Temperature`, `Pressure`, `RadiationFlux`, etc.)  
- Unified interface for consistent UI text generation

---

### 🏗️ [Multiblock](./Multiblock)
A flexible API for creating and managing block entites that are more than one block large:
- Controllers (`IMBController`, `MBController`, `MBKineticController`)  
- Shape and structure logic (`MBShape`, `MBStructureBlock`)  

---

### 🗂️ [Data Loaders](./DataLoaders)
Datapack-driven data integration and generation tools:
- `FloatMapDataLoader<T>` — a generic float-value map for any registry (blocks, fluids, biomes, etc.)  
- `TwoDTabulatedFunctionLoader` — loads tabulated 2D functions from datapacks  
- `TwoDTabulatedFunctionProvider` — generates 2D tables during data generation (datagen)

---

### 💧 [Water Models (EOS)](./EOS)
Physical modeling utilities for real gas and fluid behavior:
- State representation (`SpecificRealGazState`)  
- Cubic equations of state (`PengRobinsonEOS`, `VanDerWaalsEOS`, `WaterCubicEOS`)  
- Tools for pressure, enthalpy, and phase equilibrium calculations

---

🧱 *Formic API powers scientific, modular, and data-driven gameplay systems.*
