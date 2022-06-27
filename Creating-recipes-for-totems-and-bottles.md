In recent Minecraft version, it is possible to create custom recipes using [JSON recipe files](https://minecraft.fandom.com/wiki/Recipe).
These recipes can be added to your world by [creating a custom data pack](https://minecraft.fandom.com/wiki/Tutorials/Creating_a_data_pack).

If you want to use totems or bottles from this mod as input and/or output in any of these recipes,
that can be done by using the `"nbt"` entry within the recipe JSON files.

For example, the JSON recipe below adds a recipe that converts three white dye items into an ability totem containing the jump boost ability of level 5 and the speed ability of level 2:
```json
{
  "type": "minecraft:crafting_shaped",
  "pattern": [
    "DDD"
  ],
  "key": {
    "D": {
      "tag": "forge:dyes/white"
    }
  },
  "result": {
    "item": "everlastingabilities:ability_totem",
    "nbt": {
      "everlastingabilities:abilityStoreStack": [
        {
          "name": "everlastingabilities:jump_boost",
          "level": 5
        },
        {
          "name": "everlastingabilities:speed",
          "level": 2
        }
      ]
    }
  }
}
```

_`everlastingabilities:ability_totem` can be replaced with `everlastingabilities:ability_bottle` to represent the contents of an ability bottle._

## Defining NBT data in recipes

Since the abilities stored within totems and bottles are defined in the [NBT format](https://minecraft.fandom.com/wiki/NBT_format),
the `"nbt"` entry must be used within recipe JSON files to define the contents of totems and bottles.

The NBT entry that must be defined is `"everlastingabilities:abilityStoreStack"`,
which can contain an array of abilities.
This means that a bottle or totem can contain _zero or more_ abilities.

The general structure is the following:
```json
{
      "nbt": {
      "everlastingabilities:abilityStoreStack": []
    }
}
```

Each array entry represents one ability that is contained in the totem or bottle.
For example, the following entry represents the jump boost ability of level 5:
```json
{
  "name": "everlastingabilities:jump_boost",
  "level": 5
}
```

Below, you can find a list of all available abilities:
```
everlastingabilities:absorbtion
everlastingabilities:blindness
everlastingabilities:bonemealer
everlastingabilities:fertility
everlastingabilities:fire_resistance
everlastingabilities:flight
everlastingabilities:glowing
everlastingabilities:haste
everlastingabilities:hunger
everlastingabilities:invisibility
everlastingabilities:jump_boost
everlastingabilities:levitation
everlastingabilities:luck
everlastingabilities:magnetize
everlastingabilities:mining_fatigue
everlastingabilities:night_vision
everlastingabilities:poison
everlastingabilities:power_stare
everlastingabilities:regeneration
everlastingabilities:resistance
everlastingabilities:saturation
everlastingabilities:slowness
everlastingabilities:speed
everlastingabilities:step_assist
everlastingabilities:strength
everlastingabilities:unluck
everlastingabilities:water_breathing
everlastingabilities:weakness
everlastingabilities:wither
```
