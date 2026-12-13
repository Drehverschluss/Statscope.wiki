# Keys

All keys are in *Options → Controls → Statscope* and can be rebound. Statscope reads them directly from the keyboard, so they work while the inventory or another screen is open.

| Key | Default | While hovering equipment |
|---|---|---|
| Tooltip: abilities | Left Alt | Abilities: spell details (channel time, range, cooldown, costs), passives, explanations of effects |
| Tooltip: info | Left Ctrl | Info: value ranges and rolls of affixes, affix names, the breakdown of every total, power level factor, set pieces, descriptions of attributes and enchantments, every spell school on its own |
| Tooltip: compare with equipped | Left Shift | The [[Comparison]] with your equipped item |
| Tooltip: comparison mode | not bound | Switches the comparison mode: off → compact → inline → side by side |
| Tooltip: style | not bound | Switches the style: hybrid → diablo → poe → vanilla_plus → your own styles |
| Tooltip: debug | not bound | Section, rule, file, ident and source mod of every line, and the dropped lines (see [[Rules]]) |

Lines opened by Alt or Ctrl get a small gold bar on their left, so you see what is extra.

| Alt | Ctrl |
|---|---|
| ![Claymore with Alt](https://raw.githubusercontent.com/Drehverschluss/Statscope/main/docs/images/hybrid-claymore-alt.png) | ![Claymore with Ctrl](https://raw.githubusercontent.com/Drehverschluss/Statscope/main/docs/images/hybrid-claymore-ctrl.png) |

## Key hint

The footer shows a small hint like `[Alt] Abilities · [Ctrl] Info · [Shift] Compare`. "Abilities" only appears when the item has something to show with Alt, "Compare" only when there is a comparison for the item. Switch it off with `keyHint = false` in the [[Configuration]] or `"key_hint": false` in a style file.

## Style and mode key

After a switch, the new style or mode stands at the front of the key hint for two seconds ("Style: Diablo · [Alt] Abilities …"), and in the action bar. If the modpack locks the style or the mode, the key says so instead.

![The tooltip right after the style key](https://raw.githubusercontent.com/Drehverschluss/Statscope/main/docs/images/style-key-hint.png)

## Keys of other mods

- **Shift** is also used by Tooltip Overhaul's comparison (Statscope switches it off), Apotheosis' "Compare Equipment" and NeoForge's attribute breakdown (Statscope builds the attribute section itself, so that breakdown does not appear; Ctrl shows Statscope's own). If Apotheosis' comparison is on the same key, Statscope writes a hint into the log once: unbind *Compare Equipment* or turn `Enable Equipment Comparisons` off in Apotheosis' config.
- **Alt** is also Spell Engine's key for its details. Statscope fetches those details itself and shows them on its own abilities key, so rebinding works.
- Relics opens its research screen after holding its research key (left Shift by default) for about a second. If you compare relics a lot, move "Research Relic Under Cursor" to another key, e.g. right Shift.
- H and G are used by other tooltip mods; Statscope does not use them.
