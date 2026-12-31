# Clone a robot

Use `cloneRobot({ robot, name? })` with the selected robot's id. Keep the returned `itemId`. Stop there for a plain copy: do not select devices, change values or rebuild the robot.

```js execute
async () => {
  const [robot] = (await studio.listItems({ kind: "robots", search: "ur5e" })).items;
  return studio.cloneRobot({ robot: robot.id, name: "Skill example clone" });
}
```

## Only for a requested edit

1. `robotValueRows({ robot })` lists the rows of the robot's Values step: `[{ target, element, source, fields: { <field>: { maker, used } } }]`. `maker` is the value the robot's maker gave, `used` the value the robot has. The answer is long (each row has a `source` text): return only the rows and fields you need.
2. `fittingDevices({ robot })` lists the devices that fit each mount point: `[{ mount, accessory, name, kind, fits, why, standard }]`.
3. `updateMyItem({ id: itemId, values?, devices? })` saves the edits. Each of `values` and `devices` you give replaces the saved one as a whole, so keep in it any existing edits the user wants to keep; what you do not give stays. Each value is `{ target, element, source, <field>: number }` with a source note of 1 to 500 characters. Each device is `{ mount, accessory }`. Never pick a replacement just because it fits.
4. After an edit requiring a check, `cloneStatus({ id: itemId })` reports `waiting`, `passed` or `refused` with a reason.

## Check later, change, remove

`updateMyItem({ id, name?, values?, devices?, repin? })` changes a clone you made: the `values` and `devices` you give replace the old ones, what you do not give stays, and `repin: true` moves the clone to the newest version of the robot it was made from. Use it after a `refused` status, with other values or devices. `removeMyItem({ id })` deletes the clone.

```js execute
async () => {
  const clone = (await studio.listMyItems({ kind: "robots" })).find((item) => item.isClone && item.displayName === "Skill example clone");
  const status = await studio.cloneStatus({ id: clone.id });
  const renamed = await studio.updateMyItem({ id: clone.id, name: "Skill example clone 2" });
  return { status, renamed };
}
```

## Place it in a task

A clone is placed in a task like any robot of My library, with its `id` from `listMyItems`, also while its check is `waiting`; the task pins the version of the clone it was made with.

```js execute
async () => {
  const room = (await studio.listEnvironments()).find((e) => e.mine && e.name === "Skill example room");
  const clone = (await studio.listMyItems({ kind: "robots" })).find((item) => item.isClone && item.displayName === "Skill example clone 2");
  const task = await studio.newTask({ title: "Skill example task with a clone", environmentId: room.id });
  await studio.placeRobot(task, clone.id, [1.5, 0, 1.5]);
  return studio.check(task);
}
```
