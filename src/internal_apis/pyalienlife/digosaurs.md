# Digosaurs
*As of December 19th, 2026*<br>

Digosaurs are added in data stage. All prototypes must already exist, this code just links them to digosaurus scripts.

The index of the creature is the unit prototype name. Each digosaurus unit has a proxy that it targets when going to mine ore, and a mining bonus for all mined ore. The mining bonus acts like a productivity bonus, and must be an integer.

```lua
py.mod_data.digosaurus.creatures["digosaurus"] = {
    proxy = "digosaurus-mineable-proxy",
    mining_bonus = 1
}
```

Food is also indexed by item prototype name. The value is an integer that corresponds to how many ore is collected per trip. This is not applied like mining productivity.

```lua
py.mod_data.digosaurus.foods["dried-meat"] = 2
```

The resource categories are used to determine what ores digosaurus can mine. This is a simple dictionary, with the index corresponding to the resource category prototype name.

```lua
py.mod_data.digosaurus.mining_categories["ore-nexelit"] = true
```

This dig site must exist. There is currently no support for custom dig sites. The only modifiable parts of this prototype are the mining radius, mining area offsets, and spawn point for digosaurs.

```lua
py.mod_data.digosaurus.dig_sites["dino-dig-site"] = {
    mining_range = 12.5, -- mining range (square radius)
    mining_range_offsets = { -- mining area, based on direction
        [defines.direction.north] = {x = 0, y = -16},
        [defines.direction.south] = {x = 0, y = 16},
        [defines.direction.east] = {x = 16, y = 0},
        [defines.direction.west] = {x = -16, y = 0}
    },
    spawn_point = { -- digosaurus spawn position, based on direction
        [defines.direction.north] = {x = 0, y = -2.5},
        [defines.direction.south] = {x = 0, y = 2.5},
        [defines.direction.east] = {x = 2.5, y = 0},
        [defines.direction.west] = {x = -2.5, y = 0}
    }
}
```
