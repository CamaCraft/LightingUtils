# Lighting Utils

A small Forge mod for Minecraft 1.20.1 that lets tinted glass react to redstone. It is made to go with [Colorful Lighting](https://github.com/Camawama/colorful-lighting-sodium).

## Features

- Tinted glass has a new block state, `power`, from 0 to 15. It follows the strongest redstone signal next to the glass.
- With [Colorful Lighting](https://github.com/Camawama/colorful-lighting-sodium), the glass lets more light through the stronger the signal: none without a signal, all of it at 15.
- Without Colorful Lighting, tinted glass looks and works as usual.

A resource pack can change this in `assets/<namespace>/light/filters.json`, for example to glass that is either shut or open:

```json
{
    "minecraft:tinted_glass": {
        "default": "white;15",
        "states": { "power=15": "white;0" }
    }
}
```

## Installation

Lighting Utils needs Forge 47.3.10 or later. Put the jar in the `mods` folder of the server and of every client. A player who doesn't have it can't join a server that does, and the other way around.

## Building

You need Java 17. Run `./gradlew build`. The jar is in `build/libs`.

## License

GPL-3.0, see [LICENSE.txt](LICENSE.txt).
