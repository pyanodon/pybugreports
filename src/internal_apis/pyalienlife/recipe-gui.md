# Recipe GUI
*As of December 19th, 2026*<br>

Recipe GUI setup is done in the data stage.

Recipe GUI is the alienlife system that replaces the normal recipe selection window with a custom one, as seen on the reproductive complex, slaughterhouse, and smart farm. These UIs do not support parameters or quality.

The recipe GUI system has three subsets, `subgroups`, `machines`, and `alt_icons`.

`machines` is a dictionary to specify which prototypes support the custom UI system. The entity name must match exactly.

```lua
py.mod_data.recipe_gui.machines["slaughterhouse-mk01"] = true
py.mod_data.recipe_gui.machines["slaughterhouse-mk02"] = true
py.mod_data.recipe_gui.machines["rc-mk02"] = true
```

`subgroups` is a dictionary used to define how recipes are categorized in the custom UI. The recipe name **OR** recipe subgroup name must match for it to apply under that subgroup. The recipe subgroup name is checked for matches before the recipe name is checked. If a recipe does not match any subgroups for a given machine, it will not show up.

`subgroups` is also used to set the icon for a category in the main screen. If an item, fluid, or recipe matches that exact string then it will be used for that category (in that order). If none are found, `alt_icons` must be used.

The slaughterhouse and recipe complex commonly uses the subgroup name, while the smart farm uses the recipe name.

```lua
py.mod_data.recipe_gui.subgroups["dingrits"] = true
py.mod_data.recipe_gui.subgroups["xeno"] = true
py.mod_data.recipe_gui.subgroups["grod-super"] = true
py.mod_data.recipe_gui.subgroups["yotoi-fruit-super"] = true
```

`alt_icons` is used to set the icon for a category when the subgroup string does not match an existing item, fluid, or recipe. It can also be used if the icon that would normally be used is undesired.

The smart farm recipe GUI makes common use of this since the recipe names do not correlate to a specific item, fluid, or recipe icon.

```lua
py.mod_data.recipe_gui.alt_icons["zipir"] = "zipir1" -- zipir1 is the actual item name (weird, i know)
py.mod_data.recipe_gui.alt_icons["grod-super"] = "grod"
py.mod_data.recipe_gui.alt_icons["yotoi-fruit-super"] = "yotoi-fruit"
```
