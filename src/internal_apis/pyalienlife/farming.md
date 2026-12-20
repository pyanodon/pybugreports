# Farming
*As of December 19th, 2026*<br>

Farming prototypes are added in data stage. All prototypes must already exist, this code just links them to farming scripts.

Farming is the alienlife system that adds alerts to buildings without modules. It does not affect gameplay.

The index (`rc` or `fwf` in our example) is the entity name *without* `-mk01` or `-turd` suffixes, this makes setup and analysis much easier. (this may change in the future)

Each prototype has two properties, `default_module` and `domain`. Default module determines the locale, domain determines the icon. A backup locale is used if default module is not provided.

Domain can be `"plant"`, `"animal"`, or `"fungi"`.

```lua
py.mod_data.farm_buildings["rc"] = {default_module = nil, domain = "animal"}
py.mod_data.farm_buildings["fwf"] = {default_module = "tree-mk01", domain = "plant"}
```
