You can fix preexisting changes to biomes if they are still messed up:
* as in, things like grass, sky, light, mobs, colors, etc have been changed due to shifting biome ids (suddenly, where a plain used to be, mminecraft now considers it a desert --> the generation is still the same, grass everywhere, the color is now yellowish, and it never rains or snows).

**!!! This is PACK specific, currently, not world specific. !!!**

1. Part A: Recreate It
    1. Download a NEW instance of the _**initial**_ version _**you started on**_ of pack you are using.
        1. You DO NOT need to do this in your existing pack.
    1. [Download the Biome Id Fixer Mod from Curse.](https://www.curseforge.com/minecraft/mc-mods/biome-id-fixer)
    1. Start the pack, and if on a client, load a world.
    1. Close the game.
1. Part B: Update It
    1. Update the pack to the next version you loaded your world on.
    1. Repeat steps 2 and 3 in Part A.
    1. Repeat for ALL versions of the pack you loaded your world on.
3. Part C: Copy It
    1. Once on the last version of the pack your world was loaded on:
    1. In the ROOT/MAIN directory of your ModPack:
    1. Copy biomeidfixer(doNOTedit).json.
    1. Paste the above file into your CURRENT pack.