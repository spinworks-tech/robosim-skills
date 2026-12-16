---
name: robosim-studio
description: Shows an AI agent how to work in the RoboSim Studio through its MCP server (the tools search and execute). Covers building and publishing an environment, building a task, adding a robot to My library, cloning a robot with changed values and devices, and the Studio's other areas (Library, policies, training, data, Arena, account). Use it when a request is about RoboSim tasks, environments, props, robots, policies or the Library, and before the first call of search or execute.
---

# RoboSim Studio

The server has two tools.

- `search` filters a list of everything the other tool can call. Its `code` is a JavaScript async function expression that reads the object `reference` and returns JSON.
- `execute` runs a program, a JavaScript async function expression, that calls the functions of the object `studio` and returns JSON. Every function is async. A program runs at most 10 seconds.

This skill gives the order of work and the traps. It lists no functions: read them with `search`, because the server is their only complete and current source.

```js search
async () => reference.functions.filter((f) => /Environment/.test(f.call)).map((f) => f.call)
```

`reference` has these lists: `blocks`, `shapes`, `things`, `robots`, `environments`, `functions` (tasks and environments), `commands` (of the function `edit`) and `actions` (every other area, each with `area`, `call`, `description` and `changes`, which is true when the function changes something).

## How to work

1. Read the user's request, then find the functions and ids with `search`. Return only the fields you need: a whole list is large.
2. Call functions with `execute`. Actions take one object with named arguments, for example `studio.listItems({ kind: "robots", search: "ur5e" })`. Functions for tasks and environments take positional arguments, for example `studio.addPart(environment, partId, [1.5, 0, 1.5], { storey })`. The text of each function in `reference` says which.
3. Look at the answer of every function you call, and return what the user needs to see.

```js execute
async () => studio.myLibraryLimits()
```

## Which reference to read

| The request | Read |
| --- | --- |
| Make an environment: floors, walls, doors, windows, publish it | [references/environment.md](references/environment.md) |
| Make a task: robot, props, zones, rules | [references/task.md](references/task.md) |
| Put a robot of the Library into My library | [references/add-robot.md](references/add-robot.md) |
| Clone a robot with other values or devices | [references/clone-robot.md](references/clone-robot.md) |
| Policies, training, data, Arena, account, imports, publishing a task | [references/other-areas.md](references/other-areas.md) |
| Anything that failed, a refusal, a limit, credits, tokens | [references/traps.md](references/traps.md) |

Read [references/traps.md](references/traps.md) once before you change anything: some functions act at once, cost credits, or cannot be undone.

## Terms

- A **task** is what a player plays: an environment with a robot, props, zones and rules. A task is saved when the program that made it succeeds.
- An **environment** is the place a task is played in: the ground, water, and parts built from the packs. A built environment is saved as a draft and is published in a second step.
- The **Library** is what everybody can use: robots, environments, props, markers, surfaces and parts. **My library** is the user's own copies. A **clone** is a copy of a robot with other values or devices.
- A **prop** is an object a task places. A **policy** is a trained controller of a robot.
- A **token** is the API key of the connection. A read token can only call functions that change nothing; a write token can call all of them.
