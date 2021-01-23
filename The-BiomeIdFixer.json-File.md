###### Technically, you can edit this file, but it may have unintended consequences.

## Switching Biomes
Let's say you want all previously generated Ice Spike Biomes to Switch with Desert biomes. You can do this. BUT, biomes WILL NOT regenerate, they will simply ACT as the new biome. So, the Desert will now have snow, and snow bunnies, and the Ice Spikes biome will not have any new snow, and will now have desert bunnies.

    `"2": "minecraft:desert", "140": "minecraft:ice_spikes"`
becomes

    `"140": "minecraft:desert", "2": "minecraft:ice_spikes"`

###### As mentioned, this will change how currently generated biomes ACT, and it will change all future generation of id 2, to id 140, which will not affect the game, as 140 will not be considered desert, and will generate in the logical heat map that the game loosely applies, and, minecraft will continue with the same biome, with its new id.

## Known Biomes
If you know what biomes switched, exactly what biomes switched, and you are 100% sure, you can go ahead and switch them, just be warned ...

# Warning
* ###### Leaving biomes without ids, or having duplicate ids or duplicate values may break the system. But, you can always make backups!
* ###### You will have to build a puzzle of biome ids, as it is very unlike that only two switched places. It is more likely that 2 changed to 140, and 140 changed to 186, and 186 changed to 195, and 195 changed to ....