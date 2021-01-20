You can fix preexisting changes to biomes if they are still messed up:
* as in, things like grass, sky, light, mobs, colors, etc have been changed due to shifting biome ids (suddenly, where a plain used to be, mminecraft now considers it a desert --> the generation is still the same, grass everywhere, the color is now yellowish, and it never rains or snows).

**!!! This is PACK specific, currently, not world specific. !!!**

1. Part A: Recreate It
    1. Download a NEW instance of the _**old**_ version of pack you were using before updating.
        1. You DO NOT need to do this in your existing pack.
    1. [Download the Biome Id Fixer Mod from Curse.](https://www.curseforge.com/minecraft/mc-mods/biome-id-fixer) for both your OLD and CURRENT pack.
    1. Start the OLF pack, and if on a client, load a world.
    1. Close the game.
1. Part B: Copy It
    1. Once on the last version of the pack your world was loaded on:
    1. In the ROOT/MAIN directory of your ModPack:
    1. Copy biomeidfixer(doNOTedit).json.
    1. Paste the above file into your CURRENT pack.

While you could go back more versions, new biome ids have likely already been written to new chunks, and things may become worse.