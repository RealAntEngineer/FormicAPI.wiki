
# 🗂️ Data Loaders

**Data Loaders** in the Formic API allow mods to dynamically load numeric or tabulated data from datapacks at runtime.  
They are the foundation for defining physical or simulation parameters such as temperature, conduction, or material properties.

---

## 📁 Available Loaders

### 🔹 `FloatMapDataLoader<T>`
A generic data loader that associates `float` values with entries from any **Minecraft registry** — blocks, fluids, biomes, etc.

It supports both **direct entries** and **tag-based** definitions (using `#`).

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
````

#### 🧩 Example Implementation

```java
// Registering a FloatMapDataLoader for block temperatures
public static final FloatMapDataLoader<Block> BLOCK_TEMPERATURES =
    new FloatMapDataLoader<>(MODID, "blocks/temperatures", Registries.BLOCK);
```

Then, register your loaders during the data reload event:

```java
forgeEventBus.addListener(CROWNS::onAddReloadListeners);
DistExecutor.unsafeRunWhenOn(Dist.CLIENT, () -> () -> CROWNSClient.clientRegister(modEventBus));

public static void onAddReloadListeners(AddReloadListenerEvent event) {
    event.addListener(CROWNS.BLOCK_TEMPERATURES);
    event.addListener(CROWNS.BLOCK_RESILIENCE);
    event.addListener(CROWNS.BLOCK_CONDUCTION);

    event.addListener(CROWNS.FLUID_TEMPERATURES);
    event.addListener(CROWNS.FLUID_RESILIENCE);
    event.addListener(CROWNS.FLUID_CONDUCTION);

    event.addListener(CROWNS.BIOME_TEMPERATURES);
}
```

Once registered, values can be safely retrieved anywhere:

```java
float defaultT = CROWNS.BIOME_TEMPERATURES.getValue(biome.value(), 300f);
```

This will return the temperature defined in datapacks, or fall back to the default (`300f`) if no entry exists.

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
