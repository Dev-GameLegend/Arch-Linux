# Waybar config — module layout

```
waybar/
├── config.jsonc              bar geometry + module order only
├── modules/
│   ├── launcher.jsonc         hover-drawer app launcher
│   ├── system.jsonc           disk / memory / cpu
│   ├── workspaces.jsonc       hyprland/workspaces
│   └── status.jsonc           mpris / network / bluetooth / battery / clock / tray
├── style.css                 imports the partials below, in order
└── style/
    ├── colors.css              @define-color tokens — edit this to re-theme
    ├── base.css                font + window defaults
    ├── launcher.css            launcher drawer look
    ├── pill-modules.css        shared "floating pill" shape + hover glow
    ├── workspaces.css          workspace button look
    ├── status.css              per-module color overrides
    └── animations.css          @keyframes
```

Install by copying the whole `waybar/` folder's contents into `~/.config/waybar/`
(so you end up with `~/.config/waybar/config.jsonc`, `~/.config/waybar/style.css`,
`~/.config/waybar/modules/`, `~/.config/waybar/style/`).

## How to customize

- **Change colors** → edit `style/colors.css` only. Every module references
  these tokens, nothing else has raw hex codes.
- **Add a launcher app** → in `modules/launcher.jsonc`, add a `custom/yourapp`
  block and list it in `group/launcher.modules`. No CSS changes needed — it
  picks up the shared `.launcher-app` style automatically.
- **Add a new right-side module** (e.g. `pulseaudio`, `idle_inhibitor`) →
  define it in `modules/status.jsonc`, add it to `modules-right` in
  `config.jsonc`, then add its `#id` to the two selector lists in
  `style/pill-modules.css` so it matches the rest of the bar.
- **Reorder modules** → only touch `modules-left` / `modules-center` /
  `modules-right` in `config.jsonc`. You never need to move code between
  files to reorder things.

## Bugs fixed from the original config

1. **Duplicate `group/launcher` key** — it was defined twice in the same
   JSON object (first with `transition-duration: 400`, then again with
   `300` and `spacing: 0`). JSON doesn't support duplicate keys; waybar's
   parser silently kept the second one and discarded the first. Merged
   into a single definition.
2. **Broken workspace click handler** — `"on-click": "hyprctl dispatch
   'hl.dsp.focus(...)'"` is not valid `hyprctl` syntax, so it likely
   errored silently on every click. Removed it — the `hyprland/workspaces`
   module already switches workspaces on click by default, so nothing is
   lost.
3. **Invalid CSS** — `.launcher-app` had `padding: 10 8px;`, missing a unit
   on `10`. Fixed to `10px 8px`.
4. **Duplicate/typo'd window-rewrite key** — both `"libreoffice"` and
   `"libreffice"` mapped to the same icon; the second was a typo and has
   been removed.


