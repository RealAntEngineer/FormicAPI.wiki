
# 🗂️ Data Loaders

**Data Loaders** in the Formic API allow mods to dynamically load numeric or tabulated data from datapacks at runtime.  
They are the foundation for defining physical or simulation parameters such as temperature, conduction, or material properties.

---

## 📁 Available Loaders

### 🔹 `FloatMapDataLoader<T>`
A generic data loader that associates `float` values with entries from any **Minecraft registry** — blocks, fluids, biomes, etc.

It supports both **direct entries** and **tag-based** definitions (using `#`).

Too use an instance of said loader you need to make a json file in data/<floatmap_namespace>/<registry_namespace>/<registry_path>/<floatmap_path>.json

#### 🧩 Example Implementation

```java
// Registering a FloatMapDataLoader for block mass
public static final FloatMapDataLoader<Block> BLOCK_MASS =
    new FloatMapDataLoader<>(MODID, "blocks/mass", Registries.BLOCK);
```
Then, register your loaders during the data reload event:

```java
forgeEventBus.addListener(onAddReloadListeners);

public static void onAddReloadListeners(AddReloadListenerEvent event) {
    event.addListener(BLOCK_MASS);
}
```
Once registered, values can be retrieved anywhere:
```java
float blockMass = BLOCK_MASS.getValue(blockState.getBlock(), 1000f);
```
This returns the mass defined in datapacks, or falls back to the default (1000f) if not found.

#### ✅ Example JSON
```json
{
  "replace": false,
  "values": {
    "#minecraft:stone_ore_replaceables": 295.15,
    "minecraft:lava": 4000.0,
    "minecraft:water": 293.15
  }
}
```
---

### 🔹 `TwoDTabulatedFunctionLoader`

Loads **2D tabulated functions** from datapacks, allowing interpolation of numerical models such as thermodynamic surfaces or simulation data.

Each dataset defines a function `f(x, y)` as a grid of precomputed samples.
At runtime, the loader performs bilinear interpolation to provide smooth results.

---

### 🔹 `TwoDTabulatedFunctionProvider`

Used during **data generation (datagen)** to export and structure function tables for use with `TwoDTabulatedFunctionLoader`.

This enables creating reusable simulation tables without manual JSON authoring.

---

## 🧠 Summary

| Loader                          | Purpose                               | Example Registry             | Use Case                              |
| ------------------------------- | ------------------------------------- | ---------------------------- | ------------------------------------- |
| `FloatMapDataLoader<T>`         | Maps floats to registry entries       | `Blocks`, `Fluids`, `Biomes` | Temperature, conductivity, resilience |
| `TwoDTabulatedFunctionLoader`   | Loads tabulated 2D data               | –                            | Thermodynamic or simulation surfaces  |
| `TwoDTabulatedFunctionProvider` | Generates tabulated 2D data (datagen) | –                            | Automatic dataset generation          |

---

🔗 **Related Pages:**

* [Math](./Math) — tabulated function logic and solvers
* [Formic API Home](./Home)

```
