# Known limitations

- **Equipment only.** Gems, enchanted books, potions and other items keep their tooltip. Enchanted books show no numbers.
- **Spell schools need Spell Power** to be found on their own. Schools of mods without Spell Power go into the rule files (`categories.caster.school_attributes`, see [[Rules]]).
- **No DPS.** Statscope only shows numbers that are on the item. Combo multipliers, dual wielding or values from other gear are not computed into a single number.
- **Rings and necklaces need the Curios API.** Their values and the ring comparison come from the Curios API: Curios itself, or Accessories with its Curios compat layer. With Accessories alone, its own lines are sorted into the tooltip, but there are no ring values from the data and no ring comparison.
- **Tooltip Overhaul hooks.** The rarity tier in the head, pinned tooltips and switching off Tooltip Overhaul's comparison use small mixins into Tooltip Overhaul 2.1.1. If a later version changes those places, Statscope logs it at start and that part falls back (tier in the type line, raw pinned tooltips, both comparisons on Shift).
- **Side by side needs room.** With Tooltip Overhaul, both tooltips next to each other often only fit at GUI scale 2; otherwise Statscope falls back to inline.
- **Very long tooltips** scroll with Tooltip Overhaul's mouse wheel scrolling instead of being squeezed. Without Tooltip Overhaul they are cut at the screen edge like vanilla tooltips.
- **Unknown lines go to "other".** Lore and ability texts of items stay there in their original order. Write a rule to place them (see [[Rules]]).
- **Lines without a translation key** (plain text written by a mod) can only be placed through a block of a recognized line or a `literal_pattern`, which depends on the language.
- **Icons depend on the resource pack and the language.** If an icon pack has no translation for your language, the values have no icon. A few attributes have no icon in common packs (e.g. "Enables Elytra Flight", "Healing Received").
- **Explanations of effects** come from Just Enough Effect Descriptions, which only has English texts.
- **Relative percent values** ("+20% Spell Power") are shown as the game writes them; whether that is percentage points or a share of the base value is not explained.
- **Durability:** Unbreaking and Apotheosis' durability bonus are shown separately, not as one combined chance.
- **Apotheosis' Stoneforming picture** is wide and makes tooltips of such tools wide.
- **Packs only with Accessories** (no Curios API) get no ring comparison, see above.
