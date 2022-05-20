As of Purpeille 2.2.0, Warpath components are fully data-driven, with even more customization features than previous versions had to offer. This page will walk you through creating custom Warpaths for your mod or data-pack.

## Recipe Setup

The tags that control which items can be used for Warpath recipes are as follows:
- `purpeille:warpath_base`, which lists the engravable items
- `purpeille:revelation_catalyst`, which lists the items allowed to apply a Revelation
- `purpeille:aspect_catalyst` - same as the previous, but for Aspects

You will need to extend each of these tags with the corresponding items for your Warpath to fully function. See [this page](https://minecraft.fandom.com/wiki/Tutorials/Creating_a_data_pack#Tags) for further explanation.

## Component Files

Component files can be under any namespace. The parent directory is `warpath`, and the component directories are `revelations` and `aspects` - e.g., `(namespace)/warpath/revelations` for Revelation files.

### Base Component

A base component uses the following format. This applies to both Revelations and Aspects, but Aspects follow this exact format whereas Revelations extend it.

#### `tone`

A string representing the component's tone. Valid options are `strength`, `tension`, and `release`. This controls how components interact with each other for modifier bonuses, but can be changed with Synergy overrides.

#### `color`

Can be either:
- An integer representing a packed RGB code. The formula for this is `(r << 16) + (g << 8) + b`, where `<<` is a bit-shift-left operation. For example, an RGB code of `123, 45, 200` would pack into `8072648`.
- A string representing a color, specifically a member of the `Formatting` enum; you can find a list [here](https://www.digminecraft.com/lists/color_list_pc.php).

#### `catalyst`

An `Ingredient` object, such as in recipe files, that specifies the valid catalyst for this component.

#### `index`

An integer representing the slot of the component used in recipe creation. Should be 0-2 (as tones control the row placement). For Aspects, this index is reversed along with its tone; for example, where an index of `0` for a Revelation would be on the left, for an Aspect it would be on the right. Optional if `ignore_slot` is `true`.

#### `modifier`

A decimal representing a certain modifier for each component. For Revelations, this is the base attribute modifier value. For Aspects, this is the base multiplier used when interacting with a Revelation, without any Synergy modifications.

#### `ignore_slot`

A boolean representing whether to ignore any slot index check against the component catalyst; i.e., this component will activate when the catalyst is placed in any slot. Useful for when you only want a few Warpaths.

#### `whitelist`

A list of IDs that controls which components are able to interact with this component. This is optional - if left off entirely, all components will be whitelisted. The IDs are not sanitized, so any ID can be listed, but it will only function for the opposite component type.

#### Example

```json
{
  "tone": "tension",
  "color": "gray",
  "catalyst": {
    "item": "minecraft:gunpowder"
  },
  "index": 2,
  "modifier": 1.5,
  "whitelist": [
    "purpeille:spirit"
  ]
}
```

### Revelations

Revelations extend the base component with the following format:

#### `attribute`

A string representing the namespaced entity attribute to apply on the Warpath base. See [this page](https://minecraft.fandom.com/wiki/Attribute) for a list of Vanilla attributes. 

Purpeille provides four new attributes:
- Mining Experience (`purpeille:generic.mining_experience`)
- Potion Resistance (`purpeille:generic.potion_resistance`)
- Jump Boost (`purpeille:generic.jump_boost`)
- Water Speed (`purpeille:generic.water_speed`)

**For modders**: if you want to add custom attributes, [check out this example mod](https://github.com/acikek/attribute_example)!

#### `affinity`

An `Ingredient` object that specifies an item matcher to apply a bonus modifier to if used alongside this Revelation in a Warpath.

#### `synergy`

An object of Aspect IDs to Synergy strings that controls synergy overrides between components. This is the only way two components can have identical synergy, as the system no longer checks by relative index.

#### `multiply`

Whether to use the `MULTIPLY_AFTER` attribute operation for the modifier instead of `ADDITION`.

#### `force_int`

Whether to cast the final modifier value to an integer instead of keeping it as a decimal. Useful for attributes where decimal values don't make sense. If used on a decimal below `1.0`, no modifier will be applied (as the value will be `0`). Should only be used on modifiers with the `ADDITION` operation.

#### Example

```json
{
  "tone": "release",
  "color": "aqua",
  "catalyst": {
    "item": "minecraft:diamond"
  },
  "modifier": 0.5,
  "ignore_slot": true,
  "attribute": "purpeille:generic.jump_boost",
  "affinity": {
    "item": "minecraft:iron_shovel"
  },
  "synergy": {
    "purpeille:limitless": "opposition"
  },
  "multiply": false,
  "force_int": true
}
```

## Language Additions

When adding custom components, you will also need to add language entries for each one. The key format is as follows:
```
<type>.<namespace>.<name>
```
Purpeille's "Pace" revelation would be `revelation.purpeille.pace`.

Additionally, if your custom revelation has identical synergy with an Aspect, you should add a rite entry. The key is the same as the revelation but with the type being `rite` - for example, `rite.purpeille.pace`.