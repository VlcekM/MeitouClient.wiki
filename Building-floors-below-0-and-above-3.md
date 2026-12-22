In the original Kenshi, a building has four levels at most: floors 0 to 3. MeitouClient lets a building go further in both directions: basements below floor 0 (floor -1, -2 and so on) and tall buildings above floor 3 (floor 4, 5 and up). This page explains how that works and how a modder can use it. It applies to MeitouClient v0.24.0 and later (the code mod controls were added starting in v0.26.0, with `HiddenCarriers` added later).

## What a player sees

A building with extra floors behaves like any other building, only with more levels. When one of the player's characters is inside, the interior view opens, and Page Down and Page Up step through every level the building has, down into the basement and up to the top. The floor readout shows the number, such as "Floor -2" or "Floor 5". In the Meitou UI, left-clicking the floor readout steps up and right-clicking steps down, and the text scales down as needed so negative and multi-digit numbers stay readable. Everything above the viewed floor is hidden, as on a normal house.

Viewing a basement level (or a sunken building floor that sits below the terrain, such as an Ash Dome), the strategy camera's pivot and the free camera can descend below the surrounding ground to that floor's height. Outside the building's footprint, the camera's eye stays above the terrain or sea, so the player looks down into the building as into an open pit. Characters walk, path and fight on every level, and loose items, furniture and lights stay with their own floor.

Buildings without extra floors are untouched: the viewed floor stays within 0 to 3 unless a building in the view reaches further.

## How it works

Each building part already has a `building floor` number in the Forgotten Construction Set (the game's data editor). The original game clamps that number to 0 to 3. MeitouClient instead works out each building's own range: its lowest and highest floor numbers among the parts a character can stand on. Those are parts with a collision file that are neither `passable` nor marked `is unwalkable roof`, counting child parts and (for intact buildings) the `interior` list too. The range is always at least 0 to 3. A building whose path mode is IGNORE (0), and furniture (`is exterior furniture` or `is interior furniture`), keeps plain 0 to 3. For destroyed buildings, `destroyed collision` is used when present and the `interior` list is skipped.

Every other part (decoration, unwalkable roofs, doors) is then held inside that range. A part marked floor 7 on a building whose walkable floors only reach 5 is treated as floor 5. That is why the extra floors switch on only where a modder builds them, and the base game's few decorative roof pieces marked floor 4 stay where the original puts them.

The roof is the one exception. On a building taller than floor 3, a part marked `is unwalkable roof` sits one above the top walkable floor (`top + 1`), so viewing the top floor hides the roof and shows the rooms under it.

The viewed floor itself is one setting for the whole game (Page Up, Page Down, the floor arrows). Its limits widen each frame to cover the buildings in view: the ones holding a player character, any building being furnished, one just left (shown open for ten seconds of game time), and the one with the followed character. Focusing on a character, or following one up and down stairs, sets the viewed floor to that character's floor as usual.

Below ground, the rest of the game has to ignore the terrain inside the building. For an intact building with at least one floor below 0 and an interior mask mesh, MeitouClient treats the space inside its interior hull as cut out of the ground. Sight, fire, weather, ragdolls, knocked-out bodies and footprints then work in the basement as they would in an ordinary room. Without a mask mesh, the terrain still blocks those things.

## Making a building with extra floors

1. Build each level as its own parts, as for any Kenshi building: the floor slab, the walls of that level, its stairs. Set each part's `building floor` to its level, for example -2, -1, 0, 1 up to 5.

2. Give every floor and stair part a collision file. Only parts with collision widen the building's range, and a floor without collision is also invisible to pathfinding. Make the stairs convex-hull collision with the slope built into the points, as on ordinary buildings.

3. Mark the roof `is unwalkable roof`. On a tall building it then hides when the player views the top floor.

4. Put the outer walls of each level on that level's own floor number. Many Kenshi buildings put a level's outer walls one number higher, which works for floors 0 to 3 but would likely leave a basement's sides open onto the cut-away ground while the player views it.

5. For a basement, give the building an interior mask whose mesh encloses every underground level and reaches up through the ground. The mask is what cuts the terrain away and lets sight, weather and the rest work underground. Face the mask's surfaces inward: MeitouClient cuts with either direction, but the original game only cuts with inward faces.

6. Doors work as usual and are held inside the building's range like any other part.

7. Place the building in the world or make it buildable as normal. Nothing else is needed: there is no switch to turn on.

## Code mods

Code mods can read and drive the floor view through `ModFrame` (see [Code mod hooks](Code-mod-hooks#every-frame-interior-view-and-camera) and [`docs/modding.md`](https://github.com/VlcekM/MeitouClient/blob/master/docs/modding.md#interior-view-and-camera)):

* `ViewedFloor` reads or sets the viewed floor, held to the same limits as Page Up and Page Down.

* `ShownFloors` is a read-only dictionary of the buildings now in the interior view by placement id, with the floor each shows (`int.MaxValue` for a building held open after being left).

* `InteriorAt(point)` returns a `ModInterior` (`Building`, `Floor`, `BottomFloor`, `TopFloor`, `Cavernous`, `Centre`, `Radius`), or `null` outdoors. `IsInteriorAt(point)` is a boolean shorthand.

* `HideSurfaceOutside` suits a place meant to feel fully underground, such as a cave or a bunker. While the last held building is open in the interior view, the main view draws no terrain, foliage, sky, water, reflection or weather particles, skips objects outside its footprint or above its roof, clears to black, and lets ground picks pass through the terrain to its floors.

* `CameraBounds` (`ModCameraBounds`: `Centre`, `Radius`, `MinPitchDegrees`, `MaxDistance`) keeps the strategy camera within those limits while the player is in such a place (the free camera is not bounded).

* `HiddenCarriers` hides a moving carrier's upper decks, such as a ship's, the way a building's upper floors are hidden (display only).

Each mod's hold on `HideSurfaceOutside`, `CameraBounds` and `HiddenCarriers` stacks cleanly with other mods' holds, is ignored outside a frame or key callback, is cleared on a faulted mod or world load, and does not change the saved world.

## The original game

These floors are MeitouClient only. Loaded in the original Kenshi, the same building degrades. A part below floor 0 is never hidden, collides as floor 0, and anyone standing on it counts as being on floor 0. A part above floor 3 is drawn and hidden as floor 3. So in the original a basement cannot be viewed from inside, and a tall building's upper levels stack into its floor 3. A mod using extra floors should say it needs MeitouClient.

## Known limits

* Extra floors belong to buildings. A space dug under open ground, with no building, has no floors of its own.