<p align="center">
  <img src="https://raw.githubusercontent.com/Drehverschluss/Statscope/main/src/main/resources/statscope.png" alt="Statscope" width="160">
</p>

# Statscope

Statscope turns the tooltips of **equipment** into clear RPG item cards, like in Diablo or Path of Exile: a big core stat, base values, affixes, resistances, effects, legendary powers, sockets, enchantments, set bonus and spells, each in a fixed place. Details wait on Alt and Ctrl, and Shift compares the item with what you are wearing. Minecraft 1.21.1, NeoForge, client only.

![The same claymore without Statscope and in the four built-in styles](https://raw.githubusercontent.com/Drehverschluss/Statscope/main/docs/images/styles-collage.png)

## At a glance

- **Fixed sections** for weapons, armor, shields, jewelry and tools. Every other item keeps its tooltip. See [Getting started](Getting-Started).
- **Core stats in large print**, chosen per kind of item, only numbers that are on the item (no DPS).
- **Three keys:** Alt for abilities, Ctrl for info, Shift for the comparison. See [[Keys]].
- **Comparison** with your equipped item: inline, compact or side by side, set bonuses included. See [[Comparison]].
- **Four styles** (Hybrid, Diablo, Path of Exile, Vanilla+), switchable in game, and your own as JSON files. See [[Styles]] and the [Style tutorial](Style-Tutorial).
- **Everything is data:** rule files decide where a line goes, style files decide the look. See [[Rules]] and [For pack makers](For-Pack-Makers).
- **Nothing gets lost:** lines Statscope does not know stay in their own section, in their original order.
- **Read only:** Statscope never changes items, their data or files of other mods.
- **Background, frame and head** come from [Tooltip Overhaul](https://www.curseforge.com/minecraft/mc-mods/tooltip-overhaul) (recommended, not required).

## Quick start

1. Install NeoForge 21.1.267 or newer for Minecraft 1.21.1.
2. Put the Statscope jar into the `mods` folder of your **client**. A server does not need it (if it is there, it does nothing).
3. Recommended: install Tooltip Overhaul.
4. Hover a weapon or a piece of armor. See [Getting started](Getting-Started).

| Mod | Version | Needed |
|---|---|---|
| NeoForge | 21.1.267 or newer | yes |
| [Tooltip Overhaul](https://www.curseforge.com/minecraft/mc-mods/tooltip-overhaul) | 2.1.1 or newer | recommended |
| Apotheosis, Spell Engine, RarityCore, Curios API, Better Combat, Dungeon Difficulty, Afterwear | see [[Compatibility]] | optional |

## Pages

| Page | Content |
|---|---|
| [Getting started](Getting-Started) | First look: sections, keys, comparison, styles |
| [[Keys]] | Alt, Ctrl, Shift and the keys without a default |
| [[Styles]] | The four built-in styles with pictures, fitting Tooltip Overhaul settings |
| [[Comparison]] | Partners, modes, markers, set bonus, rings |
| [Style tutorial](Style-Tutorial) | Every field of a style file, your own style step by step |
| [[Rules]] | Rule files, own rules for other mods, debug key, `/statscope dump` and `reload` |
| [[Configuration]] | All options of `statscope-client.toml` |
| [For pack makers](For-Pack-Makers) | Pack defaults, tags, player switches, Tooltip Overhaul settings |
| [[Compatibility]] | What Statscope reads from which mod |
| [Known limitations](Known-Limitations) | What Statscope cannot do (yet) |
| [[FAQ]] | Common questions |
| [[Credits]] | Tooltip Overhaul, icon packs, inspiration, license |
