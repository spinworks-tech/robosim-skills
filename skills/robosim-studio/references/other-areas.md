# The other areas of the Studio

`reference.actions` lists the functions of every area except tasks and built environments, each with its `area`. These functions act at once: when the program fails later, what they did stays. Search them by area, then read the text of the ones you need.

```js search
async () => Object.entries(Object.groupBy(reference.actions, (a) => a.area)).map(([area, list]) => ({ area, count: list.length, changing: list.filter((a) => a.changes).length }))
```

The areas are: publishing and deleting tasks, sharing tasks and Community, policies, training, models, data, real robots, Arena, account, library and imports. Their functions take one object with named arguments, `studio.getMyCredits()` or `studio.listPolicies({ ... })`.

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

A file of your own (a GLB, USD, OBJ or MuJoCo XML file, at most 50 MB) does not go through `execute`. Send its bytes to the function `ai-asset-upload` of the RoboSim backend, with your token in the header `x-robosim-key`. `{backend}` is the address of the RoboSim backend that this server uses (the Supabase address: ask the user when you do not know it), and `{token}` your API key. A write token is needed, and a player may upload 20 files a day. `ext` is glb, usd, usda, usdc, usdz, obj or xml, `kind` is prop or part.

```http
POST {backend}/functions/v1/ai-asset-upload?ext=glb&kind=prop&name=box.glb
x-robosim-key: {token}
content-type: application/octet-stream

(the bytes of box.glb)
```

It answers `{ "uploadId": "...", "bytes": 1234 }`. Then `queueAssetImport({ upload: uploadId })` queues the import, `listMyImports()` shows it and `acceptAssetImport({ job })` adds the prop to the user's own props. While uploads are switched off, `queueAssetImport` says so:

```js execute
async () => {
  try {
    return { queued: await studio.queueAssetImport({ upload: "00000000-0000-0000-0000-000000000000" }) };
  } catch (error) {
    return { refused: String(error) };
  }
}
```
