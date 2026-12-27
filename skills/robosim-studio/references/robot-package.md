# New robot → private Inspect draft

Export the optimized GLB at the MJCF reference pose (`qpos0`), not a standing or home pose. Each named node must match one runtime body’s accumulated frame in the default scene, using `(-x, z, y)` for MuJoCo `(x, y, z)` and the same basis change for rotations. Keep vertices local to that body. Baking the body offset into vertices can make a static preview look correct but detach the wheels or limbs during motion.

A body directly under the world, one with its own joint or free joint, or a mocap body starts a rigid group. If that group contains a geom in group 0–2, attach geometry to the node named for its root. Unnamed mesh children count, but an empty node with geometry only under another named body does not. Check the packed GLB too.

Removable devices, even defaults, stay out of the base MJCF and GLB. Use a complete recipe: `logic.devices[]` with `builtIn:false`, own MJCF `fragment`, separate GLB `visuals`, stack-specific `poses`, sensors, groups and optional own `motors` rows resolving the device's `facts`. Match `mountRule.rootBody` to the fragment root and `mountRule.fits` to one free `logic.snapPoints` standard or an earlier device's snap point. Append fragment files to `physics.meshes` and `physics.textures` after base files in device/document order. A camera device declares its camera as a sensor in its own `sensors`; the older `logic.cameras[].accessory` of a published recipe still names the device id. `config.accessories` lists default device records by `id`. For task-load selection see [task.md](task.md).

Discover `reference.actions` in `robot packages`. Use local file tools; MCP cannot read local paths. Work on a copy. Keep one root with relative POSIX paths, MJCF, includes and referenced assets. Exclude recordings, policies, links and unrelated files.

1. Preserve an existing `robot.recipe.json`. Otherwise read the MJCF and source notes. Use `robotRecipeStandard` for field shapes. Declare `metadata` (id, name) and `logic` (groups, devices, abilities, boundControls, defaultBindings). Keep each sensor with its owner: `logic.sensors[]` belongs to the robot and `logic.devices[].sensors[]` to that device (built-in devices are permanent; accessories are fitted per task); never give one sensor id to two owners that can be active together, and keep a camera's lens and calibration facts on its owner's `facts`. Declare each camera once, as a sensor of `kind` `camera` in `logic.sensors` or in a device's `sensors`, with its actual mount and optics; never write it in `logic.cameras` (an older form still read, so published recipes keep working). A recipe generated from an MJCF `<camera>` declares it once in `logic.sensors` with the field of view the MJCF states and no invented pose, and writes no `Camera` device record beside it. Assign each named actuator once, including device groups. Use documented controllers, settings, anchors and bindings; ask when ambiguous. A motor's row lives with its owner: `config.motors[]` for the robot's own motors, or `logic.devices[].motors[]` with the same row shape and the device's own `facts` (never a group's string `motors` list). Its `contactReflex` names only `{ externalTorqueLimit, rateHz }`, both sourced facts above 0 and nothing else (N*m for a hinge, N for a slide, Hz for the rate); a policy or training recipe may only lower a limit (training `motorReflexLimits` carried as `contactReflexLimits`). Do not invent physical data or confirmations.
   Skill buttons: a `logic.boundControls[]` entry with a `skill` starts either a declared ability or a skill of the robot's policy (`config.command.skills`). A policy skill uses one of the eight shared player action slots, which the player binds in Settings → Gameplay, so give it `id` `action_1` to `action_8`, `kind` `button`, each slot and skill once, and no `logic.defaultBindings[]` entry (a gesture on it is refused as `skill_gesture`); never invent a key, pad or mouse input for a policy slot. A policy skill with no button still starts from `run_skill`. An ability button keeps its own id and optional key and pad gestures. The person confirms the bound controls in the Studio; never confirm for them. Example recipe fragment:

```text
"config": { "command": { "skills": ["hop"] } },
"logic": {
  "boundControls": [{ "id": "action_1", "kind": "button", "label": "Hop", "skill": "hop" }],
  "defaultBindings": []
}
```
2. Without the RoboSim repository, the person uploads the robot themselves on the Studio's Upload robot page: Library > Robots > Add robot > Upload a new robot. They choose their MJCF folder (the XML with its meshes, textures and includes) and the page builds the recipe in the browser; a `robot.recipe.json` at the folder root is read with it. Help them get the folder complete and tell them what to declare and confirm in Inspect (step 1). Steps 4 and 5 then do not apply: they inspect, review and submit on the page.
   With the RoboSim repository and Playwright Chromium, run `node web/studio/scripts/prepareRobotDraft.ts <folder> <declarations.json> <new.zip>` from RoboSim. Declarations are the fields above plus optional `source` for unsourced MJCF values; use JSON `null` for an existing recipe. Studio generates the recipe, reduced GLB and PNG. Use a stored ZIP with the recipe at its root.
3. Use `validateRobotPackage` on the final members (without the repository this only finds missing files and problems before they use the page). For the 256 KiB request cap send JSON/XML as exact text and binaries as measured bytes, SHA-256 and GLB triangle counts. Check omitted bytes locally. Resolve problems; before the upload of step 4 require `ok` and `complete-recipe`. Admission remains server-only.
4. Without the repository, the person uploads through the Upload robot page (step 2). With it: with a write key call `beginRobotDraft`, then `uploadRobotDraftChunk` in order until `inspectUrl` is returned. The checkout's `node web/studio_mcp/scripts/uploadRobotDraft.ts <zip>` performs validation and transfer using `STUDIO_MCP_URL` and `STUDIO_MCP_KEY` from the environment. Never put a key in tool code or output.
5. Return the private link, expiry and any review notes. Stop before confirmation, submission or publication.

## Operating modes and private policies

This workflow needs an exact **published robot pin** the owner can access, their complete recipe and any ONNX files they are authorized to use. It does not need the RoboSim checkout. A machine candidate is a private copy of the full recipe for inspection alongside that pin, not a new robot version or a replacement for the published recipe. Do not upload a policy as a robot package member.

### Author and check

1. Use `search` to discover the actions. Call `robotRecipeStandard` for the recipe and `policyDescriptionStandard({})` for the format-1 description, read parts, machine conditions and transfer vocabulary. Get the exact published item with `getItem({id: robotId, version})`; check the returned id, version and state. Use `getRobotMachineCandidate({robotId, version})` before editing an existing candidate; it returns `{recipe: object | null}`. Preserve the rest of the recipe and the owner's existing candidate changes.
2. In the recipe, put independent observations in `logic.states` and exclusive operating modes in `logic.machines` with `logic.controlVersion: 1`. Give each machine a real `group`, an `initial` mode and explicit `modes` and `transitions`. Each mode's `controllers` maps role to `active`, `background` (preparing) or `inactive`. At most one controller is active per group. A preparing policy may evaluate but cannot send motor targets. `jointTargets` is the built-in controller role for a `JointTargets` group, not an upload slot. `locomotion` is the only role assignable by `assignRobotPolicy` and must be explicitly declared; policy motor names must belong to the groups declaring that role. A transition's `request` must be allowed by the source mode's `allows`; an `enter` operation is separate from its measured result. A request does not select a network or bypass a guard.
3. Use exact identifiers and units for conditions. Combine leaves with `all`, `any` and `not`; use `state`, `status`, `result` or a `reading` comparison (or target and tolerance). A state's `holdSeconds` is consecutive simulation time; unknown feedback breaks the hold and is not made true by negation. Higher transition priority wins; default priority is zero, and tied transitions from the same source for the same trigger are refused. A timeout is a separate transition, not proof that an entry operation succeeded.
4. Keep inference contracts in the separate policy description. It pins `robot: {robotId, catalogVersion, accessories}`, `timing: {physicsStepSeconds, controlPeriodSeconds}`, `reads: {history, parts}` and ordered `outputs: [{motor, scale, offset}]`. The control period must span a whole number of physics steps. Use the actual export's observation order, scaling and dimensions, exact motor names, and, for a commanded policy, its `command: {axes, skills, uprightGravityZ}`. Operating requests such as `stand` and `fold` are not policy skills. For a recipe selection machine, give exactly one `networks` contract per network mode: `{network, file, reads?, outputs?, gains?}`. Reads and outputs either both inherit the top-level values or both override them. A simple policy without selection still uses only the top-level contract. Do not author `modes` or `selector` in the policy description; old immutable descriptions with those fields are for read compatibility only.
5. Put selection in `logic.machines` alongside operating machines: `{kind: "selection", id, group, role, policyId, modes}`. Match the exact group and role declared by the operating machine and the exact `policyId` of the upload. The selection machine never owns or writes motors. Each network mode has `{id, network, memory?, blendSeconds?, when?, skill?}` with no `kind`; match `network` to the policy contract, not to the file name. A mode with `kind: "poseRamp"` supplies its own pose, optional gains and `rampSeconds`, not an ONNX file. For ranked selection, keep the declared order (first match wins, last mode is unconditional) and omit `initial` and `transitions`. For explicit selection, use `initial` and `transitions` referring to mode ids, and use the machine's own `states` and `readings` or `operated` / `noCommand` statuses; no operating requests or operation results. Explicit network modes can choose `memory` (`reset` by default, or `retain`) and `blendSeconds` (default 0). A reading comes from a named gate score, `command:<axis>`, `body:<reading>` or `wheelOdometry`, and can declare an exponential filter with `alpha` and `initial`. An optional top-level `gate` in the policy description declares its own distinct `network` id, source `file`, scalar `reads` and named `outputs`; it has no recurrent state, last target or image inputs. Gate `lastOutput` is the raw motor output from the same sample as its observations; its scores influence the next sample. Use the exporter's real binding and tested thresholds.

   For `wheelOdometry`, supply `odometry` with exactly two `legs`, naming six distinct scalar joints (`hip`, `knee`, `wheel` on each leg). Supply positive finite `upperMeters`, `lowerMeters`, `radiusMeters` and a finite `kneeOffsetRad`. The estimator gives signed local speed in m/s from joint motion and body pitch and pitch rate. The estimator radius is not the collider radius. Do not provide `odometry` for another source or use `wheelOdometry` as a gate score name. Invalid or singular measurements must not be used to authorize movement.

   Optional `confirmationSamples` on the explicit selection machine is an integer from 1 to 100, defaulting to 1. For example, `5` switches only on the fifth consecutive policy control sample won by the same new mode, not after five physics steps or a fixed elapsed time. Until the switch commits, the current mode still runs and no handoff transfers memory. No winner, a winner that is already current, a tie, a different destination, interruption or reset breaks the streak. This field does not delay robot operating requests or change ranked selection.

   Optional `handoffs` on the explicit selection machine are `{from,to,samples,decay}`. Each names a unique declared directed transition between distinct recurrent network modes with history 1, identical observations, the same recurrent state width and matching motor outputs in the same order, including scales, offsets and limits. The destination must use `memory: "reset"` and `blendSeconds: 0`. `samples` is an integer from 1 to 1000; finite `decay` must be greater than zero and at most 100. Unlisted edges keep the destination's normal settings.
6. Call `validateRobotMachines({recipe})` for the recipe alone, or `validateRobotMachines({recipe, policyId, description})` to also check policy wiring. Prepare a `files` manifest of `{id, bytes, sha256}` from the **raw** ONNX files: measure each byte count and compute its lowercase SHA-256 hex outside the MCP sandbox. For a simple policy without selection, use `policyId` as the manifest id. Otherwise use `networks[].network` and include `gate.network` if present. `file` in the description is a source name, not a path the server opens. Call `validateRobotPolicy({recipe, policyId, description, files})` and read `{ok, problems, networks}` (`networks` on success gives expected input/output contracts). Fix reported problems before writing. These checks do not read ONNX bytes or test motion.

### Save, transfer, assign and inspect

The following is an Execute call sequence, not a runnable fixture. Names without quotes are inputs or earlier results: inline the user's actual JSON objects and the exact pin, measured file manifest, receipt and chunk for each separate Execute program. `search` keeps its `reference.actions`; Execute uses camelCase actions. A client using `ai_call` uses snake_case action names with the same camelCase input keys. Read actions and checks do not need a write key; private reads still require the owner. Use the owner's write connection only for authorized saves, transfers and assignment. Never put a key in tool code or output.

```text
studio.getItem({id: robotId, version})
studio.getRobotMachineCandidate({robotId, version})
studio.policyDescriptionStandard({})
studio.validateRobotMachines({recipe, policyId, description})
studio.validateRobotPolicy({recipe, policyId, description, files})
studio.saveRobotMachineCandidate({robotId, version, recipe})
studio.beginRobotPolicy({robotId, version, policyId, description, files})
studio.uploadRobotPolicyChunk({revision, file, offset, base64})
studio.assignRobotPolicy({revision, role: "locomotion"})
studio.listRobotPolicies({robotId, version})
studio.getRobotPolicy({revision})
```

- `saveRobotMachineCandidate` saves a separate exact candidate and returns `{ok: true}`. For inspection of a posture-only recipe, validate without `description`, save, read back, and stop before the policy steps.
- Start or resume using the exact same `beginRobotPolicy` request. Both begin and chunk calls return `{revision, chunkBytes: 184320, files: [{id, bytes, sha256, offset}], complete}`. `offset` is the next **raw-byte** position for that file. Use the receipt's revision and file id, canonical padded base64 of the next `chunkBytes` (or the shorter final remainder), and one chunk per Execute. Accept and check each new receipt before sending another chunk. If the reply is lost or an offset refused, begin again with the same request and use the returned offsets. On a digest refusal recheck the original bytes and manifest before resuming; don't overwrite a sealed file or assign a partial revision.
- Limits: 1–64 ASCII letters, digits or underscores for policy, role and file ids; storage allows up to 8 roles per pin, but this action assigns only `locomotion`. Up to 16 files and 64 MiB total per revision, 32 revisions and 256 MiB per owner, 128 KiB for the description and 512 KiB for the candidate. The **entire serialized MCP HTTP request** must fit 256 KiB (262,144 bytes), including the Execute program, JSON envelope and escaping. A full 184,320-byte chunk encodes to 245,760 base64 characters before that overhead. The 512 KiB document limit is not a transport allowance. Minify inputs without changing their data; if the request still won't fit, report the limit, don't truncate it or bypass the cap. Send bytes only to the authorized upload action and keep them out of replies or logs.
- Once `complete` is true, assign the revision to the explicitly declared `locomotion` role on that pin. `assignRobotPolicy` rereads the exact pin and owner candidate, using the published recipe if there is no candidate or a valid candidate does not declare the role. It checks the binding, transferred file digests and ONNX contract, including gate dimensions, without executing the networks. For standard ONNX `Conv` and `Softmax`, the private review exception requires an exact digest match to a network with a compiled Sentis artifact on that **same catalog pin**. The server establishes this match; a filename, claimed version or similar network cannot substitute. Other structural checks still apply, and the exception is not an Arena compatibility or inference check. Assignment returns `{ok: true}` and does not bind a live task. A structural pass does not establish balance, safe handover or gameplay.
- Read back `listRobotPolicies({robotId, version})` → `{policies: [{revision, policyId, files, complete, roles: string[]}]}` and `getRobotPolicy({revision})` → that row plus `robotId`, `version` and `description`. In Studio on that pin, open **State Machines**: use **Prepares Locomotion** or **Activates Locomotion** on an operating node to open the recipe's Locomotion machine, then follow the return link. Inspect the exact network id each selection mode names and the trigger on each arrow. The declared status is not a live measurement, and a recipe link is not a live policy assignment. The owner-only browser RPC `robot_machine_candidates` uses `{p_item_id, p_version}` and returns `{recipe, policies}` with descriptions for completed, currently assigned private revisions only, never weights. The browser inspects those assignments; it does not create them or show unassigned uploads. The Models view lists the private assignments separately from published policies.

### Worked Beni: measured posture and locomotion in one candidate

The private review candidate for `robots:beni_p0_0x2005` v2 declares one `posture` machine on `main`, with `jointTargets` and `locomotion` as alternate writers for the same group. Do not duplicate the eight motors (`head_yaw_joint`, `head_roll_joint`, `L1`, `L2`, `LW`, `R1`, `R2`, `RW`) in a separate group. The machine starts `folded` with the `home` MJCF keyframe (`config.poseSource: "mjcf"`). Rise uses two measured joint operations, not `pose_standing`. `config.command.skills` lists `stand` and `fold`; their bound controls are `action_1` and `action_2`, with no default bindings.

These are the candidate's two measured states and three example transitions (merge individual entries into the full recipe, not as a new package):

```text
{"id":"stableStanding","holdSeconds":0.2,"conditions":{"all":[
  {"reading":"baseUp","operator":">=","value":0.98,"unit":"1"},
  {"reading":"supportForce","joint":"LW","operator":">=","value":0.3,"unit":"N"},
  {"reading":"supportForce","joint":"RW","operator":">=","value":0.3,"unit":"N"},
  {"reading":"baseAngularSpeed","operator":"<=","value":0.1,"unit":"rad/s"},
  {"reading":"baseSpeed","operator":"<=","value":0.05,"unit":"m/s"}
]}}
{"id":"stableSeated","holdSeconds":0.2,"conditions":{"all":[
  {"reading":"baseUp","operator":">=","value":0.99,"unit":"1"},
  {"reading":"baseSupportForce","operator":">=","value":1,"unit":"N"},
  {"reading":"baseAngularSpeed","operator":"<=","value":0.1,"unit":"rad/s"},
  {"reading":"baseSpeed","operator":"<=","value":0.05,"unit":"m/s"},
  {"reading":"jointPosition","joint":"head_yaw_joint","target":0,"tolerance":0.1,"unit":"rad"},
  {"reading":"jointPosition","joint":"head_roll_joint","target":0,"tolerance":0.04,"unit":"rad"},
  {"reading":"jointPosition","joint":"L1","target":-2.5,"tolerance":0.05,"unit":"rad"},
  {"reading":"jointPosition","joint":"L2","target":0.79,"tolerance":0.05,"unit":"rad"},
  {"reading":"jointPosition","joint":"R1","target":-2.5,"tolerance":0.05,"unit":"rad"},
  {"reading":"jointPosition","joint":"R2","target":0.79,"tolerance":0.05,"unit":"rad"}
]}}
{"from":"folded","to":"resetting","request":"stand","conditions":{"all":[{"state":"stableSeated"},{"status":"motorsAvailable"}]}}
{"from":"rising","to":"balancing","conditions":{"all":[{"result":"approach_joints.succeeded"},{"status":"locomotionPrepared"},{"reading":"baseUp","operator":">=","value":0.8,"unit":"1"}]}}
{"from":"rising","to":"halted","priority":3,"conditions":{"reading":"modeElapsedSeconds","operator":">=","value":1.25,"unit":"s"}}
```

`baseSupportForce` names no motor or joint. It sums upward external contact load on the body of the unique free joint, excluding wheels, other descendants and self-contact. No load in a valid sample is zero; a missing sample is unknown and cannot satisfy the guard. In the standing check, `supportForce` names each wheel's hinge instead.

The normal cycle runs from `folded` through `resetting`, `rising`, `balancing`, `standing`, `stopping`, `sitting` and `checkingSeat`, then returns to `folded`. The ninth mode, `halted`, is terminal and runs neither controller.

- `folded` permits `stand` only, with `jointTargets` active and `locomotion` inactive. The stand request needs `stableSeated` and `motorsAvailable`. `resetting` runs `reference_joints` until it succeeds; `rising` runs `approach_joints`. In both modes, `jointTargets` writes and `locomotion` prepares in the background.
- After approach success, policy preparation and base up of at least 0.8, `balancing` gives `locomotion` motor authority but still blocks drive commands. Only `stableStanding` advances to `standing`, the only mode that permits `drive` and `fold`. While standing, base up must remain at least 0.8 and each wheel (`LW`, `RW`) must bear at least 0.3 N. A measured failure of any of these checks returns to `balancing` at priority 2. An unknown reading alone does not trigger that transition, but any missing or non-finite declared operating reading blocks drive commands immediately without taking away the active controller's authority to balance. A fold request needs all three measured checks to pass and goes to `stopping`, where drive is blocked but `locomotion` stays active.
- `stopping` waits for `stableStanding`, yaw within 0.23 rad of zero and roll within 0.04 rad of zero. `sitting` switches back to `jointTargets` and turns `locomotion` off. It runs `pose_home` and requires its success to advance to `checkingSeat`, where `jointTargets` remains active until `stableSeated` permits `folded`.
- The candidate checks elapsed simulation time in each mode: 2 s in `resetting`, 1.25 s in `rising`, and 6 s each in `balancing`, `stopping`, `sitting` and `checkingSeat`. At or beyond the deadline the priority-3 edge to `halted` wins over progress. A deadline never proves success.

The entry and promotion settings are numeric `config.facts` keyed by the exact motor names:

- `operation.reference_joints.<motor>.*` holds both head joints centred and wheel rates within 0.1 rad/s of zero. Only then do the hips and knees seek their simulated references (−2.5907 and 1.15 rad respectively, each within 0.05 rad). The signed speed and velocity gain drive toward the references; actual drive torque is capped before spring torque. Each leg joint must stay in its reference window with the specified signed drive effort and low speed for its own `hold_s`. A stall outside that window does not count.
- `operation.approach_joints.<motor>.*` keeps the same head and wheel checks while the hips and knees approach 1.40 and 1.13 rad, within 0.05 rad. `max_proportional_nm` bounds the proportional effort. The hip stiffness rises from 0.42 to 1.6 N·m/rad over measured angles of 0.9 to 1.3 rad, set by the `gain_start_rad`, `gain_end_rad` and `end_stiffness` facts. Completion requires measured arrival; the temporary entry gains and caps are restored when the entry ends, including on failure or interruption.
- `operation.pose_home.speed_rad_s` is 2.5 and `operation.pose_home.tolerance_rad` is 0.05. The paired `operation.pose_home.<motor>.stiffness` and `.damping` facts for `L2` and `R2` use 1.0 N·m/rad and 0.04 N·m·s/rad before motor damping scaling. They apply only during `pose_home`, not to normal control. The normal gains return on exit; the measured tolerance is unchanged.
- `operation.locomotion.<motor>.promotion_s` is 0.125 s for `head_yaw_joint`, `L1`, `L2`, `R1` and `R2`, and 0.0625 s for `LW` and `RW`. On promotion from background, each motor starts at its measured angle or wheel rate and interpolates toward the latest valid policy target across physics steps. This is the motor authority change, not a handoff between policy selector modes.

The candidate also marks `LW` and `RW` for paired speed hold with `operation.locomotion.LW.hold` and `operation.locomotion.RW.hold` both set to `1`. Set the following facts under `operation.locomotion.hold.`:

```text
forward_deadband  0.01 m/s
turn_deadband     0.05 rad/s
speed_deadband    0.1 rad/s
stiffness         0.003 N*m/rad
damping           0.002 N*m*s/rad
integral_gain     0.002 N*m/(rad*s)
integral_limit    0.3 rad*s
max_error_rad     12.566370614359172 rad
opposition_ratio  2
```

Hold is eligible only under active locomotion authority, not while preparing or under `jointTargets`. It anchors both wheels at their measured angles when forward, turn and both wheel rates are strictly within their deadbands. It adds a bounded angle correction with damping and a clamped integral, within the motor limits. Loss of neutral command or authority, too much position error, or opposing drive effort beyond twice the correction on either wheel releases both; wheel speed alone is not a release condition. These are paired motor settings, not selector conditions.

These settings come from offline MuJoCo experiments. They define the review candidate, not firmware calibration or gameplay acceptance.

The Beni v2 `july_manual_review` description uses a 2 ms physics step, a 10 ms policy period and `forward` and `turn` command axes, with no policy skills. Its 40-scalar review observation frame uses neutral auxiliary inputs in place of firmware signals, plus a separate 512-value recurrent state and seven motor outputs. In the zero-based observation frame, slots 28–31 are `[0, 0, 0.11, 0]` for this review; slot 32 is **constant zero**, not one. Slots 33–35 use the chain angular velocity and 36–39 are zeroed auxiliaries. These are not a firmware input mapping. In particular, `head_roll_joint` is read in the chain but is not a motor output. Check what the remaining motor does in runtime verification; do not invent an eighth output.

```text
"reads":{"history":1,"parts":[
  {"kind":"angularVelocity","scale":1},{"kind":"gravity","scale":1},
  {"kind":"command","axis":"forward","scale":1,"min":-1.5,"max":1.5,"ratePerSecond":3},
  {"kind":"constant","value":0},
  {"kind":"command","axis":"turn","scale":1,"min":-1.8,"max":1.8,"ratePerSecond":6},
  {"kind":"jointPosition","joints":["L1","R1","head_yaw_joint","L2","R2"],"offsets":[0.3,0.3,0,0.5,0.5],"scale":1},
  {"kind":"jointVelocity","joints":["L1","R1","head_yaw_joint","L2","R2","LW","RW"],"scale":1},
  {"kind":"lastOutput"},
  {"kind":"constant","value":0},{"kind":"constant","value":0},{"kind":"constant","value":0.11},
  {"kind":"constant","value":0},{"kind":"constant","value":0},
  {"kind":"chainAngularVelocity","scale":1,"chain":[{"joint":"head_yaw_joint","axis":"z"},{"joint":"head_roll_joint","axis":"x"}]},
  {"kind":"constant","value":0},{"kind":"constant","value":0},{"kind":"constant","value":0},{"kind":"constant","value":0},
  {"kind":"recurrentState","size":512}
]},
"outputs":[
  {"motor":"L1","scale":0.25,"offset":0.3},{"motor":"R1","scale":0.25,"offset":0.3},
  {"motor":"L2","scale":0.25,"offset":0.5},{"motor":"R2","scale":0.25,"offset":0.5},
  {"motor":"LW","scale":20,"offset":0},{"motor":"RW","scale":20,"offset":0},
  {"motor":"head_yaw_joint","scale":0.5,"offset":0}
]
```

`manual` (3IN1), `balance` (EGO) and `tracking` (FLAT) inherit those reads and outputs. `recover` (RECOVER) overrides both: copy the output list unchanged; for its reads omit slot 32 and the four trailing auxiliaries, retaining the chain and the 512-value recurrent state. That makes 35 observations, not 40. The gate reads the 40-scalar frame without recurrent state and outputs `normalScore` then `recoveryScore`. Its seven `lastOutput` values are from the same motor evaluation as the frame; the scores are available for the next selection.

The exact review graph starts in `manual`. Append this machine to the Beni candidate's `logic.machines`, alongside Posture.

```text
"kind":"selection","id":"locomotion","group":"main","role":"locomotion","policyId":"july_manual_review",
"initial":"manual",
"confirmationSamples":5,
"modes":[
  {"id":"manual","network":"rnn_3in1","memory":"reset","blendSeconds":0},
  {"id":"balance","network":"rnn_loco_for_ego_mode","memory":"reset","blendSeconds":0},
  {"id":"tracking","network":"rnn_flat","memory":"reset","blendSeconds":0},
  {"id":"recover","network":"rnn_recover","memory":"reset","blendSeconds":0}
],
"readings":[
  {"id":"filteredRecovery","source":"recoveryScore","filter":{"type":"exponential","alpha":0.15,"initial":0}},
  {"id":"forwardDemand","source":"command:forward"},
  {"id":"loiterSpeed","source":"wheelOdometry","odometry":{
    "legs":[{"hip":"L1","knee":"L2","wheel":"LW"},{"hip":"R1","knee":"R2","wheel":"RW"}],
    "upperMeters":0.07,"lowerMeters":0.075,"radiusMeters":0.036,"kneeOffsetRad":1.57
  }}
],
"states":[{"id":"lowDemand","holdSeconds":0.185,"conditions":{"all":[
  {"reading":"forwardDemand","operator":"<","value":0.05,"absolute":true},
  {"reading":"loiterSpeed","operator":"<","value":0.2,"absolute":true}
]}}],
"handoffs":[
  {"from":"manual","to":"balance","samples":20,"decay":0.15},
  {"from":"balance","to":"manual","samples":20,"decay":0.15},
  {"from":"tracking","to":"balance","samples":20,"decay":0.15}
],
"transitions":[
  {"from":"manual","to":"recover","priority":2,"conditions":{"reading":"filteredRecovery","operator":">","value":0.6}},
  {"from":"balance","to":"recover","priority":2,"conditions":{"reading":"filteredRecovery","operator":">","value":0.6}},
  {"from":"recover","to":"manual","priority":1,"conditions":{"reading":"filteredRecovery","operator":"<","value":0.3}},
  {"from":"manual","to":"balance","priority":1,"conditions":{"state":"lowDemand"}},
  {"from":"balance","to":"manual","priority":1,"conditions":{"reading":"forwardDemand","operator":">","value":0.15,"absolute":true}},
  {"from":"tracking","to":"balance","priority":1,"conditions":{"state":"lowDemand"}}
]
```

In the description, give the four corresponding `networks` contracts: for example `{"network":"rnn_3in1","file":"rnn_3in1.onnx"}` inherits the top-level reads and outputs, whereas `rnn_recover` provides the 35-scalar reads and matching outputs described above. Declare top-level `gate` with `network: "gate"`, `file: "gate.onnx"`, `reads` using `history: 1` and the 40-scalar frame without `recurrentState`, and `outputs: ["normalScore","recoveryScore"]`. The manifest contains the four motor network ids and `gate`. No manual transition selects `tracking` in this projection. The strict recovery comparisons do not switch on equality.

`lowDemand` requires both low forward demand and low estimated speed for 0.185 s; releasing the drive control while coasting is not enough. At 100 Hz, with the first quiet sample counted as sample 1 at elapsed time zero, the hold crosses on sample 20 (0.19 s). The switch still needs five consecutive wins: if `balance` first wins on sample 20 and remains the winner, it takes over on sample 24. On the listed handoff edges the destination copies the outgoing recurrent state and last raw action before inference, only after the switch commits. For motor mapping only, the new action's share is `1 - exp(-0.15 × n)` on samples 1 to 20, then it is used in full. If another handoff interrupts the blend, start from the outgoing raw action, not the blended action. Recurrence and the gate still see raw actions. No recovery edge transfers memory. Firmware masks and freeze rules are not reproduced. The estimator has not been verified on hardware.

Validate both documents and the manifest, save the candidate with the role, then transfer and assign only after the checks. Read the role and graph back from the exact pin. This projection does not establish firmware equivalence, successful balance, or safe reset, rise or fold.

### Worked Go2: prepared handover and ordered policy modes

For `robots:go2`, start from the full recipe for the version being reviewed. The posture candidate uses the `main` group of twelve leg motors (`FL_hip`, `FL_thigh`, `FL_calf`, and the corresponding `FR`, `RL` and `RR` names). It starts `standing`, enters `rising` with `pose_standing`, and enters `sitting` with `pose_seated`. Preserve the `standing` and `seated` pose definitions and their speed and tolerance facts. `stableStanding` holds for 0.2 s with base up at least 0.98 and support of at least 1 N at each of `FL_calf_joint`, `FR_calf_joint`, `RL_calf_joint` and `RR_calf_joint`, plus angular speed at most 0.1 rad/s and base speed at most 0.05 m/s. The seated check uses base up at least 0.88 and the front calf and rear thigh joint supports, with the same hold, force and speed thresholds.

After a successful rise entry, its exact handover and failure routes include:

```text
{"id":"checkingStand","controllers":{"jointTargets":"active","locomotion":"background"},"allows":[]}
{"id":"standing","controllers":{"jointTargets":"inactive","locomotion":"active"},"allows":["drive","fold"]}
{"id":"halted","controllers":{"jointTargets":"inactive","locomotion":"inactive"}}
{"from":"checkingStand","to":"standing","conditions":{"all":[
  {"reading":"modeElapsedSeconds","operator":"<","value":6,"unit":"s"},
  {"all":[{"state":"stableStanding"},{"status":"locomotionPrepared"}]}
]}}
{"from":"checkingStand","to":"halted","priority":1,"conditions":{"reading":"modeElapsedSeconds","operator":">=","value":6,"unit":"s"}}
```

The remaining cycle uses the same request, result and timeout pattern as the Beni posture example, but `sitting` waits for `pose_seated.succeeded`, not `pose_home.succeeded`. During `folded`, `rising`, `sitting` and `checkingSeat`, `jointTargets` is active and `locomotion` is inactive. The recipe's `config.command.skills` is `["hop","handstand","legstand","squat","stand","fold"]`, bound in that order to `action_1` through `action_6`. Only the first four are policy skills.

Append `{kind:"selection", id:"locomotion", group:"main", role:"locomotion", policyId:"walking", modes:[...]}` to the recipe. Preserve the export's full stand pose ramp (pose and gains) in the first mode; move each network's gains and skill-specific reads and outputs to its `networks` contract in the policy description. The exact command, timing and selection order below identify the parts to check, not a substitute for the full records or the export's own pin:

```text
"timing":{"physicsStepSeconds":0.005,"controlPeriodSeconds":0.02}
"command":{"axes":["forward","left","turn"],"skills":["hop","handstand","legstand","squat"],"uprightGravityZ":-0.5}

order  mode       kind      when                         skill      network
1      stand      poseRamp  operated,noCommand,upright   —          —
2      hop        -         upright                      hop        deploy_spring_jump
3      handstand  -         -                            handstand  deploy_handstand
4      legstand   -         -                            legstand   deploy_legstand
5      squat      -         -                            squat      squat
6      walk       -         -                            -          walking
```

The stand ramp is one second. Walking inherits five frames of 45 floats each (225 total) and 12 motor outputs; for example its first output is `{"motor":"FL_hip","scale":0.25,"offset":0.1}`, while the corresponding joint read uses `FL_hip_joint`. Do not copy walking's layout to the skill networks: for example `hop` declares ten frames. Omit `initial` and `transitions` from the selection machine to keep this first-match behavior. The manifest has the five network ids above, not `stand`, `walk` or `locomotion`. The private v10 example pins `robots:go2` at catalog version 10 with no accessories. Its walking network uses Conv and Softmax, outside the Arena importer. The catalog exception requires the verified v10 bytes and their matching compiled artifact; never relabel an older export just to pass the pin check.

Validate the full recipe and that description with the measured manifest. Save the private Go2 candidate, begin the revision, follow the per-file receipts until complete, assign the exact revision to `locomotion`, and read back the role and both graphs. In State Machines distinguish the robot's `standing` mode (which grants drive once live conditions and assignment permit it) from the policy's `stand` mode (a motor target ramp chosen by its own rule). Report validation, transfer, assignment and what remains untested separately. Stop before publication or any live task change.
