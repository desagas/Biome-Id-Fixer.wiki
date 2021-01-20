### Technically, you can edit this file, but it may have unintended consequences.

## Switching Biomes
Let's say you want all Ice Spike Biomes to Switch with Desert biomes. You can do this. BUT, currently generated biomes WILL NOT regenerate, they will simply ACT as the new biome. So, the Desert will now have snow, and the Ice Spikes biome will not have any.

    `"2": "minecraft:desert", "140": "minecraft:ice_spikes"`
becomes

    `"140": "minecraft:desert", "2": "minecraft:ice_spikes"`

As mentioned, this will change how currently generated biomes ACT, and it will change all future generation of id 2, to id 140, or, where the game wants a Desert, it will generate the Ice Spikes.

## Known Biomes
If you know what biomes switched, and you are 100% sure, you can go ahead and switch them, just be warned ...

# Warning
Leaving biomes without ids, or having duplicate ids or duplicate values may break the system. But, you can always make backups!