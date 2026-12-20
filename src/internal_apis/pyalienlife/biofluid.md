# Biofluid
*As of December 19th, 2026*<br>

Biofluid prototypes are added in data stage. All prototypes must already exist, this code just links them to biofluid scripts.

You can add a new biorobot like this:
```lua
py.mod_data.biofluid.biorobots["chorkok"] = { -- prototype name of the biorobot unit
    delivery_volume = 20000,                  -- fluid volume this biorobot can deliver
    poop_factor = 1.3                         -- guano produced per delivery
}
```

Food can be added like so:
```lua
py.mod_data.biofluid.foods["workers-food"] = 20 -- the item name [workers-food] and the number of deliveries per unit [20]
```

Connectable entities are added like so:
```lua
py.mod_data.biofluid.connectables["vessel"] = Biofluid.type.pipe              -- an entity used to create the biofluid network
py.mod_data.biofluid.connectables["bioport"] = Biofluid.type.roboport         -- an entity where biorobots are dispatched from
py.mod_data.biofluid.connectables["provider-tank"] = Biofluid.type.provider   -- an entity where fluids are provided to the network
py.mod_data.biofluid.connectables["requester-tank"] = Biofluid.type.requester -- an entity where fluids are requested from the network
```
