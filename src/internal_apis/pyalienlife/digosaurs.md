# Digosaurs
*As of December 19th, 2026*<br>

Digosaurs are added in data stage. All prototypes must already exist, this code just links them to digosaurus scripts.

You can add a new digosaur like this:
```lua
py.mod_data.digosaurus.creatures["digosaurus"] = { -- prototype name of the digosaurus unit
    proxy = "digosaurus-mineable-proxy",             -- the entity the digosaurus targets when going to mine ore
    mining_bonus = 1                                 -- mining bonus of this digosaurus. not optional.
}
```

Food can be added like so:
```lua
py.mod_data.digosaurus.foods["dried-meat"] = 2 -- the item name [dried-meat] and the mining bonus [2]
```

Resource mining categories are added like so
```lua
py.mod_data.digosaurus.mining_categories["ore-nexelit"] = true -- the value can only be true, this is the convention for key indexed dictionaries
```

Dig sites are added like such:
```lua
py.mod_data.digosaurus.dig_sites["dino-dig-site"] = { -- name of the dig site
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
