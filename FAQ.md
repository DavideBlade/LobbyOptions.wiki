# Upgrade to 1.13
###### How to upgrade from any version to 1.13
With the 1.13.x the names of the [materials](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html#enum.constant.summary) of the items have been changed and now also contain the data values :weary:.
<br /> As a result, if you have a server with 1.12.x or less, you must use the old materials and data values. If you have 1.13.x you have to use the new materials instead and data values will no longer be needed (will be considered only for tools and it will indicate their durability).

<br />

###### How work "legacy" word:
The old materials (which unfortunately will soon be removed from Spigot and for this reason **I do not recommend** them) have the prefix `LEGACY`. These materials are compatible with ALL versions supported by the plugin and require (also in 1.13) the data value.
> So if for the moment you don't want to do too much trouble to update to 1.13, just add to all the names of the materials you now have the string "LEGACY_".
<br /> Eg. `OBSIDIAN` will become `LEGACY_OBSIDIAN`.

<br />

###### Examples:
Item, Data 1.8+ | 1.13
------------ | -------------
LONG_GRASS, 2 | FERN
INK_SACK, 10 | LIME_DYE
INK_SACK, 5 | PURPLE_DYE
WOOL, 6 | PINK_WOOL
QUARTZ_BLOCK, 2 | QUARTZ_PILLAR
CARPET, 14 | RED_CARPET