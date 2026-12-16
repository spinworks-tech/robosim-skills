# Clone a robot with changed values and devices

A clone is a copy of a robot of the Library, in My library, with other values (masses, joint ranges, positions of sites) and other devices (an accessory on a mount point). The Studio checks the copy as it saves it; the check runs afterwards, so the copy is a draft until `cloneStatus` says `passed`.

1. `robotValueRows({ robot })` lists the rows of the robot's Values step: `[{ target, element, source, fields: { <field>: { maker, used } } }]`. `maker` is the value the robot's maker gave, `used` the value the robot has. The answer is long (each row has a `source` text): return only the rows and fields you need.
2. `fittingDevices({ robot })` lists the devices that fit each mount point: `[{ mount, accessory, name, kind, fits, why, standard }]`.
3. `cloneRobot({ robot, name?, values?, devices? })`. A row of `values` is `{ target, element, source, <field>: number }`: copy `target` and `element` from the row of `robotValueRows`, give a number for each field to change, and write your own `source`, a note of 1 to 500 characters that says why the value changes (the `source` of the maker's row is longer, so do not copy it). A device of `devices` is `{ mount, accessory }`, both from `fittingDevices`. The answer is `{ state, itemId, created, entryId, version, catalogId }`; keep `itemId`.
4. `cloneStatus({ id: itemId })` answers `{ id, state, reason }`: `waiting` (the check is not done), `passed`, or `refused` (`reason` says why). The check is done by a worker some time after the clone is saved, so one program cannot wait for it: ask again in a later program, and tell the user when it is `waiting`.

```js execute
async () => {
  const [robot] = (await studio.listItems({ kind: "robots", search: "ur5e" })).items;
  const rows = await studio.robotValueRows({ robot: robot.id });
  const row = rows.find((r) => r.target === "inertial" && r.element === "wrist_3_link");
  const devices = await studio.fittingDevices({ robot: robot.id });
  const device = devices.find((d) => d.mount === "flange" && d.fits);
  const clone = await studio.cloneRobot({
    robot: robot.id,
    name: "Skill example clone",
    values: [{ target: row.target, element: row.element, source: "Skill example: a heavier wrist, for a test", mass: row.fields.mass.used * 2 }],
    devices: device === undefined ? [] : [{ mount: device.mount, accessory: device.accessory }],
  });
  return { clone, status: await studio.cloneStatus({ id: clone.itemId }) };
}
```

## Check later, change, remove

`updateMyItem({ id, name?, values?, devices?, repin? })` changes a clone you made: the `values` and `devices` you give replace the old ones, and `repin: true` moves the clone to the newest version of the robot it was made from. Use it after a `refused` status, with other values or devices. `removeMyItem({ id })` deletes the clone.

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
