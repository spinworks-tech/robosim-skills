# Traps

Contents: what a failed program keeps; clean up; tokens; limits of a program; credits; waiting for a check; files; robot packages; limits of the account; refusals that are by design; what the server leaves out.

## A failed program

A program that fails saves no task and no environment draft. The functions that act at once have already done their work and stay: `addToMyLibrary`, `cloneRobot`, `publishEnvironment`, `deleteEnvironment`, `removeMyItem`, and every function of the other areas that changes something. So: do the changes that cannot be undone last, and look at the answer of each. A caught refusal (`try { ... } catch`) does not fail the program.

The reply of a successful program says which tasks and environments it saved. A task that could not be saved is listed with the reason (`notSaved`), and then the program is reported as failed.

## Clean up

Delete in this order: the tasks, then the environments they play, then the clones of My library the tasks placed. `deleteEnvironment` is refused while a task uses the environment, and a task in the trash still uses it until `purgeTask` deletes it for good (`trashTask` puts a task in the trash for 30 days; `purgeTask` cannot be undone, so ask the user first). This program removes the tasks, the room and the clone of the examples.

```js execute
async () => {
  const tasks = (await studio.listTasks()).filter((t) => t.title.startsWith("Skill example"));
  for (const t of tasks) { await studio.trashTask({ task: t.id }); await studio.purgeTask({ task: t.id }); }
  const rooms = (await studio.listEnvironments()).filter((e) => e.mine && e.name.startsWith("Skill example"));
  for (const room of rooms) await studio.deleteEnvironment(room.id);
  const clones = (await studio.listMyItems({ kind: "robots" })).filter((item) => item.isClone && item.displayName.startsWith("Skill example"));
  for (const clone of clones) await studio.removeMyItem({ id: clone.id });
  return { tasks: tasks.length, rooms: rooms.length, clones: clones.length };
}
```

## Tokens

A write token can call every function. An admin token does the same and also has its owner's administrator rights, as long as the owner is an administrator; only an administrator can make one, and the training of a robot (job kind `train`) needs it for now. A read token can call only the functions with `changes: false` in `reference.actions` and the readers of tasks and environments; every other function is refused with "This token can only read. Use a write token to change anything." Saving a task or an environment is refused too. Ask the user for a write token when the work needs one; do not look for another way.

```js execute read-token-reads
async () => ({ account: await studio.getAccount(), limits: await studio.myLibraryLimits(), tasks: await studio.listTasks() })
```

```js execute read-token-refused
async () => studio.addToMyLibrary({ id: "robots:ur5e" })
```

## Limits of a program

A program runs at most 10 seconds, calls at most 200 functions, may return at most 1 MB, and an answer of one function may be at most 2 MB. `edit(task, "batch", ...)` takes at most 100 commands. A request to the server may hold at most 2 MB. Return only the fields you need: `robotValueRows` and `readEnvironment` answer a lot. Calls of one user wait for each other, and more than a few waiting are refused: do not send programs in parallel.

## Credits

Some functions cost credits: their text begins "costs credits" (starting a job, training a policy, a sweep, a task reward). Never call one without the user's word, and say what it costs: `estimateJob` gives the cost before and `getMyCredits` shows the balance after. Stopping a run gives credits back.

For training on a saved draft, use `getTrainingDraft({ level })` with the task author's admin token. Show the saved task, selected environment and revision, and estimate with `task: { taskId, draftRevision }` from that review. Do not supply `taskVersion` as well. If the saved work changes, read it and show the new estimate before asking again; never switch to a published version without the author choosing it.

```js search
async () => reference.actions.filter((a) => /^costs credits/.test(a.description)).map(({ call }) => call)
```

## Waiting for a check

`cloneStatus` is the one answer that changes later: a clone is `waiting` until a worker has checked it. Ask again in a later program (or a later turn); never loop inside a program, which is stopped after 10 seconds. A clone can end `refused`: change it with `updateMyItem`.

## Files

A file of your own is prepared and uploaded on the author's computer by the local MCP companion (`robosim-asset-mcp`: `validateAssetPackage`, `beginAssetDraft`, `uploadAssetDraft`) or the CLI `robosim-asset-import` and `robosim-asset-upload` (rules, USDA guidance and upload limits: [other-areas.md](other-areas.md)); raw bytes are refused. It is never sent through `execute`, and the remote server never reads local files. A host without a local companion or command execution cannot upload: direct the author to Studio's file picker instead of asking for local paths, secrets or bytes. The user sets the write token as `ROBOSIM_API_KEY` in their own terminal or companion environment: never ask for it in the chat, print it, put it in a command or pass it as a tool argument. Uploading stops at the owner's review; the companion never accepts or publishes, and a ready upload is not acceptance.

## Robot packages

Uploading a [robot draft](robot-package.md) hands it to the owner for Inspect. It does not confirm, submit or publish the robot. Without the RoboSim repository there is no draft upload from the computer: the person uses the Studio's Upload robot page with their MJCF folder.

## Limits of the account

- A player keeps at most 20 environments (`You can keep at most 20 environments.`).
- My library holds a limited number of items, and a player may add a limited number of new items in 24 hours: `myLibraryLimits()` says how many.
- An item of the Library (a texture, type, uploaded model or older part) that is in Dev can be pinned by an administrator only.
- A name that is already taken gets a number in the id of an environment (`built:name_2`). Use the id the saving program reported.
- The server answers 5,000 requests of one key a day.

## Refusals that are by design

- `addToMyLibrary` has no version argument and refuses an item that is already in My library.
- Check [Start, Success and Failure](task.md#start-success-and-failure) before publishing. `publishTask` needs a win on the saved revision, not an earlier draft. `publishEnvironment` is refused while the draft has problems or would break a task.
- `setVisibility` refuses `link`; share a task with `createTaskShare`, whose token is the link and is shown once: give it to the user and write it nowhere else.
- The old training functions refuse and name the new call. Starting a training run ends in the Studio's own message that the training server is being built.
- A raw file upload is refused; only a prepared bundle is taken. `acceptAssetImport` accepts a prepared upload into the user's own catalog only (a texture takes no changes) and refuses `addJoints` and `fixedTo` changes: hinges and fixed attachments belong to the prepared physics (the model's nodes and the colliders' `physics:body`, [other-areas.md](other-areas.md#changing-a-saved-machine)), so prepare the asset again. Functions that need a file take one uploaded this way, never one sent through `execute`. The local companion's upload tools never call acceptance; the owner decides in Studio.
- The shared importer's USDA refusal is authoritative. A mesh or convex-hull collider is not supported by the current importer and must not be assumed; the current accepted forms and limits are in [other-areas.md](other-areas.md), and `validateAssetPackage` carries the same guidance before validation.
- `getMyCredits` is a read: it does not grant the month's credits.

## What the server leaves out

Functions only an administrator may call (cloud capacity, hidden seed sets, simulated runs), and the Studio's page plumbing (counts for a screen, the text of an edit by an AI). They are not in `reference.actions`: do not look for them.
