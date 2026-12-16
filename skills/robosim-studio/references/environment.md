# Make an environment

An environment is built from parts of the packs: floors, walls, doors and windows (a wall part has openings where a door or window part goes), roofs and structures. The ground is flat, 40 x 40 m. `newEnvironment` makes one; a program that succeeds saves it as a draft. Publishing is a second program, because the save happens when the first one ends.

Find the functions with `search`. Their text says each argument.

```js search
async () => reference.functions.filter((f) => /Environment|Storey|Part|Opening|Door|Water|Things/.test(f.call)).map((f) => f.call)
```

## 1. Look at the parts

`listParts` answers `{ total, parts }` with at most 200 parts. Each has `id`, `size`, `kind` (wall, floor, roof, structure, door or window) and, for a wall, the openings it leaves.

```js execute
async () => {
  const listed = await studio.listParts({ search: "lab_", kind: "wall" });
  return { total: listed.total, walls: listed.parts.slice(0, 5).map(({ id, size }) => ({ id, size })) };
}
```

## 2. Build a room

A floor must have its edges on the 3 m grid. A wall stands on the edge of a floor. A wall, floor or roof needs a storey, so make one with `addStorey` first. The position of a part is the middle of the bottom of its box, as `[x, y, z]` in metres, y up. `yawDegrees` turns it about the up axis.

The room below is 3 x 3 m with the parts of the Laboratory pack. Use a name that is not taken: the id of the environment is built from it (`built:skill_example_room`).

```js execute
async () => {
  const environment = await studio.newEnvironment({ name: "Skill example room" });
  const storey = await studio.addStorey(environment);
  await studio.addPart(environment, "parts:lab_floor01", [1.5, 0, 1.5], { storey });
  await studio.addPart(environment, "parts:lab_wall03", [1.5, 0, 3], { storey });
  await studio.addPart(environment, "parts:lab_wall03", [0, 0, 1.5], { yawDegrees: 90, storey });
  await studio.addPart(environment, "parts:lab_wall03", [3, 0, 1.5], { yawDegrees: 90, storey });
  await studio.addPart(environment, "parts:lab_wall02b", [1, 0, 0], { storey });
  const doorWall = await studio.addPart(environment, "parts:lab_wall02c_door", [2.5, 0, 0], { storey });
  const problems = await studio.checkEnvironment(environment);
  return { problems, openings: await studio.listOpenings(environment, doorWall) };
}
```

`checkEnvironment` answers the problems that are left, `[]` when there are none. `listOpenings` answers `[{ kind, offset, width, height }]`.

The reply of this program ends with the drafts it saved and their ids, for example `built:skill_example_room`. A name that is already taken gets a number (`built:skill_example_room_2`), so use the id of the reply. `listEnvironments()` lists yours too, with `mine: true`.

## 3. Doors and windows

`addDoorOrWindow(environment, partId, wall, offset)` puts a door or window part into an opening of a wall part, with the `offset` that `listOpenings` gave. It is refused when the part does not fit the opening, and the refusal says why. A program that does not catch the refusal fails, and then it saves no environment. `listParts({ kind: "door" })` gives the door parts and their sizes; compare them with the openings first.

```js execute
async () => {
  const mine = (await studio.listEnvironments()).find((e) => e.mine && e.name === "Skill example room");
  const environment = await studio.openEnvironment(mine.id);
  const wall = (await studio.readEnvironment(environment)).things.find((t) => t.catalogId === "parts:lab_wall02c_door");
  const [opening] = await studio.listOpenings(environment, wall.id);
  try {
    return { added: await studio.addDoorOrWindow(environment, "parts:lab_door01window", wall.id, opening.offset) };
  } catch (error) {
    return { refused: String(error) };
  }
}
```

## 4. Publish

`publishEnvironment(id)` publishes the saved draft at once, for every task to play, and answers `{ version, tasks }`: the new version and how many tasks play it from now on. It is refused while the draft has problems or would break a task. Publish in a program of its own, after the one that saved the draft. A task plays a published environment: [task.md](task.md) makes one on this room.

```js execute
async () => {
  const mine = (await studio.listEnvironments()).find((e) => e.mine && e.name === "Skill example room");
  return studio.publishEnvironment(mine.id);
}
```

`deleteEnvironment(id)` deletes one of your environments at once, and is refused while a task uses it (the clean-up in [traps.md](traps.md) shows the order). `copyEnvironment(id, name)` copies an environment you can open as a new environment of yours.

A player keeps at most 20 environments. A part of the packs that is still in Dev (not yet Published) can be pinned by an administrator only: a player's environment that pins one is refused.
