In Kenshi and [MeitouClient](https://meitou.kenshi.wiki), ground textures and foliage spawning depend on three files staying in sync: `biomemap.png` (flat 1024-by-1024 biome index colors, which drive foliage spawning), `blendinfo.dat` (the `KBI1` binary table and quadtrees listing up to five biomes per 2-by-2-zone cell across a 32-by-32 cell grid), and `blendMap.png` (`blendmap.png` in the base game: 1024-by-1024 per-pixel texture blend weights for those five slots). Region names, weather tables, and regional squad spawns come from a fourth file, `areasmap.tga` (256-by-256 uncompressed 24-bit TGA).

Historically, regenerating `blendinfo.dat` and `blendMap.png` required Lo-Fi Games' 2010 debug executable (`BiomeSplitter`), which depends on Visual Studio 2010 and Windows Software Development Kit 7.1 (`Msvcr100d.dll`). You can see the legacy workflow on [kenshi.wiki](https://kenshi.wiki/how-to-regenerate-blendmap-files).

## Kenshi Biome Map Editor

The [Kenshi Biome Map Editor](https://teppum.github.io/kenshi-biome-editor/) ([source repository](https://github.com/teppuM/kenshi-biome-editor), public domain under The Unlicense) replaces that pipeline with a zero-install browser tool. Everything runs locally inside your browser and none of your game files are uploaded anywhere. You can also download `index.html` from the repository and open it offline.

New to biome map editing? Open the built-in [Interactive Guide](https://teppum.github.io/kenshi-biome-editor/#guide) for a step-by-step walkthrough and live demo.

Exported mods work in both MeitouClient (which reads `RE_Kenshi.json` file rebinds natively and automatically invalidates its foliage and navigation caches when `blendinfo.dat`, `biomemap.png`, or `new_overlay` tiles change) and original Kenshi (with RE_Kenshi installed). For repainting biomes, ground paint, or areas at run time during a playthrough in MeitouClient, see [Live terraforming](Live-terraforming). If you are also replacing the terrain heightmap (`fullmap.tif`) or clearing vanilla world content, see [Replacing the world map and clearing vanilla content](Replacing-the-world-map-and-clearing-vanilla-content) and the companion [Kenshi World Map Tool](https://github.com/teppuM/kenshi-world-map-tool).

## Examples

The four before-and-after pairs below were captured at the exact same world coordinates, camera angle, and 11:00 in-game time in MeitouClient 0.24.3 from a single exported mod:

![Border Zone painted as Swamp](https://raw.githubusercontent.com/teppuM/kenshi-biome-editor/main/examples/trial_1_border_zone_to_swamp.png)

![Okran's Pride painted as Gut](https://raw.githubusercontent.com/teppuM/kenshi-biome-editor/main/examples/trial_2_okrans_pride_to_gut.png)

![Great Desert painted as an Okran's Pride oasis](https://raw.githubusercontent.com/teppuM/kenshi-biome-editor/main/examples/trial_3_great_desert_to_oasis.png)

![Three-biome smooth border blend](https://raw.githubusercontent.com/teppuM/kenshi-biome-editor/main/examples/trial_4_three_biome_blend.png)

Original Kenshi 1.0.65 with RE_Kenshi 0.3.5 (The Hub painted as Swamp using the exact files exported by the editor):

![The Hub painted as Swamp in original Kenshi 1.0.65 with RE_Kenshi 0.3.5](https://raw.githubusercontent.com/teppuM/kenshi-biome-editor/main/examples/trial_5_original_kenshi_rekenshi.png)

## Workflow

1. Open [https://teppum.github.io/kenshi-biome-editor/](https://teppum.github.io/kenshi-biome-editor/) and click **Open Kenshi Folder**, then choose your main `Kenshi` installation folder (the folder containing `data`). The editor reads `gamedata.base`, `Newwworld.mod`, `Dialogue.mod`, and `rebirth.mod` so you paint with named biomes and regions instead of raw hex codes. Click **Add Mod Files** if your mod adds custom biomes or regions.
2. On the **Biome Map (Foliage)** tab, paint directly with **Brush**, **Fill**, or **Pick** (with 30-step Undo/Redo, zoom, pan, and an optional `distant.png` terrain preview slider), or click **Import Map Image** (or drag and drop) to load a `biomemap.png` painted in GIMP, Krita, Aseprite, or Photoshop. Keep the 32-by-32 cell grid visible to watch the five-biome-per-cell limit (cells over five biomes highlight in red, and can either be repainted or handled with **Auto-fix cells over 5 biomes on export**).
3. Switch to the **Region Map (Weather)** tab if you also want to edit `areasmap.tga` for named regions, weather schedules, and regional spawns.
4. To add a brand-new custom biome instead of reusing a vanilla one, create or duplicate a `BIOMES` record in the Forgotten Construction Set with a unique `index` color (the editor's Interactive Guide includes a one-click generator for guaranteed unused colors, with **Pick Another Color** and **Add to Palette Now**), load your `.mod` file via **Add Mod Files**, paint it on the map, and export.
5. Enter your mod's folder name, choose **Crisp (matches vanilla hard borders)** or **Smooth (1-pixel soft border blend)** (default), leave **Include areasmap.tga if edited** checked if you modified regions, and click **Export Mod ZIP** (or **Save Directly to Mod Folder** in Chrome and Edge).
6. Place the exported folder inside `Kenshi/mods/<YourModName>/`, ensure a matching `<YourModName>.mod` file exists inside it, and enable the mod in MeitouClient (or in original Kenshi with RE_Kenshi installed).

## What gets exported

- `newland/land/blendinfo.dat`: compiled `KBI1` binary slot table and quadtrees.
- `newland/land/overlaymaps/biomemap.png`: flat 1024-by-1024 biome index map.
- `newland/land/overlaymaps/blendMap.png`: 1024-by-1024 per-pixel blend weights.
- `newland/land/overlaymaps/areasmap.tga`: 256-by-256 uncompressed 24-bit region and weather map (included when **Include areasmap.tga if edited** is checked and the region map has been edited).
- `RE_Kenshi.json`: file rebinds covering all four `blendinfo.dat` path spellings used by original Kenshi (RE_Kenshi) and MeitouClient (`./data/newland//land/blendinfo.dat`, `data\newland/land\blendinfo.dat`, `./data/newland/land/blendinfo.dat`, and `data/newland/land/blendinfo.dat`).
- `README.txt`: short installation instructions generated with your mod name.