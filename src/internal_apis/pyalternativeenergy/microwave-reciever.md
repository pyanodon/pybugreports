# Microwave reciever
*As of December 19th, 2026*<br>

Microwave reciever settings are updated in data stage.

Microwave reciever is the alternativeenergy system that sends power to reciever entities on the ground per satellite launched into orbit.

The microwave reciever system has two properties, `max_satellites_per_reciever` and `production_per_satellite`.

`max_satellites_per_reciever` determines how many satellites a single reciever can support. There is no script support for this changing mid-game.

`production_per_satellite` determines the power production per satellite launched into orbit. It must be an energy value. There is no script support for this changing mid-game.

```lua
py.mod_data.microwave_reciever = {
    max_satellites_per_reciever = 15,
    production_per_satellite = "800kW"
}
```
