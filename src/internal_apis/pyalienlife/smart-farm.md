# Smart Farm
*As of December 19th, 2026*<br>

Smart farm prototypes are added in data stage. All prototypes must already exist, this code just links them to smart farm scripts.

Smart farm is the alienlife system that spawns resources when a smart farm entity launches a replicator module.

The index (`replicator-bioreserve` or `replicator-grod` in our example) is the replicator item launched from the smart farm rocket silo.

Each prototype has two properties, `resource` and `recipes`. `resource` is the resource tile spawned when the corresponding replicator is launched. `recipes` is a key/index table that connects recipe names to the resource yield per tile. Decimal values indicate a chance of resource per tile, i.e. 1.5 means one garunteed resource and 50% chance of an extra. Must be greater than zero. Recipes not listed here do nothing when this replicator is launched.

```lua
py.mod_data.smart_farm.crops["replicator-bioreserve"] = {
    resource = "ore-bioreserve",
    recipes = {
        ["bioreserve-super-1"] = 1,
        ["bioreserve-super-2"] = 2,
        ["bioreserve-super-3"] = 3,
        ["bioreserve-super-4"] = 4,
        ["bioreserve-super-5"] = 5,
        ["bioreserve-super-6"] = 6
    }
}
py.mod_data.smart_farm.crops["replicator-grod"] = {
    resource = "grod-flower",
    recipes = {
        ["grod-super-1"] = 1,
        ["grod-super-2"] = 2,
        ["grod-super-3"] = 3,
        ["grod-super-4"] = 4,
        ["grod-super-5"] = 5,
        ["grod-super-6"] = 6,
        ["grod-super-7"] = 7,
        ["grod-super-8"] = 8,
        ["grod-super-9"] = 9,
        ["grod-super-10"] = 10,
    }
}
```
