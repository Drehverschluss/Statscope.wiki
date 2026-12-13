# Styles

A style decides the **look** of the content: order and alignment of the sections, how the core stats are shown, bullets, separators, sockets, colors, footer and the markers of the comparison. Statscope ships four styles. They differ in layout, not only in colors. Background, frame and head of the tooltip stay with Tooltip Overhaul; matching Tooltip Overhaul settings per style are at the end of this page.

Switch the style with the key *Tooltip: style* (not bound by default) or with `style` in the [[Configuration]]. Your own styles: see the [Style tutorial](Style-Tutorial).

![The robe in all four styles](https://raw.githubusercontent.com/Drehverschluss/Statscope/main/docs/images/styles-robe.png)

![The ring in all four styles](https://raw.githubusercontent.com/Drehverschluss/Statscope/main/docs/images/styles-ring.png)

## Hybrid (`hybrid`, default)

![Hybrid](https://raw.githubusercontent.com/Drehverschluss/Statscope/main/docs/images/hybrid-claymore.png)

- Type line and core stats centered, the first core stat 1.5 times as large with its icon, the others in a small line below.
- Status (power level, enchantment slots) in the type line, split into a second line when it does not fit.
- Affixes with ◆ (★ for a roll above the maximum), resistances with ⛨, effects with ◆, legendary powers with their name in orange and the description below.
- Sockets compact: gem picture and name, empty sockets in one line; gem values with ◇ in the affix group.
- Several spell schools with the same value fold together: "+5 Spell Power", the schools below. In the base values and the affix group the same: "◇ +9.74% Spell Power" with the schools in a small line below, indented to the text above (since 0.1.3).
- Ornament separators (a line with ◆) between groups of sections.
- Footer with a durability bar and a small line below it.

## Diablo (`diablo`)

![Diablo](https://raw.githubusercontent.com/Drehverschluss/Statscope/main/docs/images/diablo-claymore.png)

- Left aligned; only the power level small on the right of the type line.
- Core stat twice as large.
- ◇ in front of base values, ◆ in front of affixes, resistances and effects.
- Legendary power as an orange paragraph "✦ …"; its name only with Ctrl.
- Sockets as circles "● ○ Flawed Ballast Gem", gem values with ◈, "Skill: Flurry".
- Line separators; footer as text: "Durability: 2031 / 2031 · Pristine · ignores 66% durability damage · Enchantments: 1/3", the mod name on the right.
- Comparison with ▲/▼ and an orange "new" badge.

## Path of Exile (`poe`)

![Path of Exile](https://raw.githubusercontent.com/Drehverschluss/Statscope/main/docs/images/poe-claymore.png)

- Everything centered, the rarity tier centered in the head as well.
- Core stats as properties "Attack Damage: 43.7" (name grey, value white, improved values blue) right under the type line, then power level and enchantment slots as their own group.
- All affixes blue without bullets, ornament separators.
- "Sockets: ● ○ …" with the gem names, "Grants Skill: Flurry", durability as a small text line; spell schools as "Spell Power: +5" with the schools below (in the base values and the affix group "+9.74% Spell Power", the schools below).
- Comparison as "+0.3" / "-0.3" without arrows, "new" in blue without a frame, lost lines centered.

## Vanilla+ (`vanilla_plus`)

![Vanilla+](https://raw.githubusercontent.com/Drehverschluss/Statscope/main/docs/images/vanilla-plus-claymore.png)

- Minecraft's colors, left aligned, with the icon column.
- The rarity tier as RarityCore writes it ("[Legendary] ★★★★★").
- Headings like the game writes them: "When in Main Hand:", "When worn as ring:", "Affixes:", "Enchantments 1/3:"; lines 4 pixels indented.
- Effects and legendary powers in yellow with "•", "Sockets: Flawed Ballast Gem · 1 empty", "Spell: Flurry"; spell schools as "+5 Spell Power: Arcane · Fire" (in the base values and the affix group "+9.74% Spell Power" with the schools in the line below).
- Durability in normal size; comparison as "+" / "-" in green and red.

## The comparison in each style

| Hybrid | Diablo | Path of Exile | Vanilla+ |
|---|---|---|---|
| ![Hybrid](https://raw.githubusercontent.com/Drehverschluss/Statscope/main/docs/images/compare-inline.png) | ![Diablo](https://raw.githubusercontent.com/Drehverschluss/Statscope/main/docs/images/diablo-compare.png) | ![Path of Exile](https://raw.githubusercontent.com/Drehverschluss/Statscope/main/docs/images/poe-compare.png) | ![Vanilla+](https://raw.githubusercontent.com/Drehverschluss/Statscope/main/docs/images/vanilla-plus-compare.png) |

## Matching Tooltip Overhaul settings

Statscope does not change Tooltip Overhaul's config. These settings in `config/tooltipoverhaul/tooltipoverhaul.toml` (Tooltip Overhaul 2.1.1) go well with the styles. They are suggestions; the screenshots on this page use Tooltip Overhaul's defaults.

| Style | Settings |
|---|---|
| Hybrid | the defaults: `TITLE_X_ALIGNMENT = "left"`, `DIVIDER_LINE_TYPE = "gradient"`, `TOOLTIP_LAYOUT = "classic"` |
| Diablo | `TITLE_X_ALIGNMENT = "left"`, `DIVIDER_LINE_TYPE = "linear"`, `BACKGROUND_CORNER_TYPE = "square"`, `INNER_FRAME_CORNER_TYPE = "bevel"`, `DEFAULT_INNER_OVERLAY_TYPE = "static"`, `DEFAULT_BACKGROUND_COLOR = "#F00D0A08"` |
| Path of Exile | `TITLE_X_ALIGNMENT = "middle"`, `RATING_X_ALIGNMENT = "middle"`, `ALIGNMENT_IGNORES_ICON = true`, `DIVIDER_LINE_TYPE = "ornament"`, `BACKGROUND_CORNER_TYPE = "square"`, `DEFAULT_INNER_OVERLAY_TYPE = "static"`, `DEFAULT_BACKGROUND_COLOR = "#F0050505"` |
| Vanilla+ | `TOOLTIP_LAYOUT = "classic"`, `DIVIDER_LINE_TYPE = "static"` (or `DISABLE_DIVIDER_LINE = true`), `DEFAULT_INNER_OVERLAY_TYPE = "static"`, `DEFAULT_BACKGROUND_COLOR = "#F0100010"`, or no Tooltip Overhaul at all |

Statscope's colors are chosen to be readable on Tooltip Overhaul's dark backgrounds. Frames with bright effects may need a darker background color.
