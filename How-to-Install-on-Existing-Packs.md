You can fix preexisting shifting of biomes, but only recommended for one version back, if this mod was not previously installed:
* ###### As in, things like grass, sky, light, mobs, colors, etc have been changed due to shifting biome ids (suddenly, where a plain used to be, mminecraft now considers it a desert --> the generation is still the same, grass everywhere, the color is now yellowish, and it never rains or snows).

**This is PACK specific, currently, not world specific. It will be world specific in the next update of the mod.**

1. Part A: Recreate It
    1. Download a _**new**_ instance of the _**last version**_ of the pack _**you played.**_
        * I played ATM6 last on 1.3.7)
    1. Download the Biome Id Fixer Mod from Curse. Install on both your old and current pack.
        * (Biome Id Fixer added to 1.3.7 and 1.3.8)
    1. Start the old version of the pack, and if on a client, load any world or server you play on.
        * (OPEN world on 1.3.7)
    1. Close the game.
        * (Close 1.3.7)
1. Part B: Copy It
    1. Once on the last version of the pack your world was loaded, not the current version):
    1. In the ROOT/MAIN directory of your ModPack:
    1. Copy biomeidfixer(doNOTedit).json.
    1. Paste the above file into the main directory of your current pack.
1.  Part C(omplete): Play It
    1. Literally, play your current pack.

###### While you could go back more versions than where you had this mod installed, new biome ids have likely already been written to new chunks, and things may become worse. So, lets say in the oldest version, id 231 was BYG Ebony Forest, without this mod installed, the next version changed 231 to Dunes, and still without it installed, 231 again changed to ATM Soul Sand Valley, etc etc etc ... this mod would map to the original ids, but not the subsequent ones, again, provided this mod was not installed.