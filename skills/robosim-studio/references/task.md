# Make a task

A task is an environment with a robot, props, zones and rules. `newTask` starts one; the program that succeeds saves it. A task needs a robot and a main robot (the first robot you place is the main one) to be saved.

Find what a task is made of with `search`: `reference.robots`, `reference.environments`, `reference.things`, and the rule parts in `reference.blocks` (triggers, conditions, steps, values). Props are not in `reference`: `listItems({ kind: "props", search })` lists them, one page of at most 50, and `placeProp` takes the `id` it gives.

```js search
async () => ({
  environments: reference.environments,
  robots: reference.robots.map(({ id, name, category }) => ({ id, name, category })),
  triggers: reference.blocks.filter((b) => b.group === "trigger").map((b) => b.kind),
})
```

`newTask` takes the id of an environment of the Library (`reference.environments`) or of a built environment that is published: your own, or another player's, as `listEnvironments()` lists it (`built:<name>`). A draft that is not published cannot be played: publish it first ([environment.md](environment.md)). A robot of the Library or of My library ([add-robot.md](add-robot.md), [clone-robot.md](clone-robot.md)) goes in with `placeRobot`.

## The steps

1. `newTask({ title, environmentId })`.
2. `placeRobot(task, robotId, position)`, `placeProp`, `placeZone`, `placeMarker`: each answers the id of the new thing. Positions are `[x, y, z]` in metres, y up.
3. `edit(task, command, ...arguments)` changes things and rules. `reference.commands` lists the commands. A rule is `{ name, when, onlyIf?, do }`: `when` are triggers, `onlyIf` conditions, `do` steps, all as `reference.blocks` shows them.
4. `check(task)` answers the problems that are left, `[]` when there are none. Fix them in the same program, then return.

The program below makes a task on the room of [environment.md](environment.md), with a robot, a prop of the Library and a zone, and a rule that wins when the prop enters the zone.

```js execute
async () => {
  const room = (await studio.listEnvironments()).find((e) => e.mine && e.name === "Skill example room");
  const task = await studio.newTask({ title: "Skill example task", environmentId: room.id });
  await studio.placeRobot(task, "robots:ur5e", [1.5, 0, 1]);
  const [prop] = (await studio.listItems({ kind: "props" })).items;
  const item = await studio.placeProp(task, prop.id, [1.9, 0, 1.8]);
  const goal = await studio.placeZone(task, "zone", { kind: "box", halfExtents: [0.2, 0.2, 0.2] }, [1.1, 0.2, 1.8]);
  await studio.edit(task, "addRule", { name: "Win", when: [{ kind: "onEnter", zone: goal, who: item, eachObject: "once" }], do: [{ kind: "succeed" }] });
  await studio.edit(task, "batch", [{ op: "setTaskField", args: ["title", "Skill example task, renamed"] }]);
  return studio.check(task);
}
```

`edit(task, "batch", [{ op, args }, ...])` runs up to 100 commands as one change. `duplicateRule`, `duplicateBlock`, `setMainRobot` and `setRobotDriver` are not allowed in a batch.

## Open, change, publish

`listTasks()` answers `[{ id, title }]` and `openTask(id)` opens one. `publishTask({ task })` publishes a saved task for everybody; it is refused until the task has been won once in Test play, which a person does in the Studio. A published task cannot be changed back by the program that published it.

```js execute
async () => {
  const saved = (await studio.listTasks()).find((t) => t.title === "Skill example task, renamed");
  try {
    return { published: await studio.publishTask({ task: saved.id }) };
  } catch (error) {
    return { refused: String(error) };
  }
}
```
