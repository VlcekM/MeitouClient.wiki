Building a custom world map or clean-slate terrain mod for Kenshi and MeitouClient requires replacing or clearing several layers that sit on top of the base game: the terrain heightmap (`fullmap.tif`), all vanilla placed buildings and roads across the four base `leveldata` layers (`data/newland/leveldata/`, `Newwworld`, `Dialogue`, and `rebirth`), vanilla town placements, static map features (`features.dat`), placed fog volumes (`fogfeatures.dat`), and road paint baked into the ground overlay tiles (`new_overlay.*.png`).

## Kenshi World Map Tool

The [Kenshi World Map Tool](https://github.com/teppuM/kenshi-world-map-tool) ([Windows releases](https://github.com/teppuM/kenshi-world-map-tool/releases), public domain under The Unlicense) is a standalone Windows desktop utility that generates a clean-slate world mod folder without modifying your base Kenshi installation. Prebuilt releases ship as a single self-contained Windows executable and require no separate runtime.

For painting biomes (`biomemap.png`), blend maps (`blendinfo.dat` and `blendMap.png`), and weather regions (`areasmap.tga`) on top of your custom terrain, pair it with the companion browser tool documented on [Editing biomes and weather regions](Editing-biomes-and-weather-regions). Both tools merge their entries into the same `RE_Kenshi.json` file without overwriting each other. For reshaping terrain height, ground paint, biomes, and areas at run time during a playthrough in MeitouClient, see [Live terraforming](Live-terraforming).

![Kenshi World Map Tool window](https://raw.githubusercontent.com/teppuM/kenshi-world-map-tool/main/examples/tool_window.png)

## Examples

Both before-and-after pairs below were captured at the exact same world coordinates and camera angle in MeitouClient:

![The Hub before and after clearing vanilla buildings, roads, map features, and replacing fullmap.tif with a custom 16-bit heightmap](https://raw.githubusercontent.com/teppuM/kenshi-world-map-tool/main/examples/heightmap_before_after.jpg)

![Vanilla town and road paint cleared to bare terrain while keeping the original terrain shape](https://raw.githubusercontent.com/teppuM/kenshi-world-map-tool/main/examples/town_clear_before_after.jpg)

## Options

Every step is controlled by a checkbox so you can run only the parts your mod needs:

- Clear vanilla placed buildings (checked by default): reads all four base `leveldata` layers and writes clearing overrides for all 13,049 vanilla buildings across 453 `.zone` files.
- Clear vanilla road records (checked by default): removes all 2,109 vanilla road records in `leveldata/leveldata.level`.
- Clear vanilla town placements (unchecked by default): removes all 304 vanilla town placements in `leveldata/leveldata.level`. See the compatibility note below before enabling this for original Kenshi.
- Clear vanilla map features (checked by default): writes an empty `MF01` `features.dat` (32,776 bytes) to clear vanilla rocks, wrecks, and static world props.
- Clear vanilla placed fog volumes (checked by default): writes an empty `FF02` `fogfeatures.dat` (8 bytes) to clear vanilla placed fog volumes.
- Strip road paint from ground overlays (checked by default): scans all 64 `new_overlay.X.Y.png` tiles as raw non-premultiplied RGBA, zeroes the alpha (road) channel while leaving the red and green (grass), and blue (dirt) channels byte-for-byte untouched, and writes only the tiles that actually contained road paint.
- Replace terrain heightmap (unchecked by default): reads a 16-bit PNG, 8-bit PNG, or uncompressed 16-bit grayscale TIFF of any resolution, streams a valid 16385-by-16385 uncompressed 16-bit little-endian grayscale `fullmap.tif` in 64-row bands to keep memory usage low, and writes or merges the `RE_Kenshi.json` heightmap file rebinds.
- Write empty `<ModName>.mod` file if missing (checked by default): creates an empty version 16 `.mod` file if one does not already exist so the launcher lists the mod, while leaving an existing `.mod` file untouched.

## Workflow

1. Download the latest executable from the [Kenshi World Map Tool releases](https://github.com/teppuM/kenshi-world-map-tool/releases) (or build from source on Windows with the .NET 11 SDK).
2. Open the tool and confirm the Kenshi folder path (the tool automatically checks common Steam library locations for `data/newland/land`).
3. Enter your mod folder name (the output path defaults to `Kenshi/mods/<ModName>`). If you build to a different output folder, rename the folder to match your mod name when copying it into `Kenshi/mods` so the `.mod` filename and `RE_Kenshi.json` paths match.
4. Select the clearing steps you want. To replace the terrain, check "Replace terrain heightmap" and browse to your source heightmap image (16-bit PNG, 8-bit PNG, or uncompressed 16-bit grayscale TIFF).
5. Click "Build World Mod" and wait for the log to finish.
6. Enable the mod in MeitouClient (or in original Kenshi with RE_Kenshi installed). If you also edited biomes or weather regions with the [Kenshi Biome Map Editor](https://teppum.github.io/kenshi-biome-editor/), export them into the same mod folder; `RE_Kenshi.json` rebinds merge cleanly.

## What gets written

Depending on the options you enable, the tool writes into `Kenshi/mods/<YourModName>/`:

- `leveldata/zone.*.zone`: clearing overrides for vanilla placed buildings.
- `leveldata/leveldata.level`: clearing overrides for vanilla roads and, when checked, vanilla town placements.
- `newland/land/textures/features.dat`: empty 32,776-byte `MF01` map features table.
- `newland/land/textures/fogfeatures.dat`: empty 8-byte `FF02` fog volumes table.
- `newland/land/overlaymaps/new_overlay.X.Y.png`: road-stripped ground overlay tiles (only tiles that had road paint).
- `fullmap.tif`: 16385-by-16385 uncompressed 16-bit little-endian grayscale terrain heightmap.
- `RE_Kenshi.json` (written only when replacing `fullmap.tif`): `FileRebinds` entries mapping all path spellings of `fullmap.tif` used by both MeitouClient and original Kenshi (RE_Kenshi), preserving any existing rebinds already in the file.
- `<YourModName>.mod`: empty version 16 mod file (only created if missing).

## Compatibility notes

- In MeitouClient, all options work natively, including `fullmap.tif` rebinds through `RE_Kenshi.json` (terrain and foliage caches automatically stamp the resolved file), `features.dat` and `fogfeatures.dat` overrides in `newland/land/textures/` (the `Landscape` resource group; copies in `newland/land/` are ignored by both games), and clearing all 304 vanilla town placements.
- In original Kenshi with RE_Kenshi, clearing vanilla buildings, roads, map features, fog volumes, road paint, and replacing `fullmap.tif` via `RE_Kenshi.json` all run cleanly. Enabling "Clear vanilla town placements" crashes original Kenshi if you start a vanilla town-based game start (such as Wanderer, which spawns in The Hub) or load an existing save whose buildings reference removed towns; use that option in original Kenshi only with a mod that provides its own start position (`force start pos = true`) or custom town.
