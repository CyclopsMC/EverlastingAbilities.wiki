In recent Minecraft version, it is possible to create custom recipes using [JSON recipe files](https://minecraft.fandom.com/wiki/Recipe).
These recipes can be added to your world by [creating a custom data pack](https://minecraft.fandom.com/wiki/Tutorials/Creating_a_data_pack).

If you want to use totems or bottles from this mod as input and/or output in any of these recipes,
that can be done by using the `"components"` entry within the recipe JSON files.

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
    "components": {
      "everlastingabilities:ability_store": {
        "everlastingabilities:effect/jump_boost": 5,
        "everlastingabilities:effect/speed": 2
      }
    }
  }
}
```

_`everlastingabilities:ability_totem` can be replaced with `everlastingabilities:ability_bottle` to represent the contents of an ability bottle._

## Defining data components in recipes

Since the abilities stored within totems and bottles are defined in the [data components format](https://minecraft.wiki/w/Data_component_format),
the `"components"` entry must be used within recipe JSON files to define the contents of totems and bottles.

The data component that must be defined is `"everlastingabilities:ability_store"`,
which can contain a map of ability names to their level.
This means that a bottle or totem can contain _zero or more_ abilities.

The general structure is the following:
```json
{
      "components": {
      "everlastingabilities:ability_store": {}
    }
}
```

Each map entry represents one ability that is contained in the totem or bottle.
For example, the following entry represents the jump boost ability of level 5:
```json
"everlastingabilities:effect/jump_boost": 5
```

You can find a list of all available abilities [here](https://github.com/CyclopsMC/EverlastingAbilities/wiki/Ability-datapacks#default-abilities).

