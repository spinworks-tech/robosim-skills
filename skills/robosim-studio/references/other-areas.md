# The other areas of the Studio

`reference.actions` lists the functions of every area except tasks and built environments, each with its `area`. These functions act at once: when the program fails later, what they did stays. Search them by area, then read the text of the ones you need.

```js search
async () => Object.entries(Object.groupBy(reference.actions, (a) => a.area)).map(([area, list]) => ({ area, count: list.length, changing: list.filter((a) => a.changes).length }))
```

The areas are: publishing and deleting tasks, sharing tasks and Community, policies, training, models, data, real robots, Arena, account, library, imports and robot packages. Their functions take one object with named arguments, `studio.getMyCredits()` or `studio.listPolicies({ ... })`.

For a new robot use [robot-package.md](robot-package.md). Policies are separate and require an exact published robot version.

```js search
async () => reference.actions.filter((a) => a.area === "policies").map(({ call, changes }) => ({ call, changes }))
```

## Account and credits

`getAccount()` answers the user's plan with its limits and the credits that are left. `getMyCredits()` answers the credits in full and gives nobody the month's credits again (it is a read).

```js execute
async () => {
  const account = await studio.getAccount();
  const credits = await studio.getMyCredits();
  return { plan: account.plan.name, available: account.credits.available, balance: credits.balance };
}
```

## New model drafts

A model draft is what the Studio's New model page holds: how the model learns (`demonstrations`, `twin`, `both` or `corrections`), its data, what the policy sees and controls, and the run. You can do what the page does except confirm a section, which only the person does. There is one function for each setting, and `listModelDrafts`, `newModelDraft`, `openModelDraft`, `readModelDraft`, `deleteModelDraft`, `modelDraftOptions` (what can be chosen), `checkModelDraft`, `priceModelDraft` and `startModelDraft`; search `reference.modelDrafts` for their arguments and for which ways each applies to. Ids come from `listTasks`, `listDatasets`, `listMyModels`, `listMyCorrectionSets` and `listBaseModels`.

A program that succeeds saves the drafts it made or changed and answers with a link to each: give the link to the user. When the draft was saved by someone else meanwhile, the answer says so: open it again and make the change again. `startModelDraft` costs credits, so ask the user first; `priceModelDraft` says how many.

```js execute
async () => {
  const draft = await studio.newModelDraft("demonstrations");
  await studio.setName(draft, "Skill example model");
  await studio.chooseTechnique(draft, "bc");
  const { sections } = await studio.checkModelDraft(draft);
  return sections.map(({ id, problems }) => ({ id, problems }));
}
```

## Rewards from a robot's sensors, and steering

For a draft that learns in the twin. Both work on the task's main robot, so choose the task first (a saved draft, `setTask(draft, id, "draft")`, needs an admin token of the task's author; without a source it is the published version), then read `robots[]` of `modelDraftOptions(draft)`: `measurable` lists every reading a reward can use (sensor, channel, quantity, unit) and `commandAxes` the directions the robot can be steered in, each with its widest range. Use only what these lists give. An empty `measurable` means that no sensor of the robot gives such a reading at a stated rate; an empty `commandAxes`, that the robot declares no command values. Both are fixed in the robot's recipe, never in the draft.

- **Measurement reward.** `addMeasurement(draft, values, weight)`. `values` names the reading, then what is good: `min`, `max` or both, or the same number in both for a target; or `command` with the axis that the reading must follow (`forward`, `left` or `turn`, matching the quantity), never together with `min` or `max`. It pays the whole weight inside the range and less the further outside; `tolerance`, in the reading's own unit, says how fast it falls: about a quarter of the pay is left at one tolerance. `check1` and `check2` are conditions, each a reading with `min`, `max` or both: while one fails, the reward pays nothing. A recipe holds at most 4 measurements.
- **Steering.** `setCommand(draft, true)` trains the policy to follow a command with every axis the robot has. The full form is `setCommand(draft, on, forward, left, turn, holdSeconds, zeroShare)`, with `null` for what you leave out. To choose the axes, give only those: `setCommand(draft, true, { min: -0.5, max: 0.5 }, null, {})` steers forward (m/s) and turn (rad/s), and `{}` is the robot's full range. `holdSeconds`, `{ min, max }`, is how long one command is held, `zeroShare` how often it is zero, from 0 to 1. The policy sees the command without an observation of its own. A command alone pays nothing: add a measurement that follows each axis, or the policy has no reason to obey.
- `setMeasurement(draft, id, values, weight)` replaces `values` whole, so send all of them, and send `weight` again too: without it the reward has none. The ids are in `readModelDraft`.
- Heights are measured from the world's zero, not from the floor under the robot. Do not guess a target height or a tolerance: take it from the robot's maker or ask the user.

To train a robot such as Beni to drive where it is told and stay up:

```text
await studio.setCommand(draft, true)
const forward = { sensor: "base", channel: "linearVelocity", quantity: "forward" }
const turn = { sensor: "base", channel: "angularVelocity", quantity: "turn" }
const upright = { sensor: "base", channel: "height", quantity: "value", min: LOWEST_HEIGHT }
await studio.addMeasurement(draft, { ...forward, command: "forward", tolerance: FORWARD_TOLERANCE, check1: upright }, 2)
await studio.addMeasurement(draft, { ...turn, command: "turn", tolerance: TURN_TOLERANCE, check1: upright }, 1)
return studio.checkModelDraft(draft)
```

An attempt should also end when the robot falls. That is a rule of the task, not a reward: see [task.md](task.md), "Touches the environment".

```js execute
async () => {
  const saved = (await studio.listTasks()).find((t) => t.title === "Skill example task, renamed");
  const draft = await studio.newModelDraft("twin");
  await studio.setName(draft, "Skill example twin model");
  await studio.setTask(draft, saved.id, "draft");
  const { robots } = await studio.modelDraftOptions(draft);
  if (robots.length === 0) return (await studio.checkModelDraft(draft)).sections.flatMap(({ problems }) => problems);
  return robots.map(({ id, measurable, commandAxes }) => ({ id, measurable, commandAxes }));
}
```

## Files of your own

For anything you create, follow [Creating realistic assets](../SKILL.md#creating-realistic-assets) before preparing the upload. In a GLB, embed the images and bind base colour (sRGB), normal (linear, tangent-space +Y), metallic-roughness and occlusion on each material. A single linear ORM image can serve both `occlusionTexture` (red) and `metallicRoughnessTexture` (green roughness, blue metallic); bind **both** slots. Check that export factors do not zero out the maps.

A prop, door, window, stairs or texture of the author's own is prepared on the author's computer, never through `execute` and never by the remote MCP server. The remote server cannot run programs or read files on the author's computer and accepts no raw bytes. There are two local routes:

- **Local MCP companion** (preferred when the host can run stdio MCP servers): the package exposes `robosim-asset-mcp`, a local stdio process with no listening port and three tools: `validateAssetPackage`, `beginAssetDraft` and `uploadAssetDraft`. It checks selected files, stages a prepared bundle, uploads only the missing files and returns the owner's Inspect link. Tool arguments never choose the folder, staging, destination or credential: the user sets `ROBOSIM_ASSET_ROOT` (folder holding the selected files; all tool paths are relative to it), `ROBOSIM_ASSET_STAGING` (private local staging, cleaned on expiry), `ROBOSIM_STUDIO_URL` (the Studio address including any path prefix, for Inspect links) and `ROBOSIM_API_KEY` (a write or admin token) in the companion's environment. In the repository, the upload server variables `SUPABASE_URL`, `SUPABASE_ANON_KEY` and `SUPABASE_ACCESS_TOKEN` work as for the CLI. The Studio address and upload server must both be local (loopback) or both be remote; a local Studio paired with the packaged default remote server is refused before any transfer. For a local stack with the packaged tool, set both `ROBOSIM_SERVER_URL` and `ROBOSIM_SERVER_ANON_KEY` to the local server; hosted Studio and Supabase hostnames need not match. `validateAssetPackage` reports the configured server origin as `uploadOrigin` before transfer. Ask for `validateAssetPackage` first: it reports findings and a handle without creating a remote job; `beginAssetDraft` takes the handle and answers a receipt (`uploadId`, `missing`, `missingFileCount`); `uploadAssetDraft` takes the same handle and receipt and answers `{ status: "ready", jobId, inspectUrl }` only when the upload is ready. A handle is bound to the configured account, destination and staged bytes, so a changed credential or destination, changed staged bytes or an expired handle needs a new validation. An interrupted transfer resumes with `beginAssetDraft` and the same unchanged handle. Never put the token in a command, chat, URL query, log or tool argument.
- **CLI** (when the host runs commands instead): `robosim-asset-import` prepares a bundle folder and `robosim-asset-upload` sends it. The two commands, with the exact address of the tool:

```text
npx --yes --package https://github.com/spinworks-tech/robosim-skills/releases/download/v1.2.5/robosim-asset-import.tgz robosim-asset-import prepare --kind prop --model ramp.glb --fields fields.json --out ramp-bundle
npx --yes --package https://github.com/spinworks-tech/robosim-skills/releases/download/v1.2.5/robosim-asset-import.tgz robosim-asset-upload --bundle ramp-bundle
```

Without a local companion or a command host, say that the host cannot read local files and direct the author to Studio's existing file picker (Library > Assets > Add asset, `/library/assets/add`). Never ask the author to send local paths, secrets or file bytes to the remote server.

Both local routes need Node.js 24 or newer and a write or admin token (Hub > Account > Access tokens); only `fetch`, below, also takes a read token. The user sets `ROBOSIM_API_KEY` in their own terminal or companion configuration, never in chat or a command argument. When the companion or uploader says `ROBOSIM_API_KEY` is not set, ask the user to set it (and restart the assistant app from that terminal if it does not see it) or to run the upload themselves.

`prepare` works offline and sends nothing. `--out` is a new or empty folder. A prop takes `--kind prop`; a door, window or stairs takes `--kind type --building door` (or `window`, `stairs`). Below, `robosim-asset-import` and `robosim-asset-upload` stand for these two commands up to the tool's name; `--help` after either lists every option. For the local companion, `validateAssetPackage` takes `kind` (`prop`, `type` or `texture`), the selected `model` or `image`/`bump`/`shine` paths relative to the authorized root, `building` for a type, `tile` for a texture, and either `fields` or `usda`. Its tool description carries the current USDA authoring guidance before validation.

For a standalone texture use `--kind texture --image wall.png --bump wall-normal.png --shine wall-smoothness.png --tile 1.5` (or the companion's `image`, `bump`, `shine` and `tile`), where `--tile` is the real width in metres that one copy covers. Supply smoothness (one minus roughness), not roughness or a packed ORM image, for `--shine`. This route fixes metallic to zero and AO to fully unoccluded. If those values do not match the material, stop and explain the limitation. For a model, use an embedded GLB material instead.

A prop, door, window or stairs needs its physics, and both routes refuse without all four fields below. The density in kg/m3 is required: ask the user when you do not know what the object is made of, and do not guess it. `friction` (0 to 2) is required too: ask the user, or propose a value for the material and say that it is an assumption. When you cannot ask (nobody is there to answer), take the density and friction published for the material the object is clearly made of, and say in your answer which values you assumed and for what material, so the user can correct them; when you cannot tell the material, do not upload, and say what is missing. `fields`:

```text
{ "density": 600, "material": "plywood", "friction": 0.6, "collision": "box" }
```

`collision` is `box` (a box around the model), `auto` (taken from the shape of a closed model) or `authored` (the colliders of a physics snippet). `volumeM3`, the volume of the material, is added when the tool asks for it, such as for a hollow model in a box. Instead of fields, `--usda` / `usda` takes an authored USDA physics snippet file, which holds your own colliders ([below](#a-machine-from-a-model-with-no-joints)).

**USDA physics snippet guidance (current checkout shared importer rules, not an MCP grammar):** this describes the current checkout; older released packages accept only `def Cube` colliders and refuse `def Mesh` colliders. The input is the self-contained GLB plus a restricted `#usda 1.0` file. Use metres, Y up, `defaultPrim = "Physics"` and one top-level `def Scope "Physics"`. In that scope give `custom double physics:density` (kg/m3, above 0 and at most 25,000; required), `custom string physics:material`, `custom double physics:friction` (0 to 2), `custom token physics:collision` (`"auto"`, `"box"` or `"authored"`) and optional `custom double physics:volumeM3` (above 0 and at most 1,000,000 m3). The file is at most 65,536 characters; no external references, composition or standalone USD. Authored colliders are named children under a Colliders scope and authored joints named children under a Joints scope; those scopes hold only those named child entries. Current checkout guidance for `"authored"`: the Colliders scope accepts named `def Cube` and `def Mesh` children, at most 128 colliders in total across both shapes (128 mixed shapes total); the Joints scope accepts named `def Xform` entries (at most 64 joints) for hinge or slide joints. Both collider kinds share optional `xformOp:translate`, `xformOp:orient` and `xformOp:scale`, listed in `xformOpOrder` in the order translate, orient, scale when set, plus `physics:body`, `physics:friction` (0 to 2) and `physics:solref` (a positive time constant and damping ratio). A moving body named by `physics:body` other than the root `prop` must match a visible node name in the model and own a collider; a joint cannot sit on the root `prop`. A `def Cube` collider takes `size` (one positive uniform size) and uses the shared transform and contact settings. A `def Mesh` collider takes `prepend apiSchemas = ["PhysicsCollisionAPI", "PhysicsMeshCollisionAPI"]`, `uniform token subdivisionScheme = "none"`, `uniform token physics:approximation = "convexHull"`, `point3f[] points`, `int[] faceVertexCounts` and `int[] faceVertexIndices`. Each mesh must be one closed, consistently wound, convex solid; split concavities into separate convex pieces. A hull holds at most 4096 vertices and 4096 triangles, and all mesh colliders together hold at most 65536 triangles. The shared parser stays authoritative: the companion's `validateAssetPackage` description includes this guide and its validation refusal carries the shared parser's exact stage `physics` message. A valid authored mixed example with Cube and Mesh colliders (the tested box-and-winder fixture):

```text
#usda 1.0
(
    defaultPrim = "Physics"
    metersPerUnit = 1
    upAxis = "Y"
)
def Scope "Physics"
{
    custom double physics:density = 500
    custom string physics:material = "Carpet"
    custom double physics:friction = 0.6
    custom double physics:volumeM3 = 0.064
    custom token physics:collision = "authored"
    def Scope "Colliders"
    {
        def Cube "Straight"
        {
            double size = 1
            double3 xformOp:translate = (0.4, 0.05, -0.15)
            float3 xformOp:scale = (0.8, 0.1, 0.3)
            uniform token[] xformOpOrder = ["xformOp:translate", "xformOp:scale"]
        }
        def Mesh "Winder" (
            prepend apiSchemas = ["PhysicsCollisionAPI", "PhysicsMeshCollisionAPI"]
        )
        {
            uniform token subdivisionScheme = "none"
            uniform token physics:approximation = "convexHull"
            point3f[] points = [
                (0,0,0), (0.8,0,0), (0,0,0.5),
                (0,0.2,0), (0.8,0.2,0), (0,0.2,0.5)
            ]
            int[] faceVertexCounts = [3,3,4,4,4]
            int[] faceVertexIndices = [
                0,1,2, 3,5,4, 0,3,4,1, 1,4,5,2, 2,5,3,0
            ]
        }
    }
}
```

A valid authored example for a model whose visible node is named `box`, with box colliders and a hinge joint:

```text
#usda 1.0
(
    defaultPrim = "Physics"
    metersPerUnit = 1
    upAxis = "Y"
)

def Scope "Physics"
{
    custom double physics:density = 600
    custom string physics:material = "plywood"
    custom double physics:friction = 0.6
    custom token physics:collision = "authored"
    def Scope "Colliders"
    {
        def Cube "Platform"
        {
            double size = 1
            double3 xformOp:translate = (0, 0.25, 0)
            float3 xformOp:scale = (0.6, 0.5, 0.2)
            uniform token[] xformOpOrder = ["xformOp:translate", "xformOp:scale"]
        }
        def Cube "Flap"
        {
            double size = 1
            double3 xformOp:translate = (0, 0.55, 0)
            float3 xformOp:scale = (0.6, 0.05, 0.2)
            uniform token[] xformOpOrder = ["xformOp:translate", "xformOp:scale"]
            custom token physics:body = "box"
        }
    }
    def Scope "Joints"
    {
        def Xform "LidHinge"
        {
            custom token physics:type = "hinge"
            custom double3 physics:axis = (0, 1, 0)
            custom double3 physics:pos = (0, 0.55, 0)
            custom double2 physics:range = (0, 1.5708)
            custom double physics:damping = 0.3
            custom token physics:body = "box"
        }
    }
}
```

Before the upload of a prop, door, window or stairs, read the findings from `validateAssetPackage` or the output of `prepare`: `size`/`entry.size` (`[x, y, z]` in metres, y up) and `physics.mass`/`entry.physics.mass` (kg), and tell the user both (a solid 1 m plywood crate at 600 kg/m3 weighs 600 kg). The companion's findings give `dimensions`, `mass`, `density`, `collision`, image maps and files. When they are far from the real object, the likely cause is the scale of the model.

A refusal says why and names the input to correct: the CLI exits 1 with `{ "error": "...", "stage": "input|geometry|physics|bundle", "code": "..." }` on the error output, and the companion tool returns an error with the same `error`, `stage` and `code` (plus the shared USDA guidance for a physics refusal). A missing density has the code `density_missing`. Correct the file or the fields and validate or run it again. On upload success the CLI prints `{ "status": "ready", "jobId": "..." }` and the companion returns `{ "status": "ready", "jobId": "...", "inspectUrl": "..." }`. The upload waits for review in the Studio under Library > Assets.

A player may make 20 uploads, of 200 MiB together, a day and keep 500 MiB. When the server's message says something else, the message counts.

Then inspect the ready import with `listMyImports()` (each row carries `entryKind`: `props`, `types` or `textures`), review it with the user, and explicitly accept it with `acceptAssetImport({ job })` or reject it with `rejectImport({ job })`. The local companion never accepts or publishes: only the owner's explicit Save in Studio or a separate explicit acceptance function does. `acceptAssetImport` adds the item to the user's own catalog, owned by the user (not a shared library item). `private: true` keeps it private, which needs a plan with private space (without one the call is refused and nothing is saved); left out, it is public on the Hub: ask the user which.

```js execute
async () => (await studio.listMyImports()).filter((job) => job.status === "ready").map(({ jobId, kind, entryKind, item }) => ({ jobId, kind, entryKind, item }))
```

### A machine from a model with no joints

A `.glb` whose moving parts are nodes of their own becomes a machine (a door, a barrier, a drawer) that a task drives. You say where the parts are in each state; the tool works out the hinges and slides. The example is a parking barrier in two nodes: `post`, 0.2 x 1 x 0.2 m, which stays, and `arm`, 2.15 x 0.08 x 0.08 m at 0.9 m height beside it, which turns up.

**1. Look.**

```text
robosim-asset-import look --model barrier.glb
```

It prints the `size`, the `maps`, what the importer refuses (`refused`) and every part with its `box` (`min`, `max`, `size`), `center`, `corners` and `edges`, in metres in the model's own frame (y up). If what should move is not a part of its own, the user has to split it in a modelling tool.

**2. Write the colliders**, `barrier.usda`, **and the states and motor**, `barrier.states.json`.

```text
#usda 1.0
(
    defaultPrim = "Physics"
    metersPerUnit = 1
    upAxis = "Y"
)

def Scope "Physics"
{
    custom double physics:density = 7850
    custom string physics:material = "steel"
    custom double physics:friction = 0.5
    custom token physics:collision = "authored"
    custom double physics:volumeM3 = 0.004
    def Scope "Colliders"
    {
        def Cube "Post"
        {
            double size = 1
            double3 xformOp:translate = (0, 0.5, 0)
            float3 xformOp:scale = (0.2, 1, 0.2)
            uniform token[] xformOpOrder = ["xformOp:translate", "xformOp:scale"]
        }
        def Cube "Arm"
        {
            double size = 1
            custom token physics:body = "arm"
            double3 xformOp:translate = (0.925, 0.9, 0.14)
            float3 xformOp:scale = (2.15, 0.08, 0.08)
            uniform token[] xformOpOrder = ["xformOp:translate", "xformOp:scale"]
        }
    }
}
```

- The `Physics` scope needs `density` (kg/m3), `material`, `friction` and `collision`; `"authored"` means the colliders below. `volumeM3` is the volume of the material (mass = density x volume): without it the model must be closed, and everything inside it counts as material.
- A collider is a box, `def Cube "<name>"` (letters, digits, `_`), in `def Scope "Colliders"`. With `size = 1`, `xformOp:scale` is its full sides and `xformOp:translate` its middle, both from the part's `box` in `look`. A turned box also has `quatf xformOp:orient = (w, x, y, z)`. `xformOpOrder` lists the operations present, in the order translate, orient, scale.
- `physics:body` names the part that moves with the collider; without it the collider stays still. A handle that is a child node of `arm` moves with it, so its colliders name `arm` too. A name with other characters than letters, digits and `_` cannot be written: rename the node. A moving part you write no collider for gets one box around it.
- When a part moves, no two of your colliders may overlap; touching is fine. A collider that does not touch its part is refused; one that reaches into empty space, or a place of a part that no collider covers, is warned about.
- `"box"` (also from `--fields`) puts one box round everything that stays still, which fills a doorway or a frame: write colliders there.

```text
{
  "states": [
    { "name": "Down", "parts": [{ "part": "arm", "pivot": [0, 0.9, 0.14] }] },
    { "name": "Raised", "parts": [{ "part": "arm", "rotation": [0, 0, 85] }] }
  ],
  "motors": [{ "part": "arm", "name": "Lift", "speed": 45, "strength": 150, "response": 10 }]
}
```

- A state lists where each part is: `pivot`, the point it turns about (three numbers, or `center`, `corner-3`, `edge-7` from `look`), `rotation` in degrees and `position` in metres (a drawer slides: `"position": [0, 0, 0.4]`), along the part's own axes. A part left as modelled has neither. A pivot left out is the one the part has in an earlier state. A right-hand turn is positive: here `z` points at the viewer of the front picture, so 85 lifts the arm's right end.
- A motor: `speed` in degrees per second (a turn) or metres per second (a slide), `strength` in N·m or N (enough for the part's weight times its distance from the pivot), `response` per second. A part with several movements also needs `"state"` or `"type"` (`hinge`, `slide`).

**3. Prepare with pictures.** `--out` and `--pictures` are new or empty folders.

```text
robosim-asset-import prepare --kind prop --name barrier --model barrier.glb --usda barrier.usda --states barrier.states.json --out barrier-bundle --pictures barrier-pictures
```

It writes `barrier-bundle/device.json` (the motors and states) and prints, beside the manifest, `moving` (the parts, states and motors it made), `pictures` and, when there are any, `colliderWarnings`. A refusal names what is wrong (`error`, `code`); when a collider refuses the model, it also lists `colliders`, and the pictures are written all the same.

**4. Look at the pictures** (open the PNG files) **and the warnings** before the upload: `front.png`, `side.png`, `above.png` show each part's colliders in its colour (`pictures.colours`), and `state-*.png` each state, with the dashed outline where a part started. Check that the colliders lie on the model, that each state is what the user means and that nothing passes through another part. Correct the files and prepare again; tell the user the warnings you leave.

**5. Upload.** It answers `{ "status": "ready", "jobId": "..." }`.

```text
robosim-asset-upload --bundle barrier-bundle
```

**6. Accept with the device**: `changes.device` is the whole of `device.json` (add `private: true` for a private item). The answer's `catalogId` and `entryId`, joined by `:`, are the prop's id. A `device` the check refuses (`code: message`) saves nothing.

```js execute
async () => {
  const job = (await studio.listMyImports()).find((j) => j.status === "ready" && j.item === "barrier")?.jobId;
  if (!job) return "upload the barrier first (step 5)";
  const state = (name, value) => ({ name, holdSeconds: 0, conditions: [{ on: { kind: "joint", ref: "arm_hinge" }, test: "about", value, tolerance: 0.0873 }] });
  const device = {
    motors: [{ name: "Lift", joint: "arm_hinge", speed: 0.785398, strength: 150, response: 10 }],
    readings: [],
    states: [state("Down", 0), state("Raised", 1.48353)],
  };
  return studio.acceptAssetImport({ job, changes: { device } });
}
```

**7. Place it, and 8. drive the motor from an event.** A button is a prop of the Library; its states are in `getItem(...).doc.device.states`. In `driveMotor` the speed is the device's (`motors[].speed`: rad/s for a turn, m/s for a slide), not the states file's degrees, and `to` is a state. The task here uses a room of [environment.md](environment.md). An uploaded prop stands loose: see [Fixed in place](task.md#fixed-in-place) for one that must not move or tip over.

A Library item's `source` texts give directions in the item's own MuJoCo frame (z up), not in a task's frame (y up): with `yawDegrees` 0, its x is the task's x, its y the task's z and its z up. The wall push button's travel "along -x" is in that frame: at `yawDegrees` 0 it faces the task's +x and is pressed towards -x.

```js execute
async () => {
  const barrier = (await studio.listMyItems({ kind: "props" })).find((item) => item.displayName === "barrier");
  if (!barrier) return "accept the barrier first (step 6)";
  const button = (await studio.listItems({ kind: "props", search: "push button" })).items[0];
  const [pressed] = (await studio.getItem({ id: button.id })).doc.device.states;
  const [motor] = (await studio.getItem({ id: barrier.id })).doc.device.motors;
  const room = (await studio.listEnvironments()).find((e) => e.mine && e.name === "Skill example room");
  const task = await studio.newTask({ title: "Skill example barrier", environmentId: room.id });
  await studio.placeRobot(task, "robots:ur5e", [1, 0, 1]);
  const gate = await studio.placeProp(task, barrier.id, [1, 0, 3]);
  const push = await studio.placeProp(task, button.id, [1.6, 0, 1]);
  const drive = (to) => ({ kind: "driveMotor", thing: gate, motor: motor.name, speed: motor.speed, to, repeat: "once" });
  await studio.edit(task, "addRule", {
    name: "Raise the barrier",
    when: [{ kind: "onPropState", thing: push, state: pressed.name, turns: "on" }],
    do: [drive("Raised"), { kind: "waitFor", trigger: { kind: "onPropState", thing: gate, state: "Raised", turns: "on" } }, { kind: "wait", seconds: 4 }, drive("Down")],
  });
  return studio.check(task);
}
```

### An item of an online source

An item of a source is not on the computer yet: import it, download the import, pose it there, and accept it with what `pose` wrote.

```js search
async () => reference.actions.filter((a) => a.area === "imports").map(({ call, changes }) => ({ call, changes }))
```

**1. List, queue, wait.**

```text
async () => {
  const source = (await studio.listImportSources()).find((s) => s.sourceId !== "uploaded_files");
  const page = await studio.listSourceItems({ source: source.sourceId, search: "fridge" });   // { items: [{ commit, item, name, cannotImport, ... }], next, total }
  const found = page.items.find((i) => !i.cannotImport);
  return studio.queuePropImport({ source: source.sourceId, commit: found.commit, item: found.item });   // { status, jobId }
}
```

`status: "linked"` means the item is in the Library already and is now in the user's catalog: there is no import. Else read `listMyImports()` in a later program until the job's `status` is `ready`.

**2. Fetch** the import into a new folder, and **pose** it. Without `--states`, `pose` lists the parts and their points, as `look` does; with a states file it writes `changes.json` into the folder, with any hinge or slide the states need. Look at its pictures and `colliderWarnings`.

```text
robosim-asset-upload fetch --job <jobId> --out item
robosim-asset-import pose --bundle item
robosim-asset-import pose --bundle item --states item.states.json --pictures item-pictures
```

**3. Accept**: `acceptImport({ job, changes })`, where `changes` is the whole of `item/changes.json`. Then place it and drive it as in steps 7 and 8.

### Changing a saved machine

An uploaded asset has no events of its own, and its hinges, slides and fixed attachments are part of its prepared physics: to change those, prepare and upload it again (`acceptAssetImport` refuses `addJoints` and `fixedTo`). What is fixed to what comes from the model and the colliders: a node that is a child of a moving node moves with it, and its colliders name that moving node in `physics:body`; a collider without `physics:body` stays still with the frame. To attach a part to a moving one, make it a child of that node in a modelling tool. Its motors and states, and those of a copy of a machine, are changed with `updateMyItem({ id, device })` (`device` replaces the whole device). An uploaded one is changed in place, as a new version of the same item; `device: null` takes its machine away. A task keeps the version it pins: `previewItemUpdates(task)` shows what moving it to the newest versions would change, and `updateItems(task)` does it ([task.md](task.md)). The fields of a `device`, with complete examples and a small task, are `reference.assetDevice` of the tool `search`.
