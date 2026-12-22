In original Kenshi, the world map is frozen the moment the game boots. Changing terrain height, roads, biomes, or weather regions meant replacing static files ahead of time (see [Replacing the world map and clearing vanilla content](Replacing-the-world-map-and-clearing-vanilla-content) and [Editing biomes and weather regions](Editing-biomes-and-weather-regions)).

[MeitouClient](https://meitou.kenshi.wiki) lets C# code mods reshape the world live while you are playing, right in front of the camera, with every active change saved per playthrough and synced automatically in multiplayer. While a game is running, a mod can:

- Raise hills, flatten ground for an outpost, or carve a walkable pass up an impassable cliff and watch characters path straight across it moments later.
- Dig inland below sea level (world height `100`) and watch water flood the valley, shoreline foam form, and characters start swimming, or raise new dry land out of the sea.
- Paint dirt trails, grass meadows, or cobble roads directly onto the ground and watch desert scrub and bushes clear along the path automatically.
- Turn dry desert into a rainy swamp mid-campaign: ground textures, trees and grass, sky lighting, falling rain, puddles, ambient audio, and roaming wildlife all switch over live.
- Revert any edit back to the original landscape instantly, or blend it back gradually over time.

These capabilities are available through `context.Terrain` (heightmaps, added in v0.26.1 / API 5) and `context.Maps` (ground paint, biomes, and areas, added in v0.27.0 / API 6). For general code-mod setup, see [Writing code mods](Writing-code-mods) and [Code mod hooks](Code-mod-hooks).

## How live patches work

Instead of overwriting Kenshi's base map files, a mod submits named rectangular overlays called patches (`TerrainPatch` and `MapPatch`).

Each patch has a string identifier that MeitouClient automatically prefixes with `<modId>/`, so different mods never overwrite one another. Submitting the same identifier updates that patch in place, overlapping patches stack with the later one winning, and removing a patch restores whatever sits underneath.

You are not restricted to rectangular edits either. Passing an optional boolean mask (`owned`) lets a patch carve a circle, winding river, curved road, or irregular clearing while leaving unmasked cells untouched so the base map or another mod's patch shows through.

Active changes are saved automatically per save in `meitou-terrain.dat` and `meitou-maps.dat` (neither file is written if no patches are active), restored on load, folded into the deterministic state hash, and replicated to connected clients in multiplayer.

## What updates automatically (and what stays fixed)

When a mod applies or removes a live patch, MeitouClient recalculates only the affected area rather than rebuilding the whole world:

- Drawn terrain meshes, ground textures, the baked material cache, global illumination, far terrain shadows, sky ambience, water parameters, and shorelines all refresh over the touched area.
- Loaded navmesh zones within 6 heightmap samples rebuild automatically, long-range routing (`CoarseRoute`) updates in the background, and ragdoll ground tiles refresh.
- Characters standing within 12 world units of the ground move vertically with terrain changes in the same tick (characters on building floors or in the air are left untouched; headless worlds without a heightmap reader do not move characters).
- Trees, grass, resource rocks, navmesh foliage obstacles, footsteps, dust surfaces, and foliage sound emitters re-lay themselves over touched zones when height, paint, or biomes change.
- Area changes update weather, fog, wind, ambience, music, area banners, weather particles, bird flocks, faction home territories, no-go zones, campaign targets, resource fields, and homeless patrols on the next tick.

A few things remain fixed at boot:

- Existing town buildings placed in level data at boot do not move vertically when terrain shifts underneath them.
- Static map props from `features.dat` stay where they were placed unless a mod clears them at boot.
- Existing loaded wild squads stay until their zone unloads, and faction nests stay where they were rolled from the base map.
- The 2D world map image (`GUI_Map.dds`) is loaded at boot rather than patched by `context.Maps`.

## Quick C# example

This snippet flattens a small clearing around a world coordinate and paints a dirt patch over it, then shows how to revert both (clamp `col0` and `row0` when editing near the edge of the map):

```csharp
// Flatten a 9x9 heightmap square around (worldX, worldZ)
int col0 = (int)MathF.Floor((worldX + 147456f) / 18f) - 4;
int row0 = (int)MathF.Floor((worldZ + 147456f) / 18f) - 4;
const int side = 9;

ushort targetRaw = (ushort)Math.Clamp(MathF.Round(targetHeight * 65535f / 9800f), 0, 65535);
ushort[] samples = new ushort[side * side];
Array.Fill(samples, targetRaw);

context.Terrain.Set(new TerrainPatch("clearing-height", col0, row0, side, side, samples));

// Paint dirt (B channel = 255 -> 0x00FF0000) over the same spot
int paintCol0 = (int)MathF.Floor((worldX + 147456f) / 36f) - 2;
int paintRow0 = (int)MathF.Floor((worldZ + 147456f) / 36f) - 2;
const int paintSide = 5;

uint[] dirt = new uint[paintSide * paintSide];
Array.Fill(dirt, 0x00FF0000u);

context.Maps.Set(new MapPatch(MapKind.Paint, "clearing-paint", paintCol0, paintRow0, paintSide, paintSide, dirt));
```

To undo both changes and bring back the original ground, grass, and bushes:

```csharp
context.Terrain.Remove("clearing-height");
context.Maps.Remove(MapKind.Paint, "clearing-paint");
```

## Practical tips from live testing

- One Kenshi world zone is 4,608 by 4,608 units, which divides cleanly into 256 terrain samples, 128 paint cells, 16 biome cells, and 1 area cell. Lining up multi-layer edits to zone multiples keeps ground shape, textures, foliage, and weather neatly aligned without staggered edges.
- When changing a region's biome or weather area live, give it a wide border. Patching only the immediate zones under the player lets neighboring vanilla regions bleed mist, lighting, or stray area banners across the horizon. Extending `MapKind.Area` several zones past the playable edge and giving `MapKind.Biome` a wider margin than the terrain patch keeps the atmosphere consistent.
- Use `ReadBaseSamples` to feather patch perimeters smoothly into the surrounding ground (or to blend edited terrain gradually back toward vanilla before calling `Remove`). Adjacent navmesh zones only link across a shared border where edge heights agree within `5.5` world units, so smooth borders keep characters from stalling while navmesh zones rebuild.
- Dipping inland terrain below world height `100` creates swimmable water and shoreline foam automatically, and raising it back above `100` turns it back into walkable ground.
- Terrain refreshes run on a background worker (`TerrainStreamer`) and only re-read the fine drawn window when a patch intersects it. Updating smaller feathered areas or streaming outer frontier chunks instead of rewriting a huge region in a single tick keeps frame times smooth.
- Heightmap patches store absolute 16-bit heights rather than relative offsets. Passing an `owned` boolean mask lets two mods edit different parts of the same terrain cell and remove their own patches without erasing each other.

## Swappable regions and alternate maps

Because all four map layers can be changed live and saved per playthrough, a mod can swap between distinct regions (separate islands, continents, or remote territories) inside a single save without relying on a seamless mid-walk wrap or hiding unloaded areas in unused corners of the map.

Unloaded regions live purely as lightweight data in memory and in the save file, not hidden somewhere else on the map. When the player triggers a region transition, the mod stashes the current region's buildings, stored items, and local squads into data, clears or replaces the active terrain, paint, biome, and area patches with the destination region's patches, and restores whatever belongs in the destination. If a region's base terrain comes from deterministic noise keyed by region or virtual chunk coordinates, unchanged ground never has to be saved on disk; save files only hold player terrain deltas, stashed structures, and stored items.

Two practical catches are worth planning for ahead of time:

- Clear static `features.dat` props inside the playable area at boot (and place your own props per region) so vanilla rocks do not linger across swapped regions.
- Because `context.Terrain.Set` takes effect on the next tick, snap teleported or newly placed characters to the target `HeightAt(x, z)` when arrival coincides with a large height change so they do not briefly drop onto the previous ground height.

## Current limits for seamless endless worlds

Swapping regions during a travel transition works well today. By contrast, a seamless mid-walk floating-origin wrap (quietly shifting the world under walking characters as they cross borders) still runs into a few engine boundaries that a pure code mod cannot solve on its own in stock MeitouClient:

- `ModFrame.CameraEye` and `ModFrame.CameraTarget` are read-only, so a mod cannot yet shift the camera on the exact same frame as a simulation wrap.
- Foliage placement (`FoliageWorld`), rain puddles and splashes (`WeatherSurfaces`), terrain cliff and ground texture coordinates, occlusion culling (`HizPyramid`), and temporal upscaling history all key off physical world coordinates. Shifting patched terrain across zones without engine-side origin offsets causes foliage to re-seed and blink and can briefly disturb occlusion and upscaler history.
- Moving a walking squad cleanly mid-stride requires shifting queued order waypoints and active path waypoints alongside the final destination. Because Kenshi lets players run multiple distant squads and bases at once, explicit region switching paired with lightweight abstract off-map simulation (and hibernating buildings while keeping their identifiers intact) fits the game far better than trying to keep distant regions physically loaded at the same time.
- The 2D world map screen (`GUI_Map.dds`) is fixed at boot, so a mod that swaps regions needs its own UI overlay if it wants the 2D map to match the active region.

## Technical reference

All grids share the same world origin: column `0` is at `X = -147456` and row `0` is at `Z = -147456`.

| Layer | Replaces | Grid size | Cell size | Samples per zone | Max patch side | Sample format |
| --- | --- | --- | --- | --- | --- | --- |
| `context.Terrain` | `fullmap.tif` | 16,385 x 16,385 | 18 units | 256 x 256 | 2,049 (`ModTerrain.MaxSide`) | Raw `ushort` (`height = raw * 9800 / 65535`, `WorldLayout.RawToHeight`) |
| `MapKind.Paint` | `new_overlay.X.Y.png` | 8,192 x 8,192 | 36 units | 128 x 128 | 2,048 | Little-endian `uint` RGBA (`R` in low byte): `R`/`G` grass, `B` dirt, `A` road |
| `MapKind.Biome` | `biomemap.png`, `blendMap.png`, `blendinfo.dat` | 1,024 x 1,024 | 288 units | 16 x 16 | 1,024 | Strength `0..255` for named `BIOMES` record (`MapPatch.MaxBiomeBytes` = 1,024 UTF-8 bytes) |
| `MapKind.Area` | `areasmap.tga` | 64 x 64 | 4,608 units | 1 x 1 | 64 | `BIOME_GROUP` color `0xRRGGBB` (`0` = unpainted) |

Additional API details:

- A world holds up to 4,096 active terrain patches (`ModTerrain.MaxPatches`) and up to 4,096 active patches per `MapKind` (`ModMaps.MaxPatches`) across all mods combined. Patch identifiers are at most 1,024 UTF-8 bytes (`GridPatch.MaxIdBytes`).
- `context.Terrain` provides `ReadSamples(column0, row0, columns, rows)`, `HeightAt(x, z)`, `ReadBaseSamples`, `BaseHeightAt`, `Ids`, and `Find` (returning unprefixed identifiers). `context.Maps` provides `Ids(kind)` and `Find(kind, id)`. `MapPatch` provides static helpers `GridSize(kind)`, `MaxSide(kind)`, `SampleSize(kind)`, and `ToSample(kind, x, z)` (clamped `(Column, Row)`).
- `Set` and `Remove` return `bool` (`false` before the first world starts) and apply on the next tick, or before the next frame while the game is paused. `MapKind.Biome` keeps the 5 heaviest biomes per cell and rebuilds the 3 by 3 slot-mask quadtrees automatically (unknown `BIOMES` identifiers paint nothing and log once). On reload, saved area patches apply as one change, so newly added sector ordering can differ slightly from multiple sequential edits in one continuous run.
- Terrain saves to `meitou-terrain.dat` (`MTRP` format 1) and maps save to `meitou-maps.dat` (`MMAP` format 1) at the root of the save folder. Active patches fold into the world state hash (`meitou-tools mod-check`) only while at least one patch is active. In multiplayer, both `TerrainPatches` and `MapPatches` replicate to clients (`ReplicaGround` publishes to `TerrainEditLayer.Shared`, and `NavStreamer.UpdateReplicaNav` streams the updated navmesh).

## Choosing between live patches and static map files

- Use static map files when replacing the whole continent permanently or when your mod also needs to work in original Kenshi.
- Use live patches when terrain, roads, water, biomes, weather, or swappable regions should change during a playthrough in response to player actions, base building, quests, or world states in MeitouClient.

## References

- [MeitouClient terrain patches design doc](https://github.com/VlcekM/MeitouClient/blob/master/docs/game/terrain-patches.md)
- [MeitouClient map patches design doc](https://github.com/VlcekM/MeitouClient/blob/master/docs/game/map-patches.md)
- [MeitouClient code-modding guide](https://github.com/VlcekM/MeitouClient/blob/master/docs/modding.md#terrain-patches)
