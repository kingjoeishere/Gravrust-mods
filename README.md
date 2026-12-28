# Gravrust-mods

`.mod` files for any block based web game. Every mod has its own folder with the newest `.mod` file, an `icon.png`, numbered preview images (`1.png`, `2.png`, …) and a `map.png` that shows everything in one page.

![Gravrust-mods repository map](map.png)

> **Do not request mods that contain code or assets you do not own, or are not willing to make public.**

## Mods

| Mod | Version | Author | Folder | Mod file | Previews | Overview |
| --- | --- | --- | --- | --- | --- | --- |
| <img src="gravy-map/icon.png" width="36" alt=""> **Gravy Map** | 1.0.0 | Gravy | [`gravy-map/`](gravy-map) | [`Gravy-Map.mod`](gravy-map/Gravy-Map.mod) | `1.png` – `4.png` | [`map.png`](gravy-map/map.png) |
| <img src="impacted/icon.png" width="36" alt=""> **IMPACTED** | 4.9.1 | IMPACTED | [`impacted/`](impacted) | [`hack client demo.mod`](impacted/hack%20client%20demo.mod) | `1.png`, `2.png` | [`map.png`](impacted/map.png) |

### Gravy Map

Browser remake of Xaero's Minimap and Xaero's World Map. Block colours use the average of each block's top-face texture; mobs and players use head icons.

- In-game minimap with square or circle shapes, zoom, north lock or rotate, and entity radar with mob and player head icons.
- Full-screen world map with pan and zoom, waypoints, cave mode, chunk grid, slime chunks, light overlay and PNG export.
- Waypoints with sets, deathpoints, in-world pins, teleport, share and distance.
- Hotkeys: `M` world map, `U` waypoints, `Y` settings, `B` new waypoint, `Z` enlarge, `I` / `O` zoom.

[![Gravy Map overview](gravy-map/map.png)](gravy-map/map.png)

Previews: [`1.png`](gravy-map/1.png) minimap · [`2.png`](gravy-map/2.png) world map · [`3.png`](gravy-map/3.png) settings · [`4.png`](gravy-map/4.png) waypoint manager

### IMPACTED

Clean-room browser remake of Impact Client 4.9.1: 119 modules across 8 categories, with Impact-style ClickGUI, HUD, TabGUI, commands, friends, presets and keybinds.

- 119 modules: Combat (14), Render (26), Movement (30), Player (19), World (2), Misc (10), Exploit (12), Minigame (6).
- Impact-style ClickGUI with 8 panes, drag, search, module settings and keybinds. Press `RShift` or use `.gui`.
- HUD, TabGUI, arraylist, watermark, coords, radar, ESP, tracers, nametags, chams and X-Ray.
- 30 dot commands (`.help`), friends, presets and saved configs.

[![IMPACTED overview](impacted/map.png)](impacted/map.png)

Previews: [`1.png`](impacted/1.png) ClickGUI · [`2.png`](impacted/2.png) HUD and ESP

## Folder layout

```
Gravrust-mods/
├─ map.png                  # repository overview: every mod on one page
├─ README.md
├─ LICENSE
├─ gravy-map/
│  ├─ Gravy-Map.mod         # newest .mod file
│  ├─ icon.png              # 128×128 mod icon
│  ├─ 1.png … 4.png         # preview images
│  └─ map.png               # one-page overview
└─ impacted/
   ├─ hack client demo.mod  # newest .mod file
   ├─ icon.png              # 128×128 mod icon
   ├─ 1.png, 2.png          # preview images
   └─ map.png               # one-page overview
```

## Adding a mod

1. Make a folder from the mod name, for example `my-mod/`.
2. Add the newest `.mod` file.
3. Add `icon.png` (128×128 PNG).
4. Add preview images named `1.png`, `2.png`, `3.png`, …
5. Add `map.png` that shows the mod and its images in one page.
6. Open a pull request.

## Notes

- All mods are single, self-contained `.mod` files: format 4, API 4.1, JavaScript (`main.js`), full-trust.
- The repository is released under the [Unlicense](LICENSE). Each mod stays credited to its author.
