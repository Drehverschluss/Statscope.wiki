# FAQ

**Does the server need Statscope?**
No. Statscope is client only; servers don't need it and you can join servers without it. If it is on a server, it does nothing.

**Do I need Tooltip Overhaul?**
No, but it is recommended. Tooltip Overhaul draws background, frame and head; Statscope only fills the content. Without it, the vanilla frame is used and the rarity tier moves into the type line.

**Which items does Statscope change?**
Weapons, armor, shields, jewelry and tools. Every other item keeps its tooltip. Use the tags `statscope:include` and `statscope:exclude` to change that (see [For pack makers](For-Pack-Makers)).

**A line of my mod is gone!**
Statscope never removes a line it does not know; such lines stand in the "other" section near the bottom. Lines that are dropped on purpose are ones Statscope shows itself from the data (e.g. Apotheosis' affix lines, NeoForge's attribute lines). Hold the debug key to see every dropped line and why (see [[Rules]]).

**Where is NeoForge's Shift breakdown of attributes?**
Statscope builds the attribute section itself, so NeoForge's breakdown does not appear. Hold Ctrl for Statscope's breakdown ("21.2 base · +10 Perfect Ballast Gem · +9.5 Violent").

**Why is a number blue?**
The total includes parts from affixes, gems or enchantments ("improved" color). Ctrl shows the parts.

**Where are the numbers of my gem?**
In the affix group: on the affix line of the same value (affix and gem together), or on its own ◇ line. The socket names the gem; Ctrl shows its bonus with the effective value (worn items show a little less, with the wear factor).

**Where are the lines of my spell schools?**
Schools with the same value stand in one line: "◇ +9.74% Spell Power" with the schools below (a gem that gives every school, a robe with several schools). Only lines of the same kind (base value, affix, gem) with the same operation and the same shown number fold together; Healing Power keeps its own line. Ctrl and the comparison with Shift show every school on its own.

**Why does Sharpness show no number?**
The line shows name and level as in the game. Hold Ctrl for the number.

**Why is there no DPS?**
It cannot be computed honestly in a modded game (combos, dual wielding, effects, values of other gear). Statscope only shows numbers that are on the item.

**Shift does two comparisons at once.**
Apotheosis' "Compare Equipment" is also on left Shift. Unbind it in the controls or turn `Enable Equipment Comparisons` off in Apotheosis' config. Tooltip Overhaul's comparison is switched off by Statscope.

**The rings show no comparison.**
Ring values and the comparison need the Curios API: Curios itself or Accessories with its Curios compat layer. With Accessories alone there is no ring comparison.

**How do I switch the style?**
Bind *Tooltip: style* in the controls and press it while a tooltip is open, or set `style` in the config. If the modpack locks it, the key says so.

**How do I make my own style?**
Copy a built-in style file to `config/statscope/styles/<id>.json`, change it, run `/statscope reload`. Step by step: [Style tutorial](Style-Tutorial).

**The icons are missing.**
Statscope uses the icons of attribute icon resource packs. Without such a pack, or if the pack has no translation for your language, the values have no icon.

**Does Statscope cost FPS?**
No measurable amount. Tooltips are cached per item; a cached tooltip costs less than the same tooltip without Statscope, and a rebuild (about one millisecond) only happens when something changes. A cached tooltip is only reused while the item and the lines other mods write into it are still the same, so charges, timers and numbers that depend on your stats stay current. A mod that changes one of its lines on every frame (a running countdown) makes Statscope rebuild that tooltip on every frame while you hover it, which costs about half a millisecond per frame.

**Can I turn it off for a moment?**
Set `enabled = false` in the config screen; every tooltip is then exactly as without Statscope.

**Is there a Forge or Fabric version?**
No, only NeoForge 1.21.1.
