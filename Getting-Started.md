# Getting started

## Install

1. NeoForge 21.1.267 or newer for Minecraft 1.21.1.
2. The Statscope jar into the `mods` folder of your client. Servers don't need it.
3. Recommended: [Tooltip Overhaul](https://www.curseforge.com/minecraft/mc-mods/tooltip-overhaul) for the frame and head of the tooltip.
4. Optional: an attribute icon resource pack, e.g. [Icons](https://www.curseforge.com/minecraft/texture-packs/icons) or [Attribute Icons (RPG Series)](https://www.curseforge.com/minecraft/texture-packs/attribute-icons-rpg-series-resource-pack). Statscope puts their icons in front of every value.

## Hover a weapon

![A claymore in the Hybrid style](https://raw.githubusercontent.com/Drehverschluss/Statscope/main/docs/images/hybrid-claymore.png)

From top to bottom:

| Part | What it shows |
|---|---|
| Head | Name and icon (Tooltip Overhaul), right below the rarity tier with its stars (RarityCore) |
| Type line | Slot, two-handed, power level, enchantment slots |
| Core stats | The most important values in large print: here Attack Damage, below it Attack Speed and Attack Range |
| Affixes | Apotheosis' stat affixes with ◆ (with a gem on the same value: affix and gem together), ★ for a roll above the maximum; values only a gem gives with ◇ |
| Effects | Effects on hit, when attacked … |
| Legendary power | Name in orange, description below |
| Sockets | Gem picture and name, empty sockets as ◇; Ctrl shows the bonus |
| Enchantments | Name and level as in the game; Ctrl shows the real number ("+3 Attack Damage") |
| Spells | "Spell: Flurry" (details with Alt) |
| Footer | Durability bar, integrity, durability bonus, key hint |

A value with affix or gem parts (here 43.7 Attack Damage) shows the **total** in blue; the affix stands in its own line below as well. Values that only affixes or gems give stand in the affix group only. Every section only shows up when it has content, so a plain iron sword gets a short tooltip.

## Hold a key

- **Alt:** spell details, passives, explanations of effects.
- **Ctrl:** value ranges and rolls of the affixes, the breakdown of every total, descriptions of attributes and enchantments, the pieces of a set.
- **Shift:** the comparison with your equipped item.

See [[Keys]] for all keys and [[Comparison]] for the comparison.

## Armor, jewelry, tools

![A robe with its set bonus](https://raw.githubusercontent.com/Drehverschluss/Statscope/main/docs/images/hybrid-robe-set-bonus.png)

Armor shows Armor and Toughness as core stats, caster armor its spell power. Resistances (damage reductions) have their own section, set bonuses show the pieces you wear ("2/4") and which bonuses are active. Rings, necklaces and tools have no big core stat; their values are normal lines.

| Ring | Necklace |
|---|---|
| ![Ring](https://raw.githubusercontent.com/Drehverschluss/Statscope/main/docs/images/hybrid-ring.png) | ![Necklace](https://raw.githubusercontent.com/Drehverschluss/Statscope/main/docs/images/hybrid-amulet.png) |

## Try another style

Bind *Tooltip: style* under *Options → Controls → Statscope* and press it while a tooltip is open: Hybrid → Diablo → Path of Exile → Vanilla+. The new name shows in the tooltip for two seconds. See [[Styles]].

## Without Tooltip Overhaul

Statscope works with the vanilla tooltip frame too. The rarity tier then moves to the front of the type line.

![The claymore without Tooltip Overhaul](https://raw.githubusercontent.com/Drehverschluss/Statscope/main/docs/images/without-tooltip-overhaul.png)

## Something looks wrong?

Bind the debug key and hold it on the item: every section shows which rule placed each line and which mod wrote it. See [[Rules]]. If a line seems to be missing, look at the "other" section near the bottom first; Statscope never removes a line it does not know.
