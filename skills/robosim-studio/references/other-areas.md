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

A prop, tool type or texture of the author's own is prepared on the author's computer by the local asset importer (the `RoboSim/tools/asset_import` CLI, shared with Studio) and submitted as a prepared bundle to the function `ai-asset-upload` of the RoboSim backend. It never goes through `execute`. The remote MCP server cannot run programs or read files on the author's computer and accepts no raw file: if the host cannot run the local importer, report that it cannot upload a file.

Preparation is offline and needs no Unity, Python or cloud job. A prop or tool type needs a USDA physics snippet with an explicit density; a missing density stops the preparation before anything is sent. `{backend}` is the address of the RoboSim backend that this server uses (the Supabase address: ask the user when you do not know it). A write token is needed, and a player may upload 20 files a day.

```text
node RoboSim/tools/asset_import/cli.ts prepare --kind prop --model ramp.glb --usda ramp.usda --out ramp-bundle
ROBOSIM_API_KEY={write token} SUPABASE_URL={backend} SUPABASE_ANON_KEY={anon key} node RoboSim/tools/asset_import/upload.ts --bundle ramp-bundle
```

The upload command puts the write token in the environment, never in an argument or a log, and prints `{ "status": "ready", "jobId": "..." }`. `{anon key}` is the backend's public anon key. An account signed in another way can set `SUPABASE_ACCESS_TOKEN` instead of `ROBOSIM_API_KEY`.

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
