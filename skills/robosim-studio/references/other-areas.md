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

## Files of your own

A prop, door, window, stairs or texture of the author's own is prepared on the author's computer by a small tool, `robosim-asset-import`, and sent from there by `robosim-asset-upload`. It never goes through `execute`. The remote MCP server cannot run programs or read files on the author's computer and accepts no raw file: if the host cannot run commands there, say that it cannot upload a file.

It needs Node.js 24 or newer and a write token (Studio > Account > Access tokens). The user sets the environment variable `ROBOSIM_API_KEY` to that token in their own terminal, where the upload command runs. Never ask for the token in the chat, never print it and never put it in a command. When the uploader says that `ROBOSIM_API_KEY` is not set, ask the user to set it (and to restart the AI app from that terminal, if the app does not see it) or to run the upload command themselves.

The two commands, with the exact address of the tool:

```text
npx --yes --package https://github.com/spinworks-tech/robosim-skills/releases/download/v1.2.2/robosim-asset-import.tgz robosim-asset-import prepare --kind prop --model ramp.glb --fields fields.json --out ramp-bundle
npx --yes --package https://github.com/spinworks-tech/robosim-skills/releases/download/v1.2.2/robosim-asset-import.tgz robosim-asset-upload --bundle ramp-bundle
```

`prepare` works offline and sends nothing. `--out` is a new or empty folder. A prop takes `--kind prop`; a door, window or stairs takes `--kind type --building door` (or `window`, `stairs`); a texture takes `--kind texture --image wall.png --tile 1.5`, where `--tile` is the real width in metres that one copy covers. `--help` in place of `prepare ...` lists every option.

A prop, door, window or stairs needs its physics, and `prepare` refuses without all four fields below. The density in kg/m3 is required: ask the user when you do not know what the object is made of, and do not guess it. `friction` (0 to 2) is required too: ask the user, or propose a value for the material and say that it is an assumption. `fields.json`:

```text
{ "density": 600, "material": "plywood", "friction": 0.6, "collision": "box" }
```

`collision` is `box` (a box around the model), `auto` (taken from the shape of a closed model) or `authored` (the colliders of a physics snippet). `volumeM3`, the volume of the material, is added when the tool asks for it, such as for a hollow model in a box. Instead of `--fields`, `--usda` takes a USDA physics snippet as written.

Before the upload of a prop, door, window or stairs, read `entry.size` (`[x, y, z]` in metres, y up) and `entry.physics.mass` (kg) in the output of `prepare` and tell the user both (a solid 1 m plywood crate at 600 kg/m3 weighs 600 kg). When they are far from the real object, the likely cause is the scale of the model.

A refusal ends the command with exit code 1 and says why on the error output. `prepare` answers one line of JSON, `{ "error": "...", "stage": "input|geometry|physics|bundle", "code": "..." }` (a missing density has the code `density_missing`): correct the file or the fields and run it again. The uploader answers in plain words; tell the user those words. On success it prints `{ "status": "ready", "jobId": "..." }`. The upload then waits for review in the Studio under Library > Assets, with the Status Processing.

A player may make 20 uploads, of 200 MiB together, a day and keep 500 MiB. When the server's message says something else, the message counts.

Then inspect the ready import with `listMyImports()` (each row carries `entryKind`: `props`, `types` or `textures`), review it with the user, and explicitly accept it with `acceptAssetImport({ job })` or reject it with `rejectImport({ job })`. `acceptAssetImport` adds the item to the user's own catalog, owned by the user (not a shared library item); through MCP it has no private option, so its visibility is public on the Hub. In Studio the owner can make an owned item private when their plan has private space. Hinges and fixed attachments are part of the prepared physics: change them there and prepare the asset again; `acceptAssetImport` refuses `addJoints` and `fixedTo`.

```js execute
async () => (await studio.listMyImports()).filter((job) => job.status === "ready").map(({ jobId, kind, entryKind, item }) => ({ jobId, kind, entryKind, item }))
```

```js execute
async () => {
  try {
    return { accepted: await studio.acceptAssetImport({ job: "00000000-0000-0000-0000-000000000000" }) };
  } catch (error) {
    return { refused: String(error) };
  }
}
```
