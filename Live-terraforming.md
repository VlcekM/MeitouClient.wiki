In original Kenshi, the world map is frozen the moment the game boots. Changing terrain height, roads, biomes, or weather regions meant replacing static files ahead of time (see [Replacing the world map and clearing vanilla content](Replacing-the-world-map-and-clearing-vanilla-content) and [Editing biomes and weather regions](Editing-biomes-and-weather-regions)).

[MeitouClient](https://meitou.kenshi.wiki) lets C# code mods reshape the world live while you are playing, right in front of the camera, with every active change saved per playthrough and synced automatically in multiplayer. While a game is running, a mod can:

- Raise hills, flatten ground for an outpost, or carve a walkable pass up an impassable cliff and watch characters path straight across it moments later.
- Dig inland below sea level (world height `100`) and watch water flood the valley, shoreline foam form, and characters start swimming, or raise new dry land out of the sea.
- Paint dirt trails, grass meadows, or cobble roads directly onto the ground and watch desert scrub and bushes clear along the path automatically.
- Turn dry desert into a rainy swamp mid-campaign: ground textures, trees and grass, sky lighting, falling rain, puddles, ambient audio, and roaming wildlife all switch over live.
- Suppress vanilla buildings, towns, and static map props per zone on the fly, and bring them back intact whenever the patch is removed.
- Stream in new regions or expand beyond the vanilla continent smoothly by shifting the virtual world origin with the camera, sliding live squads and bases cleanly, and hibernating off-map player outposts with their stored items and IDs intact across saves.
- Revert any edit back to the original landscape instantly, or blend it back gradually over time.

These capabilities are available through `context.Terrain` (heightmaps, added in v0.26.1 / API 5), `context.Maps` (ground paint, biomes, and areas, added in v0.27.0 / API 6), and the world-streaming hooks (`MapKind.Clear`, virtual zone origin shifts, building hibernation, and `WorldShift`, added in v0.47.0; set `gameVersion` in `meitou.json` when relying on v0.47.0+ features). For general code-mod setup, see [Writing code mods](Writing-code-mods) and [Code mod hooks](Code-mod-hooks).

## How live patches work

Instead of overwriting Kenshi's base map files, a mod submits named rectangular overlays called patches (`TerrainPatch` and `MapPatch`).

Each patch has a string identifier that MeitouClient automatically prefixes with `<modId>/`, so different mods never overwrite one another. Submitting the same identifier updates that patch in place, overlapping patches stack with the later one winning (except `MapKind.Clear`, where active patches combine by bitwise OR so separate mods clearing different layers never erase each other's flags), and removing a patch restores whatever sits underneath.

You are not restricted to rectangular edits either. Passing an optional boolean mask (`owned`) lets a patch carve a circle, winding river, curved road, or irregular clearing while leaving unmasked cells untouched so the base map or another mod's patch shows through.

Active changes are saved automatically per save in `meitou-terrain.dat` and `meitou-maps.dat` (neither file is written if no patches are active and the virtual zone origin is `(0, 0)`), restored on load, folded into the deterministic state hash, and replicated to connected clients in multiplayer.

## What updates automatically (and what stays fixed)

When a mod applies or removes a live patch, MeitouClient recalculates only the affected area rather than rebuilding the whole world:

- Drawn terrain meshes, ground textures, the baked material cache, global illumination, far terrain shadows, sky ambience, water parameters, and shorelines all refresh over the touched area.
- Loaded navmesh zones within 6 heightmap samples rebuild automatically, long-range routing (`CoarseRoute`) updates in the background, and ragdoll ground tiles refresh.
- Characters standing within 12 world units of the ground move vertically with terrain changes in the same tick (characters on building floors or in the air are left untouched; headless worlds without a heightmap reader do not move characters).
- Trees, grass, resource rocks, navmesh foliage obstacles, footsteps, dust surfaces, and foliage sound emitters re-lay themselves over touched zones when height, paint, or biomes change.
- Area changes update weather, fog, wind, ambience, music, area banners, weather particles, bird flocks, faction home territories, no-go zones, campaign targets, resource fields, and homeless patrols on the next tick.
- `MapKind.Clear` patches suppress boot-time static content per zone live: `MapPatch.ClearFeatures` hides `features.dat` rocks, wrecks, floors, navmesh geometry, and ragdoll collision, while `MapPatch.ClearBuildings` suppresses boot-time `leveldata` buildings, distant town impostors, fixed building footprints, navmesh and ragdoll building geometry, town resident spawns (unloading active towns cleanly into stored platoons without wiping them), and unloaded saved platoons in cleared zones while keeping player-built runtime buildings intact. Removing the patch restores everything underneath.

A few things remain fixed at boot:

- Existing vanilla town buildings placed in level data at boot do not move vertically when terrain shifts underneath them (use `MapKind.Clear` with `MapPatch.ClearBuildings` if you want to suppress a vanilla town while reshaping its zones).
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

## Expanding the world and streaming regions (v0.47.0+)

Starting in MeitouClient v0.47.0, four built-in engine hooks work alongside terrain and map patches so code mods can add large new regions next to the vanilla continent, swap between separate territories inside one save, or stream an open floating-origin world without Harmony patches or hiding unloaded areas in unused corners of the map.

### 1. Clear vanilla content per zone (`MapKind.Clear`)

Submit a `MapPatch` with `MapKind.Clear` on the 64 by 64 zone grid using `MapPatch.ClearFeatures` (`1`), `MapPatch.ClearBuildings` (`2`), or `MapPatch.ClearAll` (`3`). This lets a mod temporarily clear vanilla towns, residents, and `features.dat` props over the zones it wants to reuse for a new region, then restore the original Kenshi towns and props intact when the player returns by removing the clear patch. Because clear patches combine by bitwise OR across mods, one mod clearing rocks will never undo another mod's building clear in the same zone.

### 2. Shift the virtual zone origin and camera together (`context.Maps.SetOrigin`)

Procedural foliage seeds, grass placement, terrain and cliff shader coordinates, and weather puddle noise normally key off physical world coordinates. When a mod shifts terrain across physical zones so a player can keep walking across an expanded region, calling `context.Maps.SetOrigin(zoneX, zoneZ, cameraShiftX, cameraShiftZ)` offsets those world-space systems by whole zones so overlapping foliage and grass GPU slots slide in place instead of blinking or re-seeding, and terrain and puddle patterns stay visually continuous.

Passing `cameraShiftX` and `cameraShiftZ` (in world units) holds back simulation tick-ahead until the shifted frame lands and moves the camera atomically on the exact same frame as the wrap, keeping occlusion culling (`HizPyramid`) and temporal upscaling history clean. Read the active virtual origin at any time with `context.Maps.Origin`.

### 3. Slide live squads, buildings, and items (`WorldShift.ShiftCoordinates`)

From a serial simulation phase, call `WorldShift.ShiftCoordinates(world, deltaXz, groundHeight, shiftBuilding, shiftUnloadedPlatoons)` to shift live world coordinates together in one step:

- Non-hibernated player buildings, their machines, fixtures, and non-twin, non-hibernated outposts shift together (pass a `shiftBuilding` predicate to shift only selected buildings).
- Living characters shift in both hot buffers while keeping active walking paths, road routes, and queued orders aligned and invalidating stale in-flight async path replies so walking squads keep striding without stalling.
- Squads, loaded platoons (plus unloaded platoons when `shiftUnloadedPlatoons: true`), and loose ground items shift together.
- Pass `groundHeight: null` to preserve vertical `Y` coordinates (important when characters may be standing on upper building floors), or supply a height callback to snap shifted characters and outpost centers to the new terrain elevation.
- To shift a character's queued move points on their own without shifting the whole world, call `cold.OrderQueue.ShiftPoints(delta3)`.

### 4. Hibernate off-map player outposts (`BuildingRegistry.SetHibernated`)

When the player leaves a region or scrolls an outpost outside the active window, park its player buildings with `world.Buildings.SetHibernated(world, site, hibernated: true)` instead of destroying and recreating them. Hibernated buildings keep their exact `Id`, `Town`, `Parent`, and machine or container contents across saves (`meitou hibernated` and `meitou hibernated y`, written only while true), while stepping out of rendering, navmesh, fixtures, power grids, crafting, build gizmos, and shops.

When every non-destroyed building in an outpost is hibernated (`world.Buildings.IsTownHibernated(townNumber)`), the outpost hides from the outpost panel and refitting while staying intact in `world.Buildings.Towns`. When the player returns to that region, call `world.Buildings.SetHibernated(world, site, hibernated: false, position: newPos)` to wake each building back into the live world at its current physical coordinates (updating its machine and fixtures automatically). Check `world.Buildings.HasHibernated` for a fast zero-cost check when no buildings are hibernated.

### Example: clearing zones, hibernating a camp, and shifting cleanly

```csharp
// 1. Suppress vanilla buildings and features across a 3x3 zone block (host thread)
uint[] clearAll = new uint[9];
Array.Fill(clearAll, MapPatch.ClearAll);
context.Maps.Set(new MapPatch(MapKind.Clear, "frontier-clear", zoneX0, zoneZ0, 3, 3, clearAll));

// 2. Shift virtual zone origin by (+1, 0) zones while moving the camera back by one zone (-4608, 0)
const float zoneSize = 4608f;
var (curVx, curVz) = context.Maps.Origin;
context.Maps.SetOrigin(curVx + 1, curVz, -zoneSize, 0f);

// 3. Inside your tick system's serial phase: hibernate an out-of-window building and shift live entities
world.Buildings.SetHibernated(world, farSite, hibernated: true);
WorldShift.ShiftCoordinates(world, new Vector2(-zoneSize, 0f), groundHeight: null);

// Later, when the player returns to that region, wake the building at its new physical position
world.Buildings.SetHibernated(world, farSite, hibernated: false, position: restoredPos);
```

### Design tradeoffs to plan for

- Kenshi lets players split squads across distant towns and run multiple bases at once, and in multiplayer different players can stand on opposite sides of the continent. A floating-origin wrap shifts the physical world around one active focal area at a time, so for large world expansions alongside the vanilla continent (such as adding a new landmass past the edge of the map), pairing region transitions or border crossings with `MapKind.Clear`, hibernated outposts, and lightweight off-map simulation fits Kenshi better than trying to keep distant regions physically loaded simultaneously.
- Unloaded regions can live purely as lightweight data in memory and in `IModSaveData` rather than occupying corners of the physical map. If a region's base terrain comes from deterministic noise or external heightmap tiles keyed by virtual coordinates, save files only need to store player terrain deltas, hibernated or stashed structures, and region state.
- The 2D world map background (`GUI_Map.dds`) is still fixed at boot. Pair `AddMapMarkers`, `AddMapMarkerFilter`, and `AddMapInput` (or a custom UI overlay) when you want the world map screen to display an expanded or swapped region.
- Because `context.Terrain.Set` applies on the next tick, snap teleported or arriving characters to the destination `HeightAt(x, z)` when a transition changes elevation sharply, and leave `groundHeight` as `null` in `WorldShift.ShiftCoordinates` whenever characters might be standing on upper building floors.

## Technical reference

All grids share the same world origin: column `0` is at `X = -147456` and row `0` is at `Z = -147456`.

| Layer | Replaces | Grid size | Cell size | Samples per zone | Max patch side | Sample format |
| --- | --- | --- | --- | --- | --- | --- |
| `context.Terrain` | `fullmap.tif` | 16,385 x 16,385 | 18 units | 256 x 256 | 2,049 (`ModTerrain.MaxSide`) | Raw `ushort` (`height = raw * 9800 / 65535`, `WorldLayout.RawToHeight`) |
| `MapKind.Paint` | `new_overlay.X.Y.png` | 8,192 x 8,192 | 36 units | 128 x 128 | 2,048 | Little-endian `uint` RGBA (`R` in low byte): `R`/`G` grass, `B` dirt, `A` road |
| `MapKind.Biome` | `biomemap.png`, `blendMap.png`, `blendinfo.dat` | 1,024 x 1,024 | 288 units | 16 x 16 | 1,024 | Strength `0..255` for named `BIOMES` record (`MapPatch.MaxBiomeBytes` = 1,024 UTF-8 bytes) |
| `MapKind.Area` | `areasmap.tga` | 64 x 64 | 4,608 units | 1 x 1 | 64 | `BIOME_GROUP` color `0xRRGGBB` (`0` = unpainted) |
| `MapKind.Clear` | Boot static content (v0.47.0+) | 64 x 64 | 4,608 units | 1 x 1 | 64 | Bitmask composed by bitwise OR: `ClearNone` (`0`), `ClearFeatures` (`1`), `ClearBuildings` (`2`), `ClearAll` (`3`) |

Additional API details:

- A world holds up to 4,096 active terrain patches (`ModTerrain.MaxPatches`) and up to 4,096 active patches per `MapKind` (`ModMaps.MaxPatches`) across all mods combined. Patch identifiers are at most 1,024 UTF-8 bytes (`GridPatch.MaxIdBytes`).
- `context.Terrain` provides `ReadSamples(column0, row0, columns, rows)`, `HeightAt(x, z)`, `ReadBaseSamples`, `BaseHeightAt`, `Ids`, and `Find` (returning unprefixed identifiers). `context.Maps` provides `Ids(kind)`, `Find(kind, id)`, `SetOrigin(zoneX, zoneZ)`, `SetOrigin(zoneX, zoneZ, cameraShiftX, cameraShiftZ)`, and `Origin`. `MapPatch` provides static helpers `GridSize(kind)`, `MaxSide(kind)`, `SampleSize(kind)`, and `ToSample(kind, x, z)` (clamped `(Column, Row)`).
- `Set`, `Remove`, and `SetOrigin` return `bool` (`false` before the first world starts) and apply on the next tick, or before the next frame while the game is paused. `MapKind.Biome` keeps the 5 heaviest biomes per cell and rebuilds the 3 by 3 slot-mask quadtrees automatically (unknown `BIOMES` identifiers paint nothing and log once). On reload, saved area patches apply as one change, so newly added sector ordering can differ slightly from multiple sequential edits in one continuous run.
- Building hibernation and coordinate shift APIs (v0.47.0+, serial phases): `BuildingRegistry.SetHibernated(world, site, hibernated, position)`, `BuildingRegistry.HasHibernated`, `BuildingRegistry.IsTownHibernated(townNumber)`, `BuildSite.Hibernated`, `OrderQueue.ShiftPoints(delta)`, and `WorldShift.ShiftCoordinates(world, deltaXz, groundHeight, shiftBuilding, shiftUnloadedPlatoons)`.
- Terrain saves to `meitou-terrain.dat` (`MTRP` format 1) and maps save to `meitou-maps.dat` at the root of the save folder (`MMAP` format 1 when only paint, biome, or area patches are active; `MMAP` format 2 when `Clear` patches or a nonzero virtual zone origin are active; both formats load back). Active patches and nonzero virtual zone origins fold into the world state hash (`meitou-tools mod-check`) only while active. In multiplayer, both `TerrainPatches` and `MapPatches` (including `Clear` and the virtual zone origin) replicate to clients (`ReplicaGround` publishes to `TerrainEditLayer.Shared`, and `NavStreamer.UpdateReplicaNav` streams the updated navmesh).

## Choosing between live patches and static map files

- Use static map files when replacing the whole continent permanently or when your mod also needs to work in original Kenshi.
- Use live patches when terrain, roads, water, biomes, weather, or swappable regions should change during a playthrough in response to player actions, base building, quests, or world states in MeitouClient.

## References

- [MeitouClient terrain patches design doc](https://github.com/VlcekM/MeitouClient/blob/master/docs/game/terrain-patches.md)
- [MeitouClient map patches design doc](https://github.com/VlcekM/MeitouClient/blob/master/docs/game/map-patches.md)
- [MeitouClient code-modding guide](https://github.com/VlcekM/MeitouClient/blob/master/docs/modding.md#terrain-patches)
