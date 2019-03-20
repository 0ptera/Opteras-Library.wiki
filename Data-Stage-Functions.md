
## data/utilities
### copy_prototype
copies prototypes and assigns new name and minable

Parameters:
- prototype -> LuaPrototype
- new_name -> string

Returns:
- copied prototype -> LuaPrototype
### create_icons
adds new icon layers to a prototype icon or icons

Parameters: prototype, new_layers = { { icon, icon_size, tint (optional) } }
- prototype -> LuaPrototype
- new_layers -> array of icon_layer { icon, icon_size, tint (optional) }

Returns:
- created layered icons  -> array of icon_layer { icon, icon_size, tint (optional) }
- nil on error
### multiply_energy_value
multiplies energy string, e.g. '12kW' with factor

Parameters:
- energy -> string
- multiplicator -> double

Returns:
- energy -> string