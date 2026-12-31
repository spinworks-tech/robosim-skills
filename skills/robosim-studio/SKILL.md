---
name: robosim-studio
description: Shows an AI agent how to work in RoboSim Studio through MCP search and execute. Covers creating realistic 3D assets with complete PBR material maps, environments, tasks, robot packages, adding and cloning robots, authoring recipe-owned operating and selection machines, transferring and assigning private policy revisions for inspection, and other Studio areas (Library, training, data, Arena, account). Read it before creating assets or making the first search or execute call for a RoboSim request.
---

# RoboSim Studio

The server has two tools.

- `search` filters a list of everything the other tool can call. Its `code` is a JavaScript async function expression that reads the object `reference` and returns JSON.
- `execute` runs a program, a JavaScript async function expression, that calls the functions of the object `studio` and returns JSON. Every function is async. A program runs at most 10 seconds.

This skill gives the order of work and the traps. Confirm function signatures and availability with `search`, because the server is their current source.

```js search
async () => reference.functions.filter((f) => /Environment/.test(f.call)).map((f) => f.call)
```

`reference` has these lists: `blocks`, `shapes`, `things`, `robots`, `environments`, `functions` (tasks and environments), `commands` (of the function `edit`) and `actions` (every other area, each with `area`, `call`, `description` and `changes`, which is true when the function changes something).

## How to work

1. Read the user's request, then find the functions and ids with `search`. Return only the fields you need: a whole list is large.
2. Call functions with `execute`. Actions take one object with named arguments, for example `studio.listItems({ kind: "robots", search: "ur5e" })`. Functions for tasks and environments take positional arguments, for example `studio.addProp(environment, propId, [1.5, 0, 1.5], { yawDegrees: 90 })`. The text of each function in `reference` says which.
3. Look at the answer of every function you call, and return what the user needs to see.

```js execute
async () => studio.myLibraryLimits()
```

## Before publishing a task

Check that the saved rules cover [Start, Success and Failure](references/task.md#start-success-and-failure). Studio checks all three roles before enabling Publish, even if `check(task)` reports no problems. Win the final saved task in Studio Preview after the last edit.

## Warn about missing robot controls

Before **every robot import or upload**, check each motor group, including moving devices. **Always warn the user before proceeding** if a group lacks a controller, has no way for the player to drive it, or you cannot verify how the player controls it. Name the affected movement and say what will and will not work during manual play or takeover. Repeat unresolved warnings when handing over the draft. A valid recipe, successful replay or working gripper does not prove the player can move the arm. See [the robot control check](references/robot-package.md#check-player-control).

## Creating realistic assets

When the user asks you to make a 3D asset, produce a realistic, real-scale result even if they do not say "realistic". Apply this to props, building tools and surfaces, robots and their devices, including assets made as part of a larger task. Pass these requirements to any tool or agent making the asset.

- Model the construction a player can see. Give edges a small, scale-appropriate bevel to catch light. For example, a warehouse rack needs steel sections, beam connections, feet and fasteners, not just intersecting boxes. Keep visual detail separate from collision geometry.
- **Every visible material requires a complete physically based rendering (PBR) map set:** base colour without baked lighting, tangent-space normal, roughness, metallic and ambient occlusion (AO). Add emissive for glowing surfaces and opacity for cutouts or transparency. A tint, a flat placeholder or an unconnected image does not count. Uniform channels are valid when physically correct: intact paint is non-metallic, even on steel. Expose metal only where the paint is absent. Bake AO from the actual geometry.
- Check UVs, real-world texture scale and map alignment. Reopen the exported asset, verify the maps on **each** material, and inspect it under direct and indirect light at gameplay distance. Check edge highlights, joints, surface relief and shadow detail. Upload success is not a visual check.
- **Do not deliver or upload an AI-created asset with missing maps.** If the tools cannot create, preserve or verify the maps, tell the user which channels are missing or unverified and what is needed. Do not silently substitute a simpler asset. For an existing user file requested for upload only, report gaps without remaking it.

## Which reference to read

| The request | Read |
| --- | --- |
| Make or change an environment: levels, walls and rooms, doors, windows, stairs, roofs, streets, cables, ground and water, textures, publish it | [references/environment.md](references/environment.md) |
| Make, change or publish a task: robot, props, zones, rules, its room, cables, lights and play area | [references/task.md](references/task.md) |
| Put a robot of the Library into My library | [references/add-robot.md](references/add-robot.md) |
| Clone a robot or edit a copy | [references/clone-robot.md](references/clone-robot.md) |
| Prepare a new robot from MJCF, validate its recipe and upload a private draft for Inspect | [references/robot-package.md](references/robot-package.md) |
| Author operating modes or policy selection; transfer and assign a private policy to the declared `locomotion` role for inspection only (worked Beni and Go2 examples) | [references/robot-package.md](references/robot-package.md), “Operating modes and private policies” |
| Create or upload a model or texture (prop, door, window, stairs, texture) | [references/other-areas.md](references/other-areas.md), "Files of your own" |
| Make a `.glb` with no joints, or an item of an online source, into a machine that a button drives (a door, a barrier, a drawer) | [references/other-areas.md](references/other-areas.md), "A machine from a model with no joints" and "An item of an online source" |
| Prepare a training run as a model draft, reward what a robot's sensors measure, or train a policy that follows a forward, left or turn command | [references/other-areas.md](references/other-areas.md), "New model drafts" and "Rewards from a robot's sensors, and steering" |
| Other policy operations, training, data, Arena, account, imports | [references/other-areas.md](references/other-areas.md) |
| Anything that failed, a refusal, a limit, credits, tokens | [references/traps.md](references/traps.md) |

Read [references/traps.md](references/traps.md) once before you change anything: some functions act at once, cost credits, or cannot be undone.

## Terms

- A **task** is what a player plays: an environment with a robot, props, zones and rules. A task is saved when the program that made it succeeds.
- An **environment** is the place a task is played in: the ground, water, and what is built on it: walls and rooms, doors and windows, stairs, roofs, streets, pieces and props. A built environment is saved as a draft and is published in a second step.
- The **Library** is what everybody can use: robots, environments, props, markers, surfaces and types. **My library** is the user's own copies. A **clone** copies the robot unchanged. Editing the copy is a separate action.
- A **prop** is an object a task places. A **policy** is a trained controller of a robot.
- For policy uploads, require a real source and a license permitting commercial use. If the user wants to upload a non-commercial (NC) policy, explain that NC uploads are currently blocked. Suggest upgrading to a paid tier explicitly supporting private NC uploads once available. Do not recommend paying now, promise access, relabel the license or suggest that payment grants commercial rights.
- A **skill button** is a bound control that asks a robot for a declared ability or for a skill of its policy. A policy skill uses one of eight shared player action slots (`action_1` to `action_8`) that the player binds in Settings, so the recipe gives it no key, pad or mouse gesture; `run_skill` still starts it.
- A **token** is the API key of the connection. A read token can only call functions that change nothing; a write token can call all of them. An admin token, which only an administrator can make, also has its owner's administrator rights; training a robot (job kind `train`) needs one for now.
