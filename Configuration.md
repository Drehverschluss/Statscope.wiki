# Configuration

Client config `config/statscope-client.toml`. You can also change it in game: *Mods → Statscope → Config*. Changes apply at once, no restart needed.

| Section | Option | Default | Meaning |
|---|---|---|---|
| | `enabled` | `true` | Rebuild the tooltips of equipment into sections. `false` leaves every tooltip as it is |
| | `style` | `hybrid` | Active style: `hybrid`, `diablo`, `poe`, `vanilla_plus` or the file name (without `.json`) of your own style. See [[Styles]] |
| | `playerCanSwitchStyle` | `true` | Players may switch the style with the key *Tooltip: style* (not bound by default). It cycles through every loaded style, your own ones included |
| | `keyHint` | `true` | Show the key hint (`[Alt] Abilities · [Ctrl] Info · [Shift] Compare`) at the bottom of the tooltip. A style can hide it as well |
| | `showSectionLabels` | `false` | Test aid: the section name in front of every section and the id of the rule behind every line |
| | `debugKey` | `true` | The key *Tooltip: debug* (not bound by default) works. See [[Rules]] |
| | `rarityInHeader` | `true` | The rarity tier with its stars right under the item name, in Tooltip Overhaul's rating line, also when Tooltip Overhaul's own rating is off. Without Tooltip Overhaul, or when `false`, the tier stays at the front of the type line |
| | `pinnedTooltips` | `true` | Tooltip Overhaul's pinned tooltips of equipment show Statscope's sections (without the comparison). `false` = Tooltip Overhaul's raw lines |
| `compare` | `mode` | `inline` | `off`, `compact`, `inline` or `side_by_side`. See [[Comparison]] |
| `compare` | `playerCanSwitchMode` | `true` | Players may switch the mode with the key *Tooltip: comparison mode* (not bound by default) |
| `compare` | `disableTooltipOverhaulCompare` | `true` | Switch Tooltip Overhaul's own comparison off, so only Statscope's shows. `false` = both on the same key |

```toml
enabled = true
style = "hybrid"
playerCanSwitchStyle = true
keyHint = true
showSectionLabels = false
debugKey = true
rarityInHeader = true
pinnedTooltips = true

[compare]
    mode = "inline"
    playerCanSwitchMode = true
    disableTooltipOverhaulCompare = true
```

The keys are in *Options → Controls → Statscope* (see [[Keys]]). Styles and rules are files, see the [Style tutorial](Style-Tutorial) and [[Rules]].

## Pinned tooltips

![A pinned tooltip with Statscope's sections](https://raw.githubusercontent.com/Drehverschluss/Statscope/main/docs/images/pinned-tooltip.png)

Tooltip Overhaul can pin a tooltip to the screen (its key *Pin Tooltip*). With `pinnedTooltips = true`, a pinned piece of equipment shows the same sections as when you hover it. The comparison and "[Shift] Compare" are left out, since a pinned tooltip has no "hovered" item.

## Log lines at start

Statscope writes a few lines at start so you can see what it found: which integrations are loaded, whether Tooltip Overhaul's comparison is switched off and whether the rarity tier goes into its head, and how many rule files, line rules and styles were loaded. If an integration or a Tooltip Overhaul hook does not work (e.g. after an update of that mod), Statscope logs it once and that part falls back; the rest keeps working.
