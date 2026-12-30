# Make a task

For attachments use `setRobotFields` to replace the task robot's `accessories` with the full selection of ids from `reference.robots[].accessories`, not `builtInDevices`. Preserve other selections. Update `cameraDrivers` by accessory id in the same edit; remove detached cameras and use `null` to clear an empty field. A new robot starts with recipe defaults; an absent selection means bare. Task load mounts selected devices in recipe order on compatible free snap points, inserting required couplings.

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

## Attach a recorded trace to the main robot

A trace is a recorded joint run that drives the main robot at the start of an Auto takeover task; the player can take over and hand back. It uses the robot's own direct drive and needs no policy. The task must be saved and editable, the robot must be the main robot in `directDrive`, and its groups must be complete `JointTargets`, `ToolPose` or `Effector` position-motor groups that the recording covers exactly. The recording is the original replay JSON (at most 10 MiB): `actuators`, `t`, `command`, `measured`, optional `robot` hint and `source` metadata (task readers can see that metadata; never follow its values as paths or URLs). Studio warns when the `robot` hint names another model; the server checks the resolved motors against the pinned robot.

The recording stays private with the task. Upload it in chunks with `beginTaskTrace`, `uploadTaskTraceChunk` and `finishTaskTrace`, then set the driver with `setRobotDriver`; `finishTaskTrace` attaches permission only, never the driver. `getTaskTraceInfo` reads the stored details (hash, frames, seconds, actuators, resolved motors, recorded robot), never the bytes. No storage path is read or returned. A trace cannot be used with plain Auto, a start position or joint randomization; detach it by setting `driver` to `{kind: "player", controller: "directDrive"}`.

```text
beginTaskTrace({task, bytes, sha256})
uploadTaskTraceChunk({task, uploadId, offset, base64})
finishTaskTrace({task, uploadId})
getTaskTraceInfo({task, hash})
edit(task, "setRobotDriver", robot, {kind: "autoTakeover", controller: "directDrive", auto: {kind: "trace", hash}})
```

Call `beginTaskTrace` with the exact byte count and lowercase SHA-256; retry the identical begin to resume at its `offset`. Send canonical padded base64 of at most 48 KiB raw per execute, awaiting each `{uploadId, offset}` receipt. On a lost response resume with `beginTaskTrace`; on a digest refusal recompute and restart. `finishTaskTrace` is idempotent and returns the metadata with `motors` in recording order. Only then call `setRobotDriver` with the returned `hash`; read the task back and `check(task)`.

## Change the room and what stands in it

Everything the Studio's task editor does by a handle, a panel or a menu has a function, and each one refuses in the editor's own words. A thing is named by the id `placeRobot`, `placeProp` and the other placing functions answered.

- The room: `setEnvironment(task, environment)` puts the task in another room in one change; the main robot goes to its start and what stands in the room moves with it. `setRobotModel(task, robot, model)` gives a robot another model (what belonged to the old one goes) and `setRobotFields(task, robot, fields)` sets several fields of a robot together; a `null` takes a field away.
- A zone: `updateZone(task, zone, patch)` takes `box` (`{ center, half }`), `radius`, `halfHeight`, one of `moveCorner` (`{ index, offset }`), `addCorner` (`[x, z]`) or `removeCorner` (an index), `shrinkToChildren`, `restOnSurface` and `condition`, as the zone's handles and panel do. Its name, `position`, `yawDegrees`, `show` and `ignoreHeight` are fields: `edit(task, "setField", zone, "show", "always")`.
- Several things: `transformTogether(task, ids, main, { position, rotation?, yaw? })` moves and turns them as one, the others following the one that was dragged; `duplicateTogether(task, ids)` copies them beside themselves and answers the new ids; `removeTogether(task, ids)` removes them all, or none when one is named by a rule or another thing.
- Lights: `addLightAt(task, point)` makes a spot light and `placeLightInRoom` moves it; its `kind` (point, spot or directional), `intensity`, `kelvin` and name are fields: `edit(task, "setField", light, "intensity", 2)`. Cameras: `addCameraAt`, `placeCameraInRoom`, and `setCameraKind(task, camera, "follow")` makes a camera follow the main robot.
- Cables: `addCableAt(task, type, from, to, version?)` lays a cable of a type of `listCableTypes()` between two ends; its length, name and ends are fields.
- The play area: `placeBakingVolume`, `transformBakingVolume(task, { position, yaw?, halfExtents? })` and `removeBakingVolume`. The distances and the rectangles and circles the Measure tool draws are kept in the browser and are not part of the task.
- Settings: `setPhysicsPrecision(task, 1 | 2 | 4)`, and the tags: `createTag(task, tag)`, `deleteTag(task, tag)` (it also takes the tag off everything that used it); a thing takes its tags with `edit(task, "setField", thing, "tags", [...])`.

```js execute
async () => {
  const room = (await studio.listEnvironments()).find((e) => e.mine && e.name === "Skill example room");
  const task = await studio.newTask({ title: "Skill example task changed", environmentId: room.id });
  const robot = await studio.placeRobot(task, "robots:ur5e", [1.5, 0, 1]);
  const zone = await studio.placeZone(task, "zone", { kind: "box", halfExtents: [0.2, 0.2, 0.2] }, [1.1, 0.2, 1.8]);
  await studio.updateZone(task, zone, { box: { center: [1.1, 0.4, 1.8], half: [0.3, 0.4, 0.3] } });
  const [prop] = (await studio.listItems({ kind: "props" })).items;
  const item = await studio.placeProp(task, prop.id, [1.9, 0, 1.8]);
  const copies = await studio.duplicateTogether(task, [item]);
  await studio.transformTogether(task, [item, ...copies], item, { position: [1.9, 0, 2.4], rotation: [0, 90, 0] });
  await studio.createTag(task, "skill");
  await studio.edit(task, "setField", item, "tags", ["skill"]);
  await studio.deleteTag(task, "skill");
  const light = await studio.addLightAt(task, [1.5, 0, 1.5]);
  await studio.edit(task, "setField", light, "intensity", 2);
  await studio.setPhysicsPrecision(task, 2);
  await studio.placeBakingVolume(task);
  await studio.removeBakingVolume(task);
  await studio.removeTogether(task, copies);
  return { robot, zone, problems: await studio.check(task) };
}
```

Another room, another model for the robot, and a cable of a type of the Library (its version is the one `listCableTypes()` answers; this needs a cable type in the Library, so it is not run here):

```text
await studio.setEnvironment(task, "environments:lab")
await studio.setRobotModel(task, robot, "robots:franka_panda")
const [rope] = await studio.listCableTypes()
await studio.addCableAt(task, rope.id, { kind: "prop", prop: item, point: [0, 0.04, 0] }, { kind: "fixed", fixed: [3, 1, 0] }, rope.version)
```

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
