# Welcome to the [Everest :link:](https://everestapi.github.io) Wiki!

Come say hi on the [Celeste Discord :link:](https://discord.gg/6qjaePQ), and tell us what you're working on!

Make sure to **check out the sidebar on the right** for the full list of community-written guides, tutorials, and reference pages.


# Using Everest
- [Get Started with Mods](FAQ#playing-mods)
- [Using Debug Mode](Debug-Mode)

## Troubleshooting
- [Common Install Issues](Everest-Install-Issues)
- [Fixes for Common Crashes](common-crashes)


# General Information
- [Frequently Asked Questions](FAQ)
- [Useful Links](Useful-Links)


# Creating Mods
## Tutorials
Step-by-step walkthroughs for new modders that guide you through creating your first mod:
- [Making A Simple Custom Map](First-Custom-Map)
- [Replacing A Texture in Celeste](Replacing-A-Texture)


## Guides
General, unopinionated checklists that consolidate the information you need:
- [Mod Setup](Mod-Setup) (Required for all types of mods)
- [Custom Maps](Custom-Maps)
- [Texture Packs](Texture-Packs)
- [Custom Audio](Adding-Custom-Audio)
- [Lua Cutscenes :link:](https://github.com/EverestAPI/ModResources/wiki/Lua-Cutscenes-Recipe-Book) (Simple cutscenes written in Lua)
- [Code Mods](Making-Code-Mods) (Written in C#)
  - [Core Migration Guide](Code-Mod-Core-Migration-Guide) (How to migrate an older code mod so it works on .NET Core Everest)
- [Lönn Plugins :link:](https://github.com/CelestialCartographers/Loenn/wiki/Plugin-Structure)


## Reference
Technical descriptions and informational lists:
- [The `everest.yaml` File](everest.yaml-Setup)
- [Generated Dialog Keys](Generated-Dialog-Keys)
- [Vanilla Audio IDs](Audio-ID-Dump)
- **Custom Maps**
  - [Tileset Format Reference](Tileset-Format-Reference)
- **Code Mods**
  - [Mod Settings](Mod-Settings)
  - [Everest Events](Everest-Events)

### Vanilla Reference
While some of the vanilla map and entity configuration is available in the game files, some is either hardcoded or in a different format from what Everest supports.
The following pages contain data exported from vanilla into the format supported by Everest:
- [Vanilla Map Metadata](Vanilla-Metadata)
- [Vanilla Decal Registry](Vanilla-DecalRegistry)

<!-- 
## Explanations
Deep dives into the "why" and "how" of modding Celeste:
-->

# Contributing

We are always looking for people to help contribute to this wiki!

Feel free to add Tutorials, reference guides, or anything else you might think is needed.
After adding a page, please add it to the Sidebar under the relevant category, or add a new category if necessary.

Where possible, we are trying to update old pages and create new pages following the system described [here :link:](https://documentation.divio.com/).

If you want to modify this wiki using git, follow the instructions [here :link:](https://gist.github.com/subfuzion/0d3f19c4f780a7d75ba2), [bundle :link:](https://git-scm.com/docs/git-bundle) your changes and ping an Everest Team member to get them added.  
If you plan on moving or renaming files, please use [`git filter-repo --path-rename` :link:](https://github.com/newren/git-filter-repo) to change their paths in history. GitHub wikis cannot handle renamed files. For prominent pages that may be linked to often, keep the original page with a link to the renamed one.  
Note that all relative links to other wiki pages should be treated as if all files are in the same folder.

If you are working on a page, add it to the [In Progress](#in-progress) section of this article.

For any questions, join the celeste [Discord :link:](https://discord.gg/6qjaePQ) and ask under #modding_help

## In Progress

- Ouis
- Celeste Reference
- Monocle Reference

## Undocumented Features

This is a compilation of as-yet undocumented Everest features.  
It's purpose is to serve as a place to check if a feature exists, and as a to-do list for future documentation.  
Links to relevant source-code, commits, or PRs should be included.

### MapData Processor
https://github.com/EverestAPI/Everest/blob/dev/Celeste.Mod.mm/Mod/Module/EverestMapDataProcessor.cs

### EverestModuleSettings SubMenus
https://github.com/EverestAPI/Everest/pull/325  
(should be added to the [Mod Settings](Mod-Settings) page)

### CustomTextVignette Improvements
https://github.com/EverestAPI/Everest/pull/531

### Unpause Everest Event
https://github.com/EverestAPI/Everest/pull/558  
(should be added to the [Everest Events](Everest-Events) page)