# Add a robot to My library

The Library holds the robots everybody can use. My library holds the user's own copies. A robot is added at the version it has now (there is no version argument), and an item that is already in My library is refused.

1. Find the robot in the Library with `listItems`. It answers `{ items, next, total }`; give `next` as `cursor` for the next page. `itemFacets({ kind })` lists the filters (`facets`) the Library offers.
2. Look in My library with `listMyItems({ kind })`. Each item has `id`, `ref` (`robots:ur5e@3`: the Library item and version it was made from), `isClone`, `version`.
3. `addToMyLibrary({ id })` answers `{ itemId, catalogId, entryId, version }`. Keep the `itemId`: it is the id of the copy in My library.

```js execute
async () => {
  const [robot] = (await studio.listItems({ kind: "robots", search: "ur5e" })).items;
  const mine = await studio.listMyItems({ kind: "robots" });
  const have = mine.find((item) => !item.isClone && item.ref.startsWith(`${robot.id}@`));
  const added = have === undefined ? await studio.addToMyLibrary({ id: robot.id }) : null;
  const now = await studio.listMyItems({ kind: "robots" });
  return { robot: robot.displayName, added, mine: now.map(({ id, ref, isClone }) => ({ id, ref, isClone })) };
}
```

## Place it in a task

A robot of My library is placed in a task like a robot of the Library, with its `id` from `listMyItems` (it starts with `u_`). The task pins the version of the copy it was made with. This program makes a task on the room of [environment.md](environment.md), which has to be published; [task.md](task.md) says the rest of a task.

```js execute
async () => {
  const room = (await studio.listEnvironments()).find((e) => e.mine && e.name === "Skill example room");
  const mine = (await studio.listMyItems({ kind: "robots" })).find((item) => !item.isClone && item.ref.startsWith("robots:ur5e@"));
  const task = await studio.newTask({ title: "Skill example task with a robot of My library", environmentId: room.id });
  const robot = await studio.placeRobot(task, mine.id, [1.5, 0, 1.5]);
  return { robot, problems: await studio.check(task) };
}
```

`removeMyItem({ id })` takes an item out of My library: a copy is deleted, a robot of the Library is only taken out. `myLibraryLimits()` answers `{ items: { max, used }, newLibraryItems: { max, used, windowHours } }`: My library holds at most `items.max` items, and a player may add `newLibraryItems.max` new ones in `windowHours` hours; a refused add says which limit it hit.
