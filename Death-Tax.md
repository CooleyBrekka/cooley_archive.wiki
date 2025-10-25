## Features

On death, players will retain their items but lose a fraction of their stacks and durability.
This applies to items in shulker boxes.

By default, this fraction is 1/3.

## Interface

`function death_tax:interface/disable` - disables the datapack\
`function death_tax:interface/enable` - enables the datapack

`function death_tax:interface/vanish` - allows vanishing items to vanish (default)\
`function death_tax:interface/no_vanish` - prevents vanishing items from vanishing

`function death_tax:interface/stacks_and_gear` - taxes stack counts and gear durability (default)\
`function death_tax:interface/stacks_only` - taxes stack counts only\
`function death_tax:interface/gear_only` - taxes gear durability only

`function death_tax:interface/shulker_unsafe` - items inside held shulker boxes are taxed (default)\
`function death_tax:interface/shulker_safe` - items inside held shulker boxes are not taxed

`function death_tax:interface/whitelist` - ignores items in the whitelist json, taxes others (default)\
`function death_tax:interface/blacklist` - taxes items in the blacklist json, ignores others

`function death_tax:interface/set_fraction {n:x,d:y}` - sets the tax fraction to x/y.\
(`{n:0,d:1}` takes nothing, `{n:1,d:3}` takes a third rounded down, and `{n:1,d:1}` takes everything.)

`function death_tax:interface/defaults` - resets to default settings

## Customization

`data\death_tax\tags\item` contains an editable whitelist and blacklist, toggleable above.\
Sample syntax:
```
{
  "values": [
      "minecraft:torch",
      "#minecraft:planks"
  ]
}
```

It is also possible to override these lists per-item with custom data or an enchantment.\
Adding `tax_blacklist:1` to the custom data component of an item will cause it to always be taxed, and vice versa for `tax_whitelist:1`.\
Adding the `death_tax:tax_evasion` enchantment to an item will cause it to not be taxed.

## Override Priority
Effects listed higher are overridden by effects listed lower.

1. Blanket whitelist/blacklist (mutually exclusive)
2. Custom data whitelist
3. Custom data blacklist
4. Tax Evasion enchantment - `death_tax:tax_evasion`
5. Vanishing enchantment - `minecraft:vanishing_curse`

`death_tax/tags/item/sample_lists` contains a sample whitelist that ignores common resources in doomlite maps.

## Death Effects

`death_tax/function/death.mcfunction` may be modified to add various other on-death effects.