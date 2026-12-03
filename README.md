### [Now supporting Retro Achievements!](<https://retroachievements.org/game/31551>). Big thank you to Gudra.

### [F.A.Q](Guide/faq.md)

This fork of Ceris White's Joker 2 Professional repository includes a completed translation and localisation by the English Translation Project team.

<img src="./Database/credits.png" width="700">

[Patcher Program](https://github.com/Saneezore/DQMJ2Pro_Translation/releases) with friendly user interface for patching your legally obtained rom. Select your rom, check which patch options you want, then run the program.<br>
<img src="./Database/GUI_Patcher/gui.png" width="300"><br>
Additionally, a [web-based patcher](https://saneezore.github.io/DQMJ2P_MistPatcher/) has been provided by Ceris White. **<< Recommended for Android/iOS users**

Database of Monster [Synthesis](https://saneezore.github.io/DQMJ2Pro_Translation/Database/synthesis_database.html) Recipes.<br>
(New custom Synthesis Recipes are at the bottom of the list)<br>
Database of Monster [Stats and Traits](https://github.com/Saneezore/DQMJ2Pro_Translation/blob/master/Database/monster_database.csv).<br>
Database of Monster [Resistances](https://github.com/Saneezore/DQMJ2Pro_Translation/blob/master/Database/monster_resistance_database.csv). <br>

Our **emulator of choice** for this translation patch is [melonDS](https://github.com/melonDS-emu/melonDS/releases).<br>
Stock R4 firmware may or may not play well with the patch, depending on your particular card. [Read this](Guide/playing_on_r4.md) for how to update your R4 to be compatible.


### Features
- In-game menus, story dialogue, and post-game dialogue have been translated/localised from its original Japanese to English.
- New synthesis recipes have been added to the game for monsters that exist in the game files, but were either wi-fi exclusive monsters or otherwise not obtainable in gameplay.
- A user interface program has been created for a seamless patching process.
- Anti-Piracy patching has been implemented in the patch, allowing users to play on original hardware.
- Optional QOL and gameplay changes have be provided.
- Game databases have been provided for synthesis, traits, skills and resistances.
- Game randomiser, with rank/family/size filtering, XP randomisation, and challenge options.
- [Retro Achivements](<https://retroachievements.org/game/31551>)

<details>
<summary><h3>Known Issues</h3></summary>

- Some in-game graphics with Japanese text remain. Unlike plain text, which is trivial to replace with English, graphics are a far more a complex asset which we do not have a solution to currently.
- The randomiser is naturally going to introduce game instability.
- For example, what was previously fighting three slimes for a total of three enemy slots may become three of a 3-slot monster for a total of nine enemy monster slots. This will probably crash the game. For a more stable randomiser run, consider filtering out 3-slot monsters when you configure your randomiser. Or simply flee if it is an optional battle.
- With `Randomise synthesis recipes`, ??? family results are sometimes not able to be synthesised, and will sometimes crash the game when viewed. If you see synthesis results with no name displayed, avoid selecting or viewing that option to avoid crashing.
- When naming a scouted monster, if the monsters original name is longer than 13 characters (e.g. Liquid Metal King Slime = 23 characters), the bottom screen's keyboard will experience a visual bug when you attempt to revert the nickname to the default. Since this is just a visual bug, you are able to continue naming your mon without issue.

</details>

### Credits
**Technical Development:**
- Ceris White: Creation of the python toolkit used for ROM modification and English text injection.
- Saneezore: Creation of the Patcher graphic user interface.
- Mow: Implementation of the overlay 4 anti-piracy patch.
- WireOn: Whose work on their [DQMJ2 randomiser](https://github.com/Wire0n-misc/dqmj2-randomizer) was adapted for this project.
- Gudra: Creation of the [Retro Achievements set](<https://retroachievements.org/game/31551>)<br>

**Translation and Localisation:**
- Ceris White, Ilario, Reflex: Importing of existing English text and translation of game menus.
- Gerb: Post-game translation and localisation.
- GemSlimee, TheTwistery, monkeyboy, Darko: Proofreading and editing.<br>

**New Synthesis Recipes:**
- Darko, Hoodiniebobeenie, Anthcny: Creation of new recipes and game balancing.<br>

**Playtesting:**
- Ilario, Reflex, Gerb, Darko, GemSlimee, Hoodinibobeenie, Mad Raigo, Matthew McConville, Nurfed, Chris, diortememirp, Nightaura, Sloppydeck, Anti-Tank Guided Missile, Ghostface, Blark, Tifa'sLover, Samwise, oho, retho.<br>

**The [Dragon Quest Translations](https://discord.gg/aX6Ac8cC84) discord server:**
- For hosting collaboration efforts.

<details>
<summary><h3>Ceris White's Technical Tools</h3></summary>

You will need the J2P ROM, BLZ, ndstool (<https://github.com/devkitpro/ndstool>), and python. A compiled build of BLZ is provided for Windows as blz_win.exe; The scripts expect it to be named blz.exe when used.
You will have to find a compiled ndstool or build it yourself.
The ndstool command I usually use comes out to this (inside of a `Pro_ROM` folder):
`../ndstool -x ../DQMJ2P.nds -7 arm7.bin -9 arm9.bin -d data_dir -y overlay_dir -t banner.bin -h header.bin -y7 y7.bin -y9 y9.bin -t banner.bin -o logo.bin`
and to make the new ROM after changing things:
`../ndstool -c ../edited.nds -7 arm7.bin -9 arm9.bin -d data_dir -y overlay_dir -t banner.bin -h header.bin -y7 y7.bin -y9 y9.bin -t banner.bin -o logo.bin`

- arm9tool.py: Compresses and decompresses the arm9.bin file; You will need to put a copy of the decompressed arm9.bin in Pro_Tools as Pro_ARM9.bin for msgtool to work. `python Pro_Tools/arm9tool.py decompress Pro_ROM/arm9.bin Pro_Tools/Pro_ARM9.bin`
- find_untranslated.py: `python Pro_Tools/find_untranslated.py <directory>` will list every file with JP characters inside it. Use with `-v` to print the exact line numbers and strings themselves.
- msgtool.py: extracts strings. `python Pro_Tools/msgtool.py extract Pro_ROM/data_dir STRINGS/` will extract the msg files to a new STRINGS directory. `python Pro_Tools/msgtool.py repack STRINGS/ OUTPUT/` will rebuild the files to OUTPUT
- storytool.py: extracts scripts. `python Pro_Tools/storytool.py disasm Pro_ROM/data_dir SCRIPTS/` will extract the script files to a new SCRIPTS directory. `python Pro_Tools/storytool.py asm SCRIPTS/ OUTPUT/` will rebuild the files to OUTPUT

Extract the strings and scripts, edit them, rebuild them to OUTPUT, copy the contents of OUTPUT to data_dir (`cp OUTPUT/* Pro_ROM/data_dir/`) and then rebuild with ndstool. Finally, test your changes by running edited.nds in your emulator of choice.

Newly added:
- apply_patches.py: Provides an interface for applying patches to the ROM directory, including the above and some other optional patches.
- performpatch.py: Automatically applies the necessary patches + swaps the gender icons for polarity icons, then builds the translated files for you. For people who only want to play the translated game.

</details>
