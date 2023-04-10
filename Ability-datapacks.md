Since Everlasting Abilities version 2.x (Minecraft 1.19.2+), abilities can be added, removed, and modified via Minecraft datapacks.

This page assumes knowledge about [creating custom datapacks](https://minecraft.fandom.com/wiki/Tutorials/Creating_a_data_pack).

## Example

Below, you can find an example of the Absorption ability, which is based on the Minecraft Absorption mob effect:

```json
{
  "type": "everlastingabilities:effect",
  "target": "self",
  "name": "ability.everlastingabilities.absorption",
  "rarity": "rare",
  "max_level": 5,
  "xp_per_level": 75,
  "effect": "minecraft:absorption",
  "tick_modulus": 200,
  "amplifier_factor": 0.5,
  "level_based_duration": true,
  "duration_factor": 1
}
```

## Registry

In order to target add abilities, your new datapack must be created at `data/<datapack_namespace>/everlastingabilities/abilities/`.

All default abilities are created at `data/everlastingabilities/everlastingabilities/abilities/`, and can therefore be overridden at this location.

## Ability types

Different ability types are available in this mod (and other mods may add support for other types), which are identified by the `"type"` entry in JSON files.
The table below summarizes these types, and later sections in this wiki explain further details on them.

| Type | Description |
|------|-------------|
| `everlastingabilities:effect`| Abilities that add an [effect](https://minecraft.fandom.com/wiki/Effect) to the player or surrounding entities. |
| `everlastingabilities:special_bonemealer` | Special ability that adds a bonemealing effect. |
| `everlastingabilities:special_fertility` | Special ability that fertilizes surroundings. |
| `everlastingabilities:special_flight` | Special ability that enables flight-mode. |
| `everlastingabilities:special_magnetize` | Special ability that attracts items. |
| `everlastingabilities:special_power_stare` | Special ability that pushes away other mobs when shift-looking. |
| `everlastingabilities:special_step_assist` | Special ability that enables step-assist. |

### Common properties

TODO

### Effect type

TODO

### Special type

TODO

## Default abilities

TODO
