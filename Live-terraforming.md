In original Kenshi, changing terrain height, ground paint, biomes, or region areas requires replacing static map files ahead of time (see [Replacing the world map and clearing vanilla content](Replacing-the-world-map-and-clearing-vanilla-content) and [Editing biomes and weather regions](Editing-biomes-and-weather-regions)). [MeitouClient](https://meitou.kenshi.wiki) adds a runtime patch layer for C# code mods so a mod can reshape the ground and repaint world maps while the game is running, with all changes stored per save.

- Terrain heightmap patches (`context.Terrain`, API 5) shipped in MeitouClient v0.26.1.
- World map patches (`context.Maps`, API 6) for ground paint, biomes, and areas shipped in MeitouClient v0.27.0.

Both layers are built into the engine's deterministic command queue, save system, and multiplayer replication. For general code-mod setup, see [Writing code mods](Writing-code-mods) and [Code mod hooks](Code-mod-hooks).

## How the patch model works

Every terrain or map edit is submitted as an immutable rectangular patch (`TerrainPatch` or `MapPatch`) with a string identifier (at most 1,024 UTF-8 bytes, `GridPatch.MaxIdBytes`).

- MeitouClient prefixes each patch identifier with your mod's identifier (`<modId>/`) so mods do not collide. Setting an identifier that already exists replaces that patch in place. When two patches overlap on the same sample, the later one wins.
- Passing an optional `owned` boolean mask (`ReadOnlySpan<bool>`) lets a patch cover an irregular shape (such as a circle, road, or river) while letting underlying patches or the base map show through on unowned cells.
- `Set` and `Remove` return `bool` (`false` before the first world starts) and queue simulation commands that apply on the next tick, or before the next frame while the game is paused.
- Active terrain patches are saved automatically in `meitou-terrain.dat` (`MTRP` format 1), and active map patches in `meitou-maps.dat` (`MMAP` format 1), at the root of the save folder (neither file is written if no patches are active). Reloading a save restores its patches automatically, so a mod can query `Ids` and `Find` (which return unprefixed ids) instead of duplicating patch data in its own save file.
- Active patches are folded into the world state hash (only while at least one patch is active), so mods using them remain compatible with deterministic simulation checks (`meitou-tools mod-check`).
- In multiplayer, both `TerrainPatches` and `MapPatches` are publicly replicated to connected clients, where `ReplicaGround` publishes them to `TerrainEditLayer.Shared` and `NavStreamer.UpdateReplicaNav` streams the updated navmesh.

All grids share the same world origin: column `0` is at world `X = -147456` and row `0` is at world `Z = -147456`.

## Reshaping terrain height (`context.Terrain`)

`context.Terrain` patches raw `ushort` samples on `fullmap.tif`'s 16,385 by 16,385 heightmap grid (18 world units between samples). Raw values convert to world height by `height = raw * 9800 / 65535` (`WorldLayout.RawToHeight`).

- A single patch can span up to 2,049 samples per side (`ModTerrain.MaxSide`), and a world holds up to 4,096 active terrain patches across all mods combined (`ModTerrain.MaxPatches`).
- Use `ReadSamples(column0, row0, columns, rows)` and `HeightAt(x, z)` to read the current patched ground, or `ReadBaseSamples` and `BaseHeightAt` to read the unpatched base heightmap.
- Queue changes with `context.Terrain.Set(new TerrainPatch(id, col0, row0, cols, rows, raw, owned))` and revert them with `context.Terrain.Remove(id)`.

### What updates automatically

When a terrain patch is applied or removed, MeitouClient recalculates only the affected rectangles:

- Loaded navmesh zones within 6 heightmap samples of the change rebuild automatically, and affected long-range routing (`CoarseRoute`) cells update in the background.
- Drawn terrain meshes, the baked material cache, global illumination grid, shore field, and far terrain shadows refresh over the changed area.
- Ragdoll ground tiles of the older ground generation rebuild.
- Placed foliage (including resource rocks) in touched zones is re-laid onto the new ground height.
- Characters standing within 12 world units of the ground move vertically with the terrain change in the same tick (in headless worlds without a heightmap reader, characters do not move). Characters on building floors or in the air are left untouched.

### What stays fixed

Level-data buildings placed at boot are not moved by terrain patches, and base foliage placement rules remain tied to the underlying layout rules unless you also apply a paint or biome patch.

## Repainting ground, biomes, and areas (`context.Maps`)

`context.Maps` patches three world maps through `MapKind`, with up to 4,096 active patches per map kind (`ModMaps.MaxPatches`):

| `MapKind` | Replaces | Grid size | Cell size | Max patch side | Sample format |
| --- | --- | --- | --- | --- | --- |
| `Paint` | `new_overlay.X.Y.png` | 8,192 x 8,192 | 36 units | 2,048 | Little-endian `uint` RGBA (`R` in low byte): `R` and `G` grass, `B` dirt, `A` road |
| `Biome` | `biomemap.png`, `blendMap.png`, `blendinfo.dat` | 1,024 x 1,024 | 288 units | 1,024 | Strength `0..255` for the `BIOMES` record named in the patch's `biome` parameter (at most 1,024 UTF-8 bytes, `MapPatch.MaxBiomeBytes`) |
| `Area` | `areasmap.tga` | 64 x 64 (1 per zone) | 4,608 units | 64 | `BIOME_GROUP` color `0xRRGGBB` (`0` = unpainted) |

`MapPatch` also provides static helpers: `GridSize(kind)`, `MaxSide(kind)`, `SampleSize(kind)`, and `ToSample(kind, x, z)` (which converts world coordinates to a clamped `(Column, Row)` tuple).

Queue changes with `context.Maps.Set(new MapPatch(kind, id, col0, row0, cols, rows, samples, owned, biome))` and remove them with `context.Maps.Remove(kind, id)`. Inspect active patches with `context.Maps.Ids(kind)` and `context.Maps.Find(kind, id)`.

### What updates for each map kind

- `MapKind.Paint` re-cuts ground textures and rebakes the material cache over the changed cells, updates footstep and dust surfaces, and re-places foliage, navmesh foliage obstacles, resource rocks, and foliage sound emitters in reached zones.
- `MapKind.Biome` blends the painted `BIOMES` record into the affected cells, keeping the 5 heaviest biomes per cell and rebuilding the 3 by 3 slot-mask quadtrees automatically. Terrain textures, material cache, terrain-mode rocks and features, sky ambient maps, water parameters, foliage, navmesh obstacles, resource rocks, and footsteps all follow. An unknown `BIOMES` identifier paints nothing and is logged once.
- `MapKind.Area` takes effect over the `BIOME_GROUP` map on the next tick. Weather regions, fog, wind, ambience, music, area banners, weather particles, bird flocks, faction home territories, no-go zones, campaign targets, resource fields, and homeless patrols all read the patched area. Existing loaded wild squads stay until their zone unloads, and faction nests remain where they were rolled from the base map. On load, saved area patches apply as one change, so newly added sector ordering can differ slightly from a continuous session with multiple sequential edits.

## Minimal C# example

The snippet below flattens a small square around a world coordinate and paints a dirt clearing over the same spot (clamp `col0` and `row0` if calling near the world edge):

```csharp
// Convert world coordinates to heightmap grid (18 units per sample)
int col0 = (int)MathF.Floor((worldX + 147456f) / 18f) - 4;
int row0 = (int)MathF.Floor((worldZ + 147456f) / 18f) - 4;
const int side = 9;

ushort targetRaw = (ushort)Math.Clamp(MathF.Round(targetHeight * 65535f / 9800f), 0, 65535);
ushort[] samples = new ushort[side * side];
Array.Fill(samples, targetRaw);

context.Terrain.Set(new TerrainPatch("clearing-height", col0, row0, side, side, samples));

// Paint dirt (B channel = 255 -> 0x00FF0000) on the 36-unit overlay grid
int paintCol0 = (int)MathF.Floor((worldX + 147456f) / 36f) - 2;
int paintRow0 = (int)MathF.Floor((worldZ + 147456f) / 36f) - 2;
const int paintSide = 5;

uint[] dirt = new uint[paintSide * paintSide];
Array.Fill(dirt, 0x00FF0000u);

context.Maps.Set(new MapPatch(MapKind.Paint, "clearing-paint", paintCol0, paintRow0, paintSide, paintSide, dirt));
```

To undo both changes and restore the original ground and surface paint:

```csharp
context.Terrain.Remove("clearing-height");
context.Maps.Remove(MapKind.Paint, "clearing-paint");
```

## Choosing between live patches and static map files

- Use static map files when you are replacing the whole continent or building a permanent world overhaul that should also work in original Kenshi.
- Use live patches when terrain, roads, biomes, or weather regions should change during a playthrough in response to player actions, base building, quests, or world states in MeitouClient.

## References

- [MeitouClient terrain patches design doc](https://github.com/VlcekM/MeitouClient/blob/master/docs/game/terrain-patches.md)
- [MeitouClient map patches design doc](https://github.com/VlcekM/MeitouClient/blob/master/docs/game/map-patches.md)
- [MeitouClient code-modding guide](https://github.com/VlcekM/MeitouClient/blob/master/docs/modding.md#terrain-patches)