# Make an environment

An environment is the place a task is played in. You draw walls and rooms, put doors and windows in the walls, and add stairs, roofs and streets; you give them textures and types from the Library, and place props. The ground starts flat, 40 x 40 m, and reaches 20 m each way from the middle (x and z from -20 to 20); section 5 changes its size, shape, look and sky. `newEnvironment` makes one; a program that succeeds saves it as a draft. Publishing is a second program, because the save happens when the first one ends.

Find the functions with `search`. Their text says each argument.

```js search
async () => reference.functions.filter((f) => /Environment|Storey|Level|Walls|Room|Opening|Stairs|Roof|Street|Track|Piece|Prop|Texture|Type|Water|Shore|Thing|Cable|paint|Ground|Sky|Skies|Terrain|Floor|Stretch|Ambient/.test(f.call)).map((f) => f.call)
```

Positions are `[x, z]` on the plan or `[x, y, z]` in metres, y up. Every function that draws or places something answers `{ id, ids, notes }`: `id` is the thing it made, `ids` the other things it made or changed, and `notes` say what was shared or worked out. A refusal says why, in words; a program that does not catch it fails, and then it saves nothing.

## 1. Draw a room

Walls stand on a storey, so make one with `addStorey` first. `drawRoomWalls` draws four walls round a rectangle as one closed line; `drawWalls` draws any line of points. A room is not drawn: it is found where closed walls go round, and `listRooms` lists it. Use a name that is not taken: the id of the environment is built from it (`built:skill_example_room`).

The room below is 4 x 4 m. A door and a window go into its walls, and `checkEnvironment` answers the problems that are left, `[]` when there are none.

```js execute
async () => {
  const environment = await studio.newEnvironment({ name: "Skill example room" });
  const storey = await studio.addStorey(environment);
  const walls = await studio.drawRoomWalls(environment, { storey, from: [0, 0], to: [4, 4] });
  const rooms = await studio.listRooms(environment);
  const door = await studio.addOpening(environment, { line: walls.id, along: 2, kind: "door", design: "door_plain" });
  const windowOpening = await studio.addOpening(environment, { line: walls.id, along: 6, kind: "window", design: "window_fixed" });
  return { rooms, door: door.id, window: windowOpening.id, problems: await studio.checkEnvironment(environment) };
}
```

The reply of this program ends with the drafts it saved and their ids, for example `built:skill_example_room`. A name that is already taken gets a number (`built:skill_example_room_2`), so use the id of the reply. `listEnvironments()` lists yours too, with `mine: true`.

## 2. Doors and windows

`addOpening(environment, { line, along, kind, design })` puts a door or window into a wall line: `along` is the distance in metres from the first point of the line, along it, to the middle of the opening. `listDoorDesigns({ kind })` lists the designs (`door_plain`, `window_fixed`, ...) with their size and the surfaces that can be painted. It is refused with the reason when the opening does not fit where it is put (the end of a wall, a corner or a junction, a bend too tight for its frame), and `updateOpening` slides or changes one. A door or window of an upload goes in with `item` in place of `design` (see 6). A finish you give the whole door or window (`finish` of `updateOpening`) does not show where its surfaces have their own, as after `setType` or a `paint` with a surface: paint the surface (`leaf`, `frame`, `glass`, `handle`), or paint the door without a surface, which takes the finishes of its surfaces off.

```js execute
async () => {
  const mine = (await studio.listEnvironments()).find((e) => e.mine && e.name === "Skill example room");
  const environment = await studio.openEnvironment(mine.id);
  const designs = await studio.listDoorDesigns({ kind: "door" });
  const line = (await studio.readEnvironment(environment)).lines[0];
  try {
    return { designs: designs.map((d) => d.id), added: await studio.addOpening(environment, { line: line.id, along: 10, kind: "door", design: designs[0].id }) };
  } catch (error) {
    return { refused: String(error) };
  }
}
```

## 3. Roofs, stairs and streets

`addRoof(environment, { room, type })` puts a roof over a found room; `type` is flat, gable, hip, shed, gambrel, mansard, dutch, barrel or cone. `addStairs(environment, { storey, position })` makes stairs from the floor of a storey up to the next one, so the environment needs a storey above. `drawStreet(environment, { points, path })` draws a road with a kerb and a pavement or a barrier on each side; `drawTrack` draws a track for a robot. `addFloor(environment, { storey, outline })` draws a floor of any outline on a storey (`holes`, `height`, `thickness` and `finish` are optional), and `addDrawnRoof(environment, { storey, rectangles, type })` draws a roof over rectangles of a storey, each `{ from: [x, z], to: [x, z] }` as a drag of the editor's Roof tool makes it; a drawn roof is closed down to the walls, its ends and high sides included, unless you give `closed: false` (a carport).

```js execute
async () => {
  const mine = (await studio.listEnvironments()).find((e) => e.mine && e.name === "Skill example room");
  const environment = await studio.openEnvironment(mine.id);
  const [room] = await studio.listRooms(environment);
  const roof = await studio.addRoof(environment, { room: room.id, type: "gable" });
  return { roof: roof.id, problems: await studio.checkEnvironment(environment) };
}
```

```js execute
async () => {
  const stairsEnvironment = await studio.newEnvironment({ name: "Skill example stairs" });
  const ground = await studio.addStorey(stairsEnvironment);
  await studio.addStorey(stairsEnvironment);
  const stairs = await studio.addStairs(stairsEnvironment, { storey: ground, position: [4, 4] });
  const streetEnvironment = await studio.newEnvironment({ name: "Skill example street" });
  const street = await studio.drawStreet(streetEnvironment, { points: [[-18, 8], [18, 8]], path: { road: { width: 4 }, left: { kerb: { width: 0.15 }, pavement: { width: 1.5 } } } });
  return { stairs: stairs.id, street: street.id, problems: [await studio.checkEnvironment(stairsEnvironment), await studio.checkEnvironment(streetEnvironment)] };
}
```

Move or turn a piece you placed with `updatePiece`, and a prop or uploaded stairs with `moveThing`; what a wall, a room or a street made is changed through the wall, room or street (`updateLine`, `updateRoom`, `moveLinePoint`, `removeWall`, `removeLine`, `removeRoof`), and the refusal of `updatePiece` names which. `deleteThings(environment, ids)` removes things, and answers `{ warning: { floating: [ids] } }` when a piece is left hanging in the air.

## 4. Textures and types

For new assets follow [Creating realistic assets](../SKILL.md#creating-realistic-assets). Choose Library finishes with the correct material response, not just a matching colour. The tint-only fallbacks below demonstrate API calls, not finished materials. If the Library has no suitable finish, report the gap rather than painting a flat substitute.

`listTextures({ tab })` lists the textures of the Library you may use (`tab`: `official`, `mine` or `community`); a texture you uploaded has an id like `u_<hex>_textures:<name>`, and is used as any other. `paint(environment, { thing, surface, finish: { texture } })` gives a surface a texture or a tint (`finish: null` takes it off); `scope` (`piece`, `line` or `room`) says how much of a wall it covers. `paint` on a box of your own (`addPiece`) with no `surface` gives all its faces the finish, a texture too. `updateRoom` and `setRoomLook` pin a texture of the Library in the finish they are given. `listTypes({ tool })` lists the types of a tool (wall, door, window, path, stairs or roof): a look with a shape and a texture for each surface, and `setType(environment, target, type)` copies one onto a thing. A fresh local Library may have no type, so the program below says so.

```js execute
async () => {
  const mine = (await studio.listEnvironments()).find((e) => e.mine && e.name === "Skill example room");
  const environment = await studio.openEnvironment(mine.id);
  const document = await studio.readEnvironment(environment);
  const line = document.lines[0];
  const piece = document.things.find((t) => t.type === "primitive" && t.from?.line === line.id);
  const [texture] = await studio.listTextures({ tab: "official" });
  const painted = await studio.paint(environment, { thing: piece.id, surface: "sideA", finish: texture === undefined ? { tint: "red" } : { texture: texture.id }, scope: "line" });
  const [type] = await studio.listTypes({ tool: "wall" });
  return { painted: painted.id, type: type === undefined ? "no wall type in the Library" : (await studio.setType(environment, line.id, type.id)).id };
}
```

## 5. The ground and the sky

`setGround(environment, finish)` gives the whole ground a look, `{ tint }`, `{ texture }` (an id from `listTextures`) or both; leave `finish` out to take the look off. `listSkies()` lists the skies, and `setSky(environment, id, turnDegrees?)` picks one (the sky also lights the environment) and turns it about the up axis, which moves the sun. `setAmbient(environment, { strength?, colour? })` changes the ambient light of the sky: `strength` 0 to 3 times the sky's own, `colour` as `"#rrggbb"`; leave it out to take the change off. `resizeTerrain(environment, width, depth)` sets the size of the ground in metres, in steps of two cells so its heights keep their place. `sculptTerrain(environment, mode, brush, amount)` shapes it under a circle `brush = { centre: [x, z], radius }`: `raise` or `lower` by `amount` metres at the middle, `level` to the height `amount`, `smooth` by `amount` between 0 and 1. `paintTerrain(environment, brush, finish)` paints the cells under the circle with a finish of their own, which shows in place of the ground's look there; leave `finish` out to take the paint off. A texture of the Library that any of these names is pinned in the environment for you, at the version the Library lists.

```js execute
async () => {
  const mine = (await studio.listEnvironments()).find((e) => e.mine && e.name === "Skill example room");
  const environment = await studio.openEnvironment(mine.id);
  const [texture] = await studio.listTextures({ tab: "official" });
  const [sky] = await studio.listSkies();
  await studio.setSky(environment, sky.id, 90);
  await studio.setGround(environment, { tint: "green" });
  await studio.sculptTerrain(environment, "raise", { centre: [12, 12], radius: 4 }, 1);
  await studio.paintTerrain(environment, { centre: [12, 12], radius: 2 }, texture === undefined ? { tint: "red" } : { texture: texture.id });
  return { sky: sky.id, terrain: (await studio.readEnvironment(environment)).terrain, problems: await studio.checkEnvironment(environment) };
}
```

## 6. Props and uploaded models

`addProp(environment, propId, position, { yawDegrees?, scale? })` puts a prop of the Library into the environment as fixed scenery: a tree, a barrier, a table. Use the `id` that `listItems({ kind: "props" })` gives. The prop is drawn and has a static collider; it never moves, and a task's rules do not see it. `position` is where the origin of the prop's model stands, so set its height to the ground's. The prop keeps the version the Library lists now, and all props of one id in an environment stay at one version. A prop counts the collider shapes its catalog entry records toward the environment's 2,000 solid shapes, and `addProp` refuses the prop that takes the environment over them. Move, resize and remove it with `moveThing`, `resizeThings` and `deleteThings`; `readEnvironment` lists it in `things` with `type: "prop"`. A task still places its props with `placeProp`.

Uploaded doors, windows and stairs (the upload is in [other-areas.md](other-areas.md)) are listed by `listTypes` with the types of the Library: an entry that says `model: true` is one of them, with `tool` (`door`, `window` or `stairs`) and its `size` (the hole of a door or window: `{ width, height }`; stairs: `{ width, run, height, steps }`). Each entry says whose it is: `official` (the Studio's), `mine` (yours) or `community` (another player made it public, and it is free). What you are not allowed to use, an item that is private or must be paid for, is never listed, and an id you guess is refused as one you may not use. `tab` (`official`, `mine`, `community`) and `search` narrow the list, and `tool` picks doors, windows or stairs.

A model goes in by its id. `addOpening(environment, { line, along, kind, item })` puts a door or window in a straight or a curved wall: its version is pinned in the environment (the version the environment pins already, else the one the Library lists), the hole in the wall is the model's own size, and every later edit of the wall or the opening keeps it. An item takes none of `design`, `width`, `height` or `finish` (it has its own size and looks), and `updateOpening` refuses them for it too; `along`, `sill`, `hinge`, `swing`, `state` and `name` are yours. It is refused in the sentence of the Studio's check when the id is no door or window you may use, when it is a window where you said door (or the other way), when it is stairs, and when it does not fit where it is put (past the end of the wall, in a corner). A sill or a place that leaves it outside the wall, too high or on another opening is placed and shown in red, as for a door of a design: the answer's `notes` and `checkEnvironment` say why. `addStairs(environment, { storey, position, model })` puts uploaded stairs: they keep their number of steps and are as high as the level above is, so they fit while each step comes out 10 to 20 cm (16 steps fit a level from 1.6 to 3.2 m). Stairs that are too short or too high for their level are placed and shown in red: the `notes` of the answer and `checkEnvironment` say so (`stairs_step_height`), and `swapStairs` puts official stairs in the same place.

```text
const [door] = (await studio.listTypes({ tool: "door", tab: "mine" })).filter((entry) => entry.model);
await studio.addOpening(environment, { line, along: 3, kind: "door", item: door.id })
await studio.addStairs(environment, { storey, position: [4, 4], model: "u_0123456789abcdef_types:up_stairs" })
```

## 7. Change what is there

Everything the Studio's editor changes by a field or a button has a function; each takes what the editor takes and refuses in its words. One patch changes several things at once, and what the patch leaves out stays.

- A level: `updateLevel(environment, level, { name?, wallHeight?, baseHeight? })`; the walls, floors, roofs, doors and windows on it follow, an uploaded door or window keeps its model. `removeLevel(environment, level)` is refused, with the number, while lines or things stand on it.
- Names: `renameEnvironment(environment, name)` and `renameThing(environment, id, name)` (an empty name takes a thing's name off); a line, room, level or body of water takes its name in its own patch.
- Several things: `duplicateThings(environment, ids, by?)` copies pieces, props and older parts beside themselves (`by` is `[x, z]`, the editor's `[1, 1]` when left out) and answers `{ id, ids }`; `moveThings(environment, ids, { by: [x, y, z], turnDegrees?, about? })` moves and turns them together: a turn is about the point `about` of the plan, or about the middle of the group when `about` is left out, as the editor turns a selection; `resizeThings` sizes them and `deleteThings` removes them.
- A roof: `updateRoof(environment, room, patch)` changes its type, thickness, the numbers of its type, glass (`null` takes it off), finish (`null` takes it off) and the finishes of its surfaces; a number the type does not take is refused. `addRoof` is still the way to give it its base and sections.
- A floor or a roof you drew: `updateFloor(environment, id, patch)` changes its outline, holes, height, thickness, finish and name (`null` takes holes, height, thickness or finish off), and `updateDrawnRoof(environment, id, patch)` its footprint (`rectangles`, all of them: a second footprint that joins the roof is one more), type, numbers, glass, finish, `closed`, `height` and name. `removeFloor(environment, id)` and `removeDrawnRoof(environment, id)` take them off with their pieces.
- A street or a track: `setStretchWidth(environment, line, stretch, width?)` sets the width of the road from point `stretch` to the next (left out: the line's own width again); where two stretches differ the road changes over a short taper.
- Stairs: `updateStairs(environment, id, patch)` takes the Library's stairs by their kind (`straight`, `landing`, `curved`, `spiral`) and its numbers, `rail`, `hole` and `yawDegrees`, as the editor's inspector does; uploaded stairs take `width`, `run`, `hole` and `reaches`.
- The ground: `setGroundSoft(environment, brush, level)` makes the borders between paints soft under a circle, `level` a whole number from 0 (hard) to 4. `stampTerrain(environment, { kind, ...numbers }, { from, to })` presses `slope_up`, `slope_down` (`rise`, `platform`), `rough` (`from`, `to`, `step`, `seed`) or `waves` (`height`, `wavelength`) into the ground over a rectangle. `addWaterBody(environment, { seed, depth })` makes water as deep as that over the ground at the seed (`level` is the height of its surface instead); `updateWaterBody` takes `shoreCover` (`none`, `sand` or `gravel`), and `smoothShore(environment, id)` reshapes the ground along its shore.

```js execute
async () => {
  const environment = await studio.newEnvironment({ name: "Skill example changes" });
  const ground = await studio.addLevel(environment, { baseHeight: 0, wallHeight: 3 });
  await studio.drawRoomWalls(environment, { storey: ground, from: [0, 0], to: [8, 6] });
  await studio.updateLevel(environment, ground, { name: "Ground floor", wallHeight: 3.4 });
  const [room] = await studio.listRooms(environment);
  await studio.addRoof(environment, { room: room.id, type: "gable", pitchDegrees: 25 });
  await studio.updateRoof(environment, room.id, { pitchDegrees: 35 });
  const post = await studio.addPiece(environment, { position: [2, 0, 9], size: [0.4, 2, 0.4], storey: ground });
  await studio.renameThing(environment, post, "Post");
  const copies = await studio.duplicateThings(environment, [post], [2, 0]);
  await studio.moveThings(environment, [post, ...copies.ids], { by: [1, 0, 0], turnDegrees: 90, about: [4, 9] });
  await studio.stampTerrain(environment, { kind: "slope_up", rise: 1, platform: 2 }, { from: [-12, -12], to: [-8, -8] });
  await studio.sculptTerrain(environment, "lower", { centre: [12, 12], radius: 4 }, 1.5);
  const pond = await studio.addWaterBody(environment, { seed: [12, 12], depth: 0.5 });
  await studio.updateWaterBody(environment, pond, { shoreCover: "sand" });
  await studio.smoothShore(environment, pond);
  await studio.renameEnvironment(environment, "Skill example changed");
  return { copies: copies.ids, problems: await studio.checkEnvironment(environment) };
}
```

A cable is made between two ends, each a socket of a part an older environment holds, a point of a thing's box or a loose point of the world. Its type is one of `listCableTypes()`, and its length is the distance plus the `slack` you give; `updateCable` changes its ends, length or slack, and with `catalogId` its type. This needs a cable type in the Library, so it is not run here.

```text
const [rope] = await studio.listCableTypes();
const cable = await studio.addCable(environment, { catalogId: rope.id, from: { kind: "loose", loose: [0, 1, 0] }, to: { kind: "loose", loose: [3, 1, 0] }, slack: 0.5 })
await studio.updateCable(environment, cable, { slack: 1 })
```

What the editor does on the screen alone has no function: the views, the selection, undo and redo, importing a floor plan, the grid and snap, and the level view modes. A program has no screen; it reads the result with `readEnvironment` and `checkEnvironment`. Stamps of the ground are the only way to the editor's Stamp mode, and `removeWall` is the only way to `removeStretches` of the walls.

## 8. Publish

`publishEnvironment(id)` publishes the saved draft at once, for every task to play, and answers `{ version, tasks }`: the new version and how many tasks play it from now on. It is refused while the draft has problems (`checkEnvironment` lists them: a piece or a prop that floats is one, a prop judged by the box of its model) or would break a task. Publish in a program of its own, after the one that saved the draft. A task plays a published environment: [task.md](task.md) makes one on this room.

```js execute
async () => {
  const mine = (await studio.listEnvironments()).find((e) => e.mine && e.name === "Skill example room");
  return studio.publishEnvironment(mine.id);
}
```

`deleteEnvironment(id)` deletes one of your environments at once, and is refused while a task uses it (the clean-up in [traps.md](traps.md) shows the order). `copyEnvironment(id, name)` copies an environment you can open as a new environment of yours.

A player keeps at most 20 environments. An item of the Library that is still in Dev (not yet Published) can be pinned by an administrator only: a player's environment that pins one is refused.
