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

For anything you create, follow [Creating realistic assets](../SKILL.md#creating-realistic-assets) before preparing the upload. In a GLB, embed the images and bind base colour (sRGB), normal (linear, tangent-space +Y), metallic-roughness and occlusion on each material. A single linear ORM image can serve both `occlusionTexture` (red) and `metallicRoughnessTexture` (green roughness, blue metallic); bind **both** slots. Check that export factors do not zero out the maps.

A prop, door, window, stairs or texture of the author's own is prepared on the author's computer, never through `execute` and never by the remote MCP server. The remote server cannot run programs or read files on the author's computer and accepts no raw bytes. There are two local routes:

- **Local MCP companion** (preferred when the host can run stdio MCP servers): the package exposes `robosim-asset-mcp`, a local stdio process with no listening port and three tools: `validateAssetPackage`, `beginAssetDraft` and `uploadAssetDraft`. It checks selected files, stages a prepared bundle, uploads only the missing files and returns the owner's Inspect link. Tool arguments never choose the folder, staging, destination or credential: the user sets `ROBOSIM_ASSET_ROOT` (folder holding the selected files; all tool paths are relative to it), `ROBOSIM_ASSET_STAGING` (private local staging, cleaned on expiry), `ROBOSIM_STUDIO_URL` (the Studio address including any path prefix, for Inspect links) and `ROBOSIM_API_KEY` (a write or admin token) in the companion's environment. In the repository, the upload server variables `SUPABASE_URL`, `SUPABASE_ANON_KEY` and `SUPABASE_ACCESS_TOKEN` work as for the CLI. The Studio address and upload server must both be local (loopback) or both be remote; a local Studio paired with the packaged default remote server is refused before any transfer. For a local stack with the packaged tool, set both `ROBOSIM_SERVER_URL` and `ROBOSIM_SERVER_ANON_KEY` to the local server; hosted Studio and Supabase hostnames need not match. `validateAssetPackage` reports the configured server origin as `uploadOrigin` before transfer. Ask for `validateAssetPackage` first: it reports findings and a handle without creating a remote job; `beginAssetDraft` takes the handle and answers a receipt (`uploadId`, `missing`, `missingFileCount`); `uploadAssetDraft` takes the same handle and receipt and answers `{ status: "ready", jobId, inspectUrl }` only when the upload is ready. A handle is bound to the configured account, destination and staged bytes, so a changed credential or destination, changed staged bytes or an expired handle needs a new validation. An interrupted transfer resumes with `beginAssetDraft` and the same unchanged handle. Never put the token in a command, chat, URL query, log or tool argument.
- **CLI** (when the host runs commands instead): `robosim-asset-import` prepares a bundle folder and `robosim-asset-upload` sends it. The two commands, with the exact address of the tool:

```text
npx --yes --package https://github.com/spinworks-tech/robosim-skills/releases/download/v1.2.3/robosim-asset-import.tgz robosim-asset-import prepare --kind prop --model ramp.glb --fields fields.json --out ramp-bundle
npx --yes --package https://github.com/spinworks-tech/robosim-skills/releases/download/v1.2.3/robosim-asset-import.tgz robosim-asset-upload --bundle ramp-bundle
```

Without a local companion or a command host, say that the host cannot read local files and direct the author to Studio's existing file picker (Library > Assets > Add asset, `/library/assets/add`). Never ask the author to send local paths, secrets or file bytes to the remote server.

Both local routes need Node.js 24 or newer and a write or admin token (Studio > Account > Access tokens). The user sets `ROBOSIM_API_KEY` in their own terminal or companion configuration, never in chat or a command argument. When the companion or uploader says `ROBOSIM_API_KEY` is not set, ask the user to set it (and restart the assistant app from that terminal if it does not see it) or to run the upload themselves.

`prepare` works offline and sends nothing. `--out` is a new or empty folder. A prop takes `--kind prop`; a door, window or stairs takes `--kind type --building door` (or `window`, `stairs`). `--help` in place of `prepare ...` lists every option. For the local companion, `validateAssetPackage` takes `kind` (`prop`, `type` or `texture`), the selected `model` or `image`/`bump`/`shine` paths relative to the authorized root, `building` for a type, `tile` for a texture, and either `fields` or `usda`. Its tool description carries the current USDA authoring guidance before validation.

For a standalone texture use `--kind texture --image wall.png --bump wall-normal.png --shine wall-smoothness.png --tile 1.5` (or the companion's `image`, `bump`, `shine` and `tile`), where `--tile` is the real width in metres that one copy covers. Supply smoothness (one minus roughness), not roughness or a packed ORM image, for `--shine`. This route fixes metallic to zero and AO to fully unoccluded. If those values do not match the material, stop and explain the limitation. For a model, use an embedded GLB material instead.

A prop, door, window or stairs needs its physics, and both routes refuse without all four fields below. The density in kg/m3 is required: ask the user when you do not know what the object is made of, and do not guess it. `friction` (0 to 2) is required too: ask the user, or propose a value for the material and say that it is an assumption. `fields`:

```text
{ "density": 600, "material": "plywood", "friction": 0.6, "collision": "box" }
```

`collision` is `box` (a box around the model), `auto` (taken from the shape of a closed model) or `authored` (the colliders of a physics snippet). `volumeM3`, the volume of the material, is added when the tool asks for it, such as for a hollow model in a box. Instead of fields, `--usda` / `usda` takes an authored USDA physics snippet file.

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

Then inspect the ready import with `listMyImports()` (each row carries `entryKind`: `props`, `types` or `textures`), review it with the user, and explicitly accept it with `acceptAssetImport({ job })` or reject it with `rejectImport({ job })`. The local companion never accepts or publishes: only the owner's explicit Save in Studio or a separate explicit acceptance function does. `acceptAssetImport` adds the item to the user's own catalog, owned by the user (not a shared library item); through MCP it has no private option, so its visibility is public on the Hub. In Studio the owner can make an owned item private when their plan has private space. Hinges and fixed attachments are part of the prepared physics: change them there and prepare the asset again; `acceptAssetImport` refuses `addJoints` and `fixedTo`.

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
