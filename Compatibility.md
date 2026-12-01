# Compatibility

Statscope needs only NeoForge. Everything below is optional; each integration is only loaded when the mod is installed, and if one throws an error, only that integration is switched off and logged once.

| Mod | Tested version | How Statscope reads it | What it adds |
|---|---|---|---|
| [Tooltip Overhaul](https://www.curseforge.com/minecraft/mc-mods/tooltip-overhaul) | 2.1.1 | config by reflection, four small optional mixins | background, frame and head (its own work); the rarity tier in its rating line; Statscope's sections in pinned tooltips; its own comparison switched off |
| Apotheosis (+ Apothic Attributes, Placebo) | 8.9.0 | item data through its API | affixes with ranges and rolls, resistances, effects, legendary powers, sockets with gems, durability bonus, malice; the loot category decides the template; Apothic's attribute descriptions on Ctrl |
| Spell Engine (+ Spell Power) | 1.10.9 / 1.6.0 | item data and Spell Power's school registry through their API | spells and passives, spell details on Alt, set bonuses with worn pieces; the spell schools (magic schools only, also those of More RPG Library 2.8.4) for caster gear and its core stats |
| RarityCore | 1211.14.9 | through its API | rarity tier with stars |
| Curios API | 9.5.1 | through its API | values of rings, necklaces and other curios with their slot, the ring comparison |
| Accessories | 1.1.0-beta.54 | translation keys | its slot and attribute lines are sorted in; with its Curios compat layer (0.1.13) the Curios API reads the Accessories slots, so ring values and the ring comparison work too |
| Better Combat | 2.4.0 | weapon data (no compile dependency) | weapon kind, two-handed, attack range computed like Better Combat does in combat |
| Dungeon Difficulty | 3.9.2 | item data | power level, with Ctrl the factor |
| Afterwear | 1.2.1 | item data | integrity (Pristine, Worn …) in the footer; values of worn items as the game uses them, with Ctrl the nominal value and the wear factor of gems and enchantments |
| Icon Leading Tooltip | 1.0.8 | – | works side by side; on equipment Statscope places the icons itself |

## Lines of other mods

These mods are not needed and not read through code; their tooltip lines are recognized by their translation keys and sorted in (see [[Rules]]):

| Mod | Its line(s) | Where |
|---|---|---|
| Quark | "Right-Click to Equip" | footer, small |
| Modern Enchantments Limiter | "Enchantments: 1/3" | status in the type line (Diablo: footer) |
| Enchantment Descriptions | descriptions of enchantments | replaced by Statscope's own on Ctrl |
| Durability Tooltip | "Durability: …" | replaced by Statscope's footer |
| Better Advanced Tooltips | ID, tags, components (F3+H) | advanced section |
| Just Enough Effect Descriptions | explanations of effects | on Alt |
| Relics | research hint and research bar | footer |
| Iceberg | its invisible title component | stays in place |
| Silent Gear, Create Stuff & Additions | key hints | footer, small |
| Immersive Armors, Remnant Bosses, BetterEnd | effects and set lines | effects, set bonus |
| Loot n Explore | heading of relic values | base values |

Every other line ends up in the "other" section in its original order.

## Attribute icon resource packs

Statscope takes the first icon glyph from the translated name of an attribute (Unicode private use areas, as icon packs use them) and puts it in front of the value, also in set bonus lines and gem bonuses where the icon would otherwise stand in the middle. Any pack that works this way works with Statscope, e.g. [Icons](https://www.curseforge.com/minecraft/texture-packs/icons) by WeNAN Studios or [Attribute Icons (RPG Series)](https://www.curseforge.com/minecraft/texture-packs/attribute-icons-rpg-series-resource-pack) by daedelus_dev.

## Servers

Statscope is client only. On a dedicated server it loads nothing but its empty main class, and you can join servers without it. All the data it shows is already on the client (items, enchantment registry, Curios slots), so it works the same in multiplayer.

## Not supported

- **SimplyTooltips** with tooltip rendering on: it replaces Tooltip Overhaul and Statscope for its items. Set `enableTooltipRendering = false`.
- **Simply Swords** has many own lines that end up in "other"; its "Awakening" lines may be mixed into the spell block.
- Forge, Fabric and Minecraft versions other than 1.21.1.
