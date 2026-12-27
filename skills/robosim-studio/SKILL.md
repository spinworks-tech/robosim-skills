---
name: robosim-studio
description: Shows an AI agent how to work in RoboSim Studio through MCP search and execute. Covers environments, tasks, robot packages, adding and cloning robots, authoring recipe-owned operating and selection machines, transferring and assigning private policy revisions for inspection, and other Studio areas (Library, training, data, Arena, account). Read it before the first search or execute call for a RoboSim request.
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

## Which reference to read

| The request | Read |
| --- | --- |
| Make or change an environment: levels, walls and rooms, doors, windows, stairs, roofs, streets, cables, ground and water, textures, publish it | [references/environment.md](references/environment.md) |
| Make or change a task: robot, props, zones, rules, its room, cables, lights and play area | [references/task.md](references/task.md) |
| Put a robot of the Library into My library | [references/add-robot.md](references/add-robot.md) |
| Clone a robot or edit a copy | [references/clone-robot.md](references/clone-robot.md) |
| Prepare a new robot from MJCF, validate its recipe and upload a private draft for Inspect | [references/robot-package.md](references/robot-package.md) |
| Author operating modes or policy selection; transfer and assign a private policy to the declared `locomotion` role for inspection only (worked Beni and Go2 examples) | [references/robot-package.md](references/robot-package.md), “Operating modes and private policies” |
| Upload the user's own model or texture (prop, door, window, stairs, texture) | [references/other-areas.md](references/other-areas.md), "Files of your own" |
| Other policy operations, training, data, Arena, account, imports, publishing a task | [references/other-areas.md](references/other-areas.md) |
| Anything that failed, a refusal, a limit, credits, tokens | [references/traps.md](references/traps.md) |

Read [references/traps.md](references/traps.md) once before you change anything: some functions act at once, cost credits, or cannot be undone.

## Terms

- A **task** is what a player plays: an environment with a robot, props, zones and rules. A task is saved when the program that made it succeeds.
- An **environment** is the place a task is played in: the ground, water, and what is built on it: walls and rooms, doors and windows, stairs, roofs, streets, pieces and props. A built environment is saved as a draft and is published in a second step.
- The **Library** is what everybody can use: robots, environments, props, markers, surfaces and types. **My library** is the user's own copies. A **clone** copies the robot unchanged. Editing the copy is a separate action.
- A **prop** is an object a task places. A **policy** is a trained controller of a robot.
- A **skill button** is a bound control that asks a robot for a declared ability or for a skill of its policy. A policy skill uses one of eight shared player action slots (`action_1` to `action_8`) that the player binds in Settings, so the recipe gives it no key, pad or mouse gesture; `run_skill` still starts it.
- A **token** is the API key of the connection. A read token can only call functions that change nothing; a write token can call all of them.
