# Lighting Utils

A small Forge 1.20.1 mod made to go with Colorful Lighting: vanilla's tinted glass gets a redstone `power` block state, so a resource pack can give powered and unpowered glass different light. Lighting Utils, Lively Lighting and Colorful Lighting are planned to merge into one mod.

**Requires:** Minecraft 1.20.1, Forge 47.3.10+, on the server **and** every client (see below). No other mod.

## Install

The jar in `mods` on both sides. There is no config.

## Features

### Redstone-aware tinted glass
Tinted glass has a `power` state (0 to 15) that follows the strongest redstone signal next to it, updated when a neighbour changes. The glass looks and behaves as before by itself; the state is there for resource packs. With Colorful Lighting, `filters.json` can give each power level its own light, for glass that blocks light until it is powered:

```json
{
    "minecraft:tinted_glass": {
        "default": "white;15",
        "states": { "power=15": "white;0" }
    }
}
```

### Both sides or neither
The extra block states shift the ids of every block state registered after tinted glass, so a client and a server must both have the mod, or neither. A strict network channel (`lightingutils:presence`) makes Forge refuse a login where only one side has it, with a mod-mismatch screen, and the server list marks such a server incompatible.

## Building

`./gradlew build` (Java 17, Forge 1.20.1); the jar lands in `build/libs`. The version history is `changelog.txt`.

## Licence

GPL-3.0 (`LICENSE.txt`, credits in `CREDITS.txt`).
