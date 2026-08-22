# Mercedes-AMG Petronas F1 Rofi Theme

A rofi launcher theme in the Mercedes F1 team's Petronas teal / black / silver livery.

## Files
- `mercedes-f1.rasi` — the color scheme + widget styling (search icon is edited here too, see below)
- `config.rasi` — main rofi config that loads the theme and sets sane behavior defaults (drun/run/window/ssh modes, fuzzy matching, icons)

## Install

1. Copy both files into your rofi config directory:
   ```bash
   mkdir -p ~/.config/rofi
   cp mercedes-f1.rasi config.rasi ~/.config/rofi/
   ```
   If you already have a `~/.config/rofi/config.rasi`, either back it up first or merge the `@theme` line and `configuration {}` block into your existing file. Also make sure to delete any old `icons.rasi` you may have copied previously — it's no longer used.

2. Make sure a Nerd Font is installed for the icons used in the prompt/labels (e.g. `JetBrainsMono Nerd Font`). If you don't want to install one, remove the `` and `` glyphs from `config.rasi` and use plain text instead.

3. Launch rofi:
   ```bash
   rofi -show drun
   ```
   It should now pick up `~/.config/rofi/config.rasi` automatically.

   To test the theme without touching your default config:
   ```bash
   rofi -show drun -theme /path/to/mercedes-f1.rasi
   ```

## Changing the search icon
Open `mercedes-f1.rasi` and find the `textbox-search-icon { ... }` block near the top — there's a comment right above the `str:` line telling you exactly what to change:
```
str: "🔍";
```
Swap that value for whatever renders correctly on your system:
- `"🔍"` — emoji magnifying glass (works almost everywhere, no special font needed) — **default**
- `">"` or `"::"` — plain text, always safe, zero dependencies
- `""` — Nerd Font search glyph (only renders if a Nerd Font is installed; also update the `font:` line below it to a Nerd Font name)

Save the file and re-run rofi — no other file needs touching.

## Customizing colors
Colors are defined once at the top of `mercedes-f1.rasi` as global variables — edit these to tweak the look:

| Variable       | Color                | Hex       |
|----------------|-----------------------|-----------|
| `f1-teal`      | Petronas teal (bright)| `#00D2BE` |
| `f1-teal-dark` | Petronas teal (deep)  | `#00A19C` |
| `f1-black`     | Team black             | `#0B0B0B` |
| `f1-black-alt` | Panel black             | `#151818` |
| `f1-silver`    | Silver accent          | `#C7C9CB` |
| `f1-white`     | Text white             | `#F2F2F2` |
| `f1-red`       | Star/urgent accent     | `#E10600` |

Selected list items highlight in Petronas teal with black text — the signature Mercedes F1 look.

