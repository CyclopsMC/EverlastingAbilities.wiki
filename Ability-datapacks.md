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

TODO

### Common properties

TODO

### Effect type

TODO

### Special type

TODO

## Default abilities

TODO
