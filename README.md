![Tilemap Auto-Tiler demo — painting a 47-tile blob tileset with live auto-tiling and the bitmask debug overlay](demo.gif)

# Tilemap Auto-Tiler Lite — Free Online 47-Tile Blob & 16-Tile Cardinal Auto-Tile Tester

**▶ Play the live demo: https://junwen0521.github.io/tilemap-autotiler-lite/**

Tilemap Auto-Tiler Lite is a free, single-file browser tool for checking how a tileset auto-tiles **before** you wire it into an engine. Paint on a live grid and every cell re-resolves its neighbors instantly, so you can see corners, edges, inner corners and isolated tiles exactly as your bitmask mapping produces them.

- **47-tile Blob (3x3 minimal)** and **16-tile Cardinal (4-bit)** auto-tiling.
- **Two built-in sample tilesets**: Grass/Dirt 47-Blob and Stone Dungeon 47-Blob.
- **Bring your own sprite sheet**: drop a PNG/WebP/JPEG tileset, set tile size, margin/spacing and layout (7x7 blob, 12x4 blob, 4x4 cardinal), then auto-map it to slots.
- **Live paintable grid**: 1x1 brush, 3x3 brush, erase, flood fill, undo/redo, and Island / Dungeon / Fill All / Clear test patterns.
- **Bitmask Debug Overlay**: shows the resolved neighbor bitmask on every painted cell.
- **Visual Slot Inspector / Remapper**: pick any bitmask slot and click a tile on the sheet to reassign it.
- **Bitmask Reference PNG export (free)**: a labeled sheet of every slot with its index and bitmask value.

Everything runs locally in your browser. Your tilesets are never uploaded.

## Quick start

1. Open the [live demo](https://junwen0521.github.io/tilemap-autotiler-lite/).
2. Click **Load Grass 47-Blob** or **Load Dungeon 47-Blob**, or drop your own tileset.
3. Paint with the mouse (left-click paints, right-click erases) or try the **Island** / **Dungeon** patterns.
4. Turn on **Bitmask** in the toolbar to see the neighbor mask for each cell.
5. Click **Bitmask Sheet PNG** to download the free reference sheet.

## Free Online Lite vs. Full Version

| | **Free Online Lite** | **Full Version ($3.99)** |
|---|---|---|
| Where it runs | Browser (this GitHub Pages demo) | Unity 2022.3 LTS / Unity 6 Editor package + offline single-file HTML5 app |
| 47-tile Blob & 16-tile Cardinal auto-tiling | Yes | Yes |
| Grass/Dirt & Stone Dungeon sample tilesets | Yes | Yes |
| Custom sprite sheet upload & slot remapping | Yes | Yes |
| Live paintable grid (brushes, flood fill, undo/redo, patterns) | Yes | Yes |
| Bitmask Debug Overlay & Slot Inspector | Yes | Yes |
| Bitmask Reference PNG export | Yes | Yes |
| Unity AutoTile (zero-dependency `TileBase`) asset | Preview only | Yes |
| Unity RuleTile export (for 2D Tilemap Extras) | — | Yes |
| Godot 4 `.tres` TileSet export (terrain peering bits) | Preview only | Yes |
| Tiled `.tsx` export (Wang set) | Preview only | Yes |
| Unity `.json` mapping export | Preview only | Yes |
| Works offline as a local HTML file | — | Yes |
| Price | Free | [$3.99 on Gumroad](https://wuyoung.gumroad.com/l/tilemap-autotiler) |

**Get the full version:** [Tilemap Auto-Tiler & Rule-Tile Generator on Gumroad ($3.99)](https://wuyoung.gumroad.com/l/tilemap-autotiler)

## Disclosure

- The built-in Grass/Dirt and Stone Dungeon sample tilesets are generated procedurally by the app.
- Parts of the code and documentation were written with AI assistance and then reviewed and tested.

## Links

- Live demo: https://junwen0521.github.io/tilemap-autotiler-lite/
- Full version on Gumroad: https://wuyoung.gumroad.com/l/tilemap-autotiler
