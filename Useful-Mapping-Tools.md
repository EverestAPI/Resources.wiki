# WIP article
# Introduction

After installing Lönn and Everest, and creating your first map, you may have stumbled along some issues with editing bigger maps, changing properties efficiently, and asked yourself: Is there really no faster ways to solve these issues?

The answer is: Yes, of course. So here is a non-exhaustive list of several useful more advanced tools for Celeste mapmaking, to save you work where possible.

# Lönn Scripts

[Lönn Scripts](https://gamebanana.com/tools/8050) is a strong Lönn plugin that adds a new section to the Lönn toolbar: Scripts!
These are short bits of code with parameters that can be used to automate editing your map.
While a few useful scripts are already added by the mod itself, a lot of other mods will add more scripts to expand your toolkit even more!
It is also possible to write your own Lönn Scripts if you need to, but I won't be going over that in this article.

⚠️ As Lönn Scripts can change anything in your map, you should **ONLY** use scripts by modders you trust, as using a malicious script can destroy your whole map, and scripts will not always supply working undo functions!! If you are unsure about the effects of a script, create a backup copy of your bin first!

Scripts are run by selecting the script in the right toolbar, and then clicking within a room. You can either make the script affect the selected room only, or all rooms in the map. Most scripts will prompt you with a window asking for more parameters once you clicked, and will only proceed to change your map once you submit that dialog.

## Standard scripts

Here's a non-exhaustive list of things you can do with the scripts included in Lönn Scripts:

### Change properties of multiple of the same entities at once
Using the "Change Attributes" script, you can select any entity type (using its Lönn name) and replace it with any other type, or just change the entity properties (by selecting the same entity type as target).

In most cases, you want to only replace some properties, like the spinner type of all spinners in a room, while keeping whether or not they should attach to solids; in this case, you should use the "Allow Preserving" option. This makes it so you can then select which parameters to change and which to leave the same.

### Replace all tiles of a certain type with other tiles
Using the "Replace Tiles" script, you can select any tile type (foreground or background) and change it to another tileset.
This can be particularly useful if you chose a vanilla tileset (e. g. the Summit tileset), but later decided that the map should not have snow on the tiles and instead should use SummitNoSnow tiles.

The script asks for the tileset ID of the tiles you want to change, as well as the tileset ID to change them to, so you need to find these. 
That can be done either by looking at the [Tileset XML](https://github.com/EverestAPI/Resources/wiki/Custom-Tilesets#step-1---making-your-own-xml), or by selecting a tile in Lönn, and copypasting it into a text editor.

### Copy a room from another map
Using the "Copy Room From Map" script, you can quickly put a copy of a room from any other bin into the current map, which is useful when working with bigger mapping projects.

## Other useful scripts

⚠️ This section refers to the effects of the scripts at the time of writing. The authors of the mod may change the scripts code at any time, so proceed with caution!

### [Kyfex Helper](https://gamebanana.com/mods/581132)

This useful helper adds a few scripts for quickly transferring content (like stylegrounds or rooms) between multiple maps.

It adds the script "Copy Whole Map" to copy all rooms from another map, optionally with a prefix for the room names, which can be tremendously useful for merging Heartsides or similar collab projects.

Another useful script is "Copy Stylegrounds From Map" which lets you add all stylegrounds from another bin to the current one, optionally with prefixes to the room and flag filters, custom tags, and lets you offset all positional stylegrounds, or wrap all copied stylegrounds in a new styleground group.