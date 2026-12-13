# Comparison

Hold **Shift** (key *Tooltip: compare with equipped*) on a piece of equipment to compare it with what you have equipped. Statscope compares the data of both items line by line, not their text, so the numbers are the ones the tooltip shows.

## What is compared with what

Like with like. The partners are set in the rule file `rules/50_compare.json` (see [[Rules]]):

| Item | Compared with | Match |
|---|---|---|
| Melee weapon, ranged weapon, caster weapon | main hand, then off hand | same Apotheosis category; without Apotheosis the same template |
| Shield | off hand, then main hand | same category |
| Tool | main hand, then off hand | same category and at least one common mining action (a pickaxe not against an axe, a paxel against both) |
| Armor, caster armor | the same armor slot | slot (a robe against a plate too) |
| Ring, necklace, other jewelry | the Curios slots the item fits | slot |

- **Rings:** with two ring slots, the main partner is the ring that would be replaced when you equip the new one (the first free slot, else the first slot). Other rings are listed in a short line "also equipped: …". If a slot is free, Statscope says so and shows nothing as lost. Ring values and the ring comparison need the Curios API (Curios itself, or Accessories with its Curios compat layer).
- Hovering an item you wear shows no comparison. An identical copy shows "No differences", no partner "Nothing comparable equipped".

## Modes

Set the mode with `compare.mode` in the [[Configuration]] or switch it in game with *Tooltip: comparison mode* (not bound by default).

| Inline (default) | Compact | Side by side |
|---|---|---|
| ![Inline](https://raw.githubusercontent.com/Drehverschluss/Statscope/main/docs/images/compare-inline.png) | ![Compact](https://raw.githubusercontent.com/Drehverschluss/Statscope/main/docs/images/compare-compact.png) | ![Side by side](https://raw.githubusercontent.com/Drehverschluss/Statscope/main/docs/images/compare-side-by-side.png) |

- **Inline:** a head line "vs. equipped: <name>", then in every line a small marker on the right: ▲ better, ▼ worse with the difference, "new" for values and effects the equipped item does not have. What you would lose stands in one red line per section ("lost: +19% Crit Chance"); with Ctrl it is written out.
- **Compact:** the head line, a summary ("5 better · 6 new · 3 lost") and markers only at the core stats. On jewelry only the summary.
- **Side by side:** the equipped item's tooltip next to the hovered one, with "Equipped" above it; for rings all equipped rings. It goes on the side away from the mouse and leaves room for Tooltip Overhaul's preview panel. If there is not enough room (often at GUI scale 3 and up with Tooltip Overhaul), Statscope falls back to inline.
- **Off:** no comparison; the key hint does not show "Compare".

## Markers

- The difference is that of the **shown** number in its precision: "+70%" against "+32%" gives "▲ 38".
- Whether higher is better comes from the rule file (`compare.polarity`, e.g. pull time: lower is better) or from the color the game gives a positive value of the attribute.
- Affixes are paired by affix, then by attribute; effects and legendary powers by affix, with the first different number ("▲ 5%").
- Enchantments compare their level ("Sharpness V ▲ 2"); with Ctrl their number ("▲ 15.1%") and what the equipped item has. Curses: less is better.
- Gems: a gem the equipped item does not have gets ▲, a gem it has and the hovered item not stands as "▼ <gem name>" in the sockets, the same gem has no marker. Their values compare in the affix group.
- Several spell schools are shown one by one, each with its own marker (the equipped item may have other schools): on a staff, in the base values and in the affix group. Without Shift, equal schools fold into one line ("+5 Spell Power").
- A different core stat (a frost robe against an arcane robe) shows honestly as "new" and "lost".

## Set bonus and two-handed weapons

![Comparing a robe of another set](https://raw.githubusercontent.com/Drehverschluss/Statscope/main/docs/images/compare-robe.png)

Spell Engine counts only the pieces you wear. Statscope recounts the swap: "Astral Regalia 2/4 → 3/4" with the bonuses you would gain, and "▼ Rimeweave Mantle 1/4 → 0/4" for the set you would break.

With Better Combat, two-handed weapons add a hint below the head: "Two-handed: Shield in the off hand stops working", "Frees the off hand: Shield works again" or "Off hand blocked by your two-handed weapon".

![Comparing a two-handed bow](https://raw.githubusercontent.com/Drehverschluss/Statscope/main/docs/images/compare-bow.png)

## Tooltip Overhaul's and Apotheosis' comparisons

Tooltip Overhaul has its own comparison on Shift. It builds both tooltips without the components of other mods, so Statscope switches it off (`compare.disableTooltipOverhaulCompare`, default on). Apotheosis' "Compare Equipment" is also on Shift by default; Statscope does not change it, but writes a hint into the log once. Unbind it or turn `Enable Equipment Comparisons` off in Apotheosis' config.
