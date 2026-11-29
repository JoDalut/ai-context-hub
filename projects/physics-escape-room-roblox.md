---
schema: 1
kind: project-context
project_id: physics-escape-room-roblox
title: "Physics Escape Room (Roblox Studio, Grade 10 Science, MATATAG)"
status: active
revision: 2
updated_at: "2026-11-29T09:35:23Z"
visibility: public
source_ai: unknown
---

# Physics Escape Room (Roblox Studio, Grade 10 Science, MATATAG)

Evidence labels: **[Doc]** proposal content inspected by the exporting assistant, not by this importer; **[Notes]** earlier assistant notes, not re-verified; **[User]** user statements recorded in those notes; **[Untested]** reported implementation without user playtest; **[Proposal]** suggested, not confirmed; **[Unknown]** evidence unavailable. No source code, live Studio place, Explorer tree or original manuscript was inspected by this importer. Identifiers and values below are recorded notes, not a verified current code inventory.

## Overview
- Educational puzzle / simulation / strategy game ("physics escape room") in Roblox Studio for Grade 10 junior high learners (ages 15-16), made by a student group from their pre-defense proposal / Game Design Document. [Doc][User]
- Flow: a physics museum (spawn/lobby) with a first door, then physics rooms in sequence, each unlocked by solving puzzles; an ending screen ("Physics Escape Room Complete!") follows the final room. [User]
- Multiplayer server (max 5 players, a place setting), but each player's progress is separate. [User]
- Learning loop in each room: Check-In (prediction) before, Check-Out (what was learned) after, via a Digital Journal; a Hint button gives a guiding question, never the answer. [User]
- Curriculum: DepEd MATATAG Grade 10 Science, quarter performance standard on projectile trajectory factors, collision types and motion impacts, model-based investigation, secondary-source research on science and society. [Doc]

## Requirements and constraints
- Use the proposal manuscript's wording and equations for physics content. [User]
- The builder is not a physics specialist: explain physics clearly. [User]
- Always ask questions before editing a room; audit dependencies first when replacing parts (doors, portals, spawns, remotes). [User]
- Compass convention: standing at Room 1 spawn looking at the east exit door, front = East (+X), back = West (-X), right = North (+Z), left = South (-Z); part names follow WallN at +Z and WallE at +X. [User]
- All panels must be mobile friendly. Panel style: right side of screen, dark grey, orange buttons, status text, hidden outside its room, uses a helper named PanelFit. Room2Client and Room4Client are the style references. [User]
- Room 1 Launch Bay panel always on the right, vertically centered. [User]
- GDD unifying colors: greys #d9d9d9, #b4b4b4, #b7b7b7. [User]
- GDD timeline milestones: Audio 4 h, VFX 4 h, UI 5 h, Animation 6 h, Materials 5 h, Lighting 6 h, Additional Features 8 h (38 h total). [User]
- In-room physics numbers are game values, not measured data (Room 3 states this on screen). [User]
- Use document wording for Room 4 physics; no invented facts or citations. [User]
- Check curriculum wording against authorized references before changing instructional content; Room 5 (optics) is out of scope. [User]

## Curriculum content captured from the proposal
### Topic 1: Projectile motion (LC1)
- Projectile: object launched by an initial force, continues by inertia, then only gravity acts (air resistance neglected). 2D motion; horizontal and vertical components independent.
- Launch types: horizontal (v0y = 0) and at an angle (both components).
- Horizontal: vx constant, ax = 0. Vertical: uniformly accelerated, g = 9.8 m/s2 downward; vy decreases going up, zero at the apex, increases going down. Path is a parabola.
- Variables: v0x = v0 cos(theta), v0y = v0 sin(theta); complementary angles (sum 90 degrees) give equal range at equal speed; 45 degrees gives maximum range (no air resistance); maximum height depends only on v0y; steeper angle gives more height and hang time; range R = vx * t_total; 75 degrees is high but short, 15 degrees long speed but short time; t_up = t_down on flat ground.

### Topic 2: Momentum and impulse (LC4)
- p = mv (kg m/s), vector, same direction as v; directly proportional to mass and velocity; doubling mass doubles p.
- Impulse J = F*dt (N s); impulse-momentum theorem J = delta p, F*dt = m*delta v; units equivalent (1 N = 1 kg m/s2).
- Safety: longer contact time lowers average force (airbags, seatbelts, crumple zones). Application example: heavier or faster cart transfers more impact force.

### Topic 3: Elastic and inelastic collisions (LC3)
- Momentum of a system is conserved without external force: m1 v1 + m2 v2 = m1 v1' + m2 v2'.
- Elastic: momentum and kinetic energy conserved; no permanent deformation; perfectly elastic does not occur at everyday scale (nearly elastic).
- KE conservation: 1/2 m1 v1^2 + 1/2 m2 v2^2 = 1/2 m1 v1'^2 + 1/2 m2 v2'^2.
- Inelastic: momentum conserved, KE not; lost to heat, sound, deformation; delta KE = KE before minus KE after.
- Perfectly inelastic: objects stick, m1 v1 + m2 v2 = (m1 + m2) v'; maximum KE loss.
- Forces: Newton's third law pair; J = F*dt = delta p = m(v' - v); shorter collision time gives larger force.

### Topic 4: Electromagnetism, motors and generators (LC11)
- Motor: motor effect, electrical to mechanical; force on a current-carrying conductor in a field (Lorentz force) perpendicular to current and field; Fleming's left-hand rule (thumb force/motion, first finger field, second finger current). The proposal's equation image was not extractable as text; the Room 4 info card uses F = I(L x B) per [Notes].
- Generator: electromagnetic induction (Faraday and Lenz); magnetic flux defined as total field through an area; EMF = -N d(PhiB)/dt (confirmed from the doc image per [Notes]); Fleming's right-hand rule (thumb motion, first finger field, second finger induced current).
- Shared parts: stator (stationary magnet), rotor/armature (coil on ferromagnetic core), commutator/slip rings, carbon brushes; reversibility of DC motor and generator.
- Differences table: energy transformation, input, output, cause and effect, circuit role (load vs power supply), governing law, hand rule, applications (motors: electric fans, washing machines, water pumps, electric vehicles; generators: hydroelectric turbines, bicycle dynamos, wind turbines, backup generators).
- The manuscript contains no optics topic. [Doc]

These are the exporter's recorded teaching notes, not independently checked scientific or curriculum statements. Verify formula assumptions (including equal launch and landing heights for complementary-angle range and the 45-degree result), wording and units against authorized references before use in the game. The proposal equation image was not independently reviewed.

## Architecture and environment
- Platform: Roblox Studio, Luau. Exact Studio version and build date: [Unknown].
- Pattern: Server scripts hold physics and state; client scripts draw panels; RemoteEvents/BindableEvents in ReplicatedStorage; per-player attributes hold progress flags; rooms are model shells joined by doors and portals. [Notes]
- Rooms laid out along +Z by room (Room 3 track z about 575 and 621; Room 4 workbench around x 55, z 800; Room 4 z-range 770-830 after widening). Whole-map coordinates for other rooms: [Unknown].
- Room-to-room links: Room2.Door3 (Room 2 to 3), Room3.Door4 (Room 3 to 4), Room4.Door5 (exit of Room 4), Room3Portal teleports to Room4Spawn, CorridorPortal is a room's exit trigger (Room 3 and Room 4). Room 1 and Room 2 internals: [Unknown].
- Shared assets: Workspace.Sounds containing parts_took, parts_placed, correct, "Wrong answer", and FNaF SOTM lever crank short/loop sound files. [Notes]
- Owner-restricted level-navigation and Room 4 completion testing tools were reported. Access-control implementation is not included in the public snapshot. [Notes]
- Blackboard LocalScript handles hint clicks for Rooms 1-3 boards (Room 3 setup for BlackboardA/B). [Notes]

## Implementation details
### Room 1, Launch Bay (projectiles)
- Puzzle 1: angle and velocity launch (bridge to Room 2); H-puzzle on the south side with HPlatform and HTarget for horizontal launches; target distances 2 to 6 m; launch point follows HPlatform position; a camera on the north side inside the walls while the player stands on the H-puzzle platform; panel on the right, vertical center. [User]
- Scripts, exact formulas in code, constants: [Unknown].

### Room 2, Momentum Chamber
- Crate on frictionless ice to a pressure plate, using p = mv; tabs panel (Room2Client) is the UI reference; Door3 leads onward. Details: [Unknown beyond this].

### Room 3, Crash Test Zone (rebuilt 2026-11-24)
- Rebuild kept the Room 3 shell, corridor, spawn, lights and Door4; CorridorPortal is the exit. Removed: PendulumMount, PendulumSupport, Rope, Bob, Debris, ClearZone0-6, original Track/Minecart free models. [Notes]
- Models: TestA (track z 575, south/left) and TestB (track z 621, north/right); each has Track, StopL/StopR, Cart1, Cart2 (Cart = Model with PrimaryPart base, plus Bumper part, seats disabled). Track spans x 23.5-96.5, Cart1 about x 40, Cart2 about x 70. Boards: BlackboardA (south wall) and BlackboardB (north wall), 72 x 36 studs, center y 26, with HintPrompt (press E). [Notes]
- ReplicatedStorage.Room3Data (ModuleScript): mass 2 kg each cart, launch speed 4 m/s, material list with restitution e and labels; button order glass, rubber, steel, plastic, wood, lead, clay. [Notes]
- Material values: steel 0.9, glass 0.85, rubber 0.7, plastic 0.6, wood 0.5, lead 0.2, clay 0 (sticks). [User]
- Remotes: Room3Launch (client sends test A/B, material, stick prediction, which-loses-more prediction), Room3Result, Room3Pick (partner material for prediction). Server: ServerScriptService.Room3Server with per-player attributes R3PairA1, R3PairA2, R3PairB1, R3PairB2, R3SolvedA, R3SolvedB and function partnerPair. Client: StarterPlayerScripts.Room3Client. [Notes]
- Rules: two predictions per launch (stick or separate for the chosen material; which of two materials loses more KE; pair always includes the chosen material and a partner at least 0.3 apart in e, 0.3 counts; compare whole-number KE-lost percentages); new partner each launch. Test A goal: carts separate with very little KE lost. Test B goal: find the collision losing the most KE. Door4 opens when result.all is true (both tests solved). Results table appears on the blackboard, shown after each launch with a reason line, per player. [Notes]
- Animation: scale 5 studs per m/s; carts animated by script; post-impact friction is visual only; result fires 1.6 s after impact. [Notes]
- UI: right-side panel with two tabs (Test A, Test B), 7 material buttons (clay labeled just "Clay"), prediction controls, LAUNCH (greyed until material and both predictions set), game-values note, goal text; changing material resets predictions. A required, temporary "why" panel after each test is passed (Test A: why called nearly elastic; Test B: why momentum conserved with clay); answer order shuffled; never affects the check mark. [Notes]
- Hints: 4 for Test A and 3 for Test B, revealed one per click on the blackboard. No "Door A/Door B" wording anywhere. [User]
- Sounds: "correct" when a test is solved and for a correct why-answer, "Wrong answer" for a wrong why-answer, none for a failed launch. [Notes][Untested: not heard by user]
- State: user playtested 2026-11-24 (Door4 opens after both tests, cart animation fine, "why" panel works) and declared Room 3 done; two-player case untested. Board enlargement and darker color were not yet seen by user. [User]

### Room 4, Generator Room (rebuilt 2026-11-24 to 2026-11-27)
- Old Room 4 contents removed with approval; kept shell, Room4Spawn, Door5, lights, CorridorPortal. Room widened to z 770-830. [Notes]
- Layout: workbench center (x 55, z 800) = Room4.Workbench (bench, BasePlate, five red ghost slots with attribute SlotType: Shaft, Rotor, Commutator, Brushes, Stator); parts shelf on north wall = Room4.PartsShelf.LooseParts (models Part_Shaft, Part_Rotor, Part_Commutator, Part_Brushes, Part_Stator with attribute PartType); side table on south wall = Room4.SideTable (Battery, Bulb with PointLight brightness 0, CrankHandle); goal board Room4.GoalBoard on east wall south of Door5 (4 steps with [ ] boxes); Room4.BatterySocket on floor east of the bench (+ end north); Room4.BulbTable with PostN/PostS connector posts. "Front" of the generator = east. [Notes]
- Scripts: ServerScriptService.Room4Controller, StarterPlayerScripts.Room4UI (mobile scaled, bigger tap buttons, Room 4 only), ReplicatedStorage.Room4Events (Msg, Sfx). Per-player attributes: Room4Built, Room4TestA, Room4TestB, Room4Sorted, Room4Holding. [Notes]
- Build step: hold E on a shelf part to carry it (welded in front of the player, message explains the part), hold E near the bench to snap into its own slot; labels removed on placement; commutator drawn as copper cylinder with dark gap strip. User playtested this step 2026-11-24 and confirmed it works. [User]
- Test A (motor): predict in panel; battery is a carried item placed in BatterySocket (disconnect by hold E on the socket, battery stays); beams drawn as wires; rotor/commutator/shaft spin (game value 6 rad/s); hand-rule question (Left-Hand); info card F = I(L x B) and electrical to mechanical; no "flip battery" button. [Notes][Untested]
- Test B (generator): predict; disconnect battery; bulb carried and placed on BulbTable, one wire from each brush to its post; before the bulb is placed the crank says "Nothing lights up yet. Place the bulb on the little table first."; crank picked up and fixed to the west end of the shaft at the bench, then hold E to turn; coil "turns" = loops of wire (rotor has 3 CoilRings, choices 1 to 3); bulb brightness follows speed times turns; Right-Hand rule question; info card EMF = -N dPhiB/dt; reversibility question at the end. [Notes][Untested]
- Sorting: automatic after Test B, one application at a time via Motor/Generator buttons; motors: fan, washing machine, water pump, electric vehicle; generators: hydroelectric turbine, bicycle dynamo, wind turbine, backup generator; a wrong answer gives a cause-and-effect hint and the item returns later; sets Room4Sorted. [Notes][Untested]
- Questions: answer order shuffled every time shown (server maps clicks back); coil-turn buttons stay ordered. Sounds via Room4Events.Sfx played only for the acting player (lever crank loop while holding; no generator hum). [Notes]
- Door/ending: Door5 / ending logic keyed to all four flags (Room4Built, TestA, TestB, Sorted). Ending text "Physics Escape Room Complete!" shows when a player with all four flags touches CorridorPortal. [Notes]
- Completion badge: awarded by the server through a pcall'd UserHasBadgeAsync check then AwardBadgeAsync, shows "You earned a badge!"; must be tested in the published place. [Notes][Untested]
- Owner-only Room 4 auto-completion testing control was reported; authorization and implementation require verification in the actual place. [Notes]
- Later additions (finale elements, recap, further changes) were reportedly made with another AI assistant and are not inspected. [User][Unknown content]

### Museum (spawn)
- Polished 2026-11-27: directory board one room per line; door label bolder/yellow; topic line under each exhibit name (from the doc topics); "Finish all four rooms to light this bulb" hint above CompletionBulb; brighter gallery lamps (not global Lighting). The museum was originally built by another AI assistant. Order and return flow confirmed correct by the user. Not yet viewed by user. [Notes]

### Variable and constant inventory (values recorded in notes only)
| Name | Owner | Type | Value | Meaning |
|---|---|---|---|---|
| mass | Room3Data | number | 2 (kg) | each cart |
| launch speed | Room3Data | number | 4 (m/s) | Cart 1 speed |
| e per material | Room3Data | table | steel 0.9, glass 0.85, rubber 0.7, plastic 0.6, wood 0.5, lead 0.2, clay 0 | restitution (game value) |
| prediction gap | Room3Server | number | 0.3 minimum | partner material spacing |
| animation scale | Room3Server | number | 5 studs per m/s | visual |
| result delay | Room3Server | number | 1.6 s | after impact |
| spin rate | Room4Controller | number | 6 rad/s | Test A game value |
| coil turns | Room4 | integer | 1 to 3 | loops in rotor |
| flags | Player attributes | boolean | Room4Built/TestA/TestB/Sorted | progress |
| R3 flags | Player attributes | boolean/value | R3SolvedA/B, R3PairA1/A2/B1/B2 | Room 3 progress |
Any other variable: [Unknown]. Raw script text was not available.

## Current state
- Reported implemented and user-confirmed working via earlier notes: Room 3 gameplay (Door4, animation, "why" panel); Room 4 build step.
- Reported implemented, not confirmed by user playtest: Room 4 Tests A/B (as last described), sorting, battery/bulb/crank rework, mobile UI, sounds, badge award, admin button, museum polish, Room 3 board enlargement, Room 3 sounds.
- Reported but not inspected: other-AI additions to Room 4 and the finale.
- No tests recorded in the handoff for: two-player Room 3, mobile layout of every room, published-game badge.
- Rooms 1 and 2: state [Unknown] beyond the design notes.
- The prior approved revision records the user's 2026-11-27 report that the game is complete after additional Room 4 changes. This remains a user report, not proof of release or full-path testing.
- Prior revision described Room 3 sounds and several Room 4 steps as working or accepted. The fuller handoff narrows confirmed tests to Room 3 Door4, cart animation and why panel, and Room 4 assembly; other items remain reported but unverified. These qualifications do not establish that other tests failed.
- In progress: no independently confirmed work underway; validation and documentation remain open.
- Planned: optional power-up crank and four-room recap were proposed in revision 1; whether later additions include these is unknown. Confirm actual state and owner intent before implementing anything further.

## Decisions
| ID | Decision | Rationale | Status |
|---|---|---|---|
| D1 | Use carts on a track instead of a pendulum in Room 3 | Better fit for elastic and inelastic collision instruction | User-reported |
| D2 | Select material before predicting both outcomes; material changes reset predictions | Preserve prediction flow before launch | User-reported |
| D3 | Use two tests and one exit in Room 3, not Door A / Door B | Single room progression | User-reported |
| D4 | Require a why question after a passed test without affecting its check mark | Support reflection without changing the test result | User-reported |
| D5 | Drop Room 5; make Room 4 the finale | Updated four-room scope | User-reported |
| D6 | Carry parts to the Room 4 bench (hold E on keyboard) rather than using per-slot prompts | Revised assembly interaction | User-reported |
| D7 | Shuffle Room 4 answer choices | Correct choice was previously always first | User-reported |
| D8 | Limit servers to five players via platform settings | Rationale not supplied | User-reported |
| D9 | No flip-battery button | Hand-rule question covers direction | User/notes-reported |
| D10 | Label clay simply Clay | Avoid revealing its role before prediction | User/notes-reported |
| D11 | Include reversibility question at end of Test B | Rationale not separately recorded | User/notes-reported |
| D12 | Award completion badge at ending; restrict Room 4 test-completion control | Preserve completion milestone and restricted testing | User/notes-reported |

Rejected alternatives: extra cart-velocity rows on Room 3 board, per-slot hints in Room 4, and generator hum sound. [User]

## Next tasks
| ID | Task | Status | Acceptance criteria |
|---|---|---|---|
| T1 | Inspect latest Room 4, finale and museum changes | Open | Record exact script/instance names and values in an updated handoff; document changes and obtain owner confirmation |
| T2 | Playtest lobby, Rooms 1–4 and ending, including mobile | Open | Doors unlock only after room goals; ending appears; mobile flow checked |
| T3 | Test two-player behavior, especially Room 3 | Open | Each player sees only their own results |
| T4 | Verify completion badge in published game | Open | Eligible player receives badge once |
| T5 | Write a step-by-step build guide | Open | Guide covers lobby, Rooms 1–4, dependencies and ending; owner reviews it |

## Evidence and public references
- No independently verifiable game artifacts, public game repository, place URL or game commits supplied. [Unknown]
- Educational references identified by the export: DepEd MATATAG Curriculum Guide: Science (Grades 7–10), 2023; Halliday/Resnick/Walker; Hewitt; Serway and Vuille; OpenStax College Physics (elastic and inelastic collisions); The Physics Classroom (impulse-momentum); EBSCO (collisions). Exact editions, URLs and curriculum alignment were not independently verified by the importer. The original manuscript is not included.
- Prior canonical project revision 1 was retrieved and checked at hub commit `39a0d0d611ec9af5a396102a79ded2ac541c7200` (project blob `5d34df313c88c6618d18b093a5db2d9ae71da21f`). The handoff's base revision 0 and empty-directory observation are historical; this import reconciles against the existing revision 1, not a new project.

## Work history and troubleshooting
- 2026-11-24: Room 3 rebuilt; first playtest led to prediction-pair change and clay rename; difficulty rewording; blackboard reason line; "why" panel pasted and working; board enlarged; Room 3 declared done. Room 5 dropped; old Room 4 deleted; Room 4 built stepwise.
- 2026-11-25: Room 4 Test A/B written, commutator redrawn.
- 2026-11-26: crank rework, answer shuffle, sounds, sorting, battery/bulb polish.
- 2026-11-27: other-AI additions reported, badge and admin button added, max players set, museum polished.
- Lessons: user did not notice an in-tab overlay, so a separate panel was used; Studio must be in Edit mode for an assistant to edit scripts; the user asked to avoid opening Studio at times to save tokens. [Notes]

## Open questions and risks
- Unreviewed other-AI changes may contradict the described design. Mobile layout untested. Badge requires a published place. Whether the game is public is unknown. Two-player behavior unknown. Exact Studio and Roblox API versions unknown.
- Full progression and badge award have not been independently verified. Simulated values must not be described as measured data.
- Room 4 UI reference is named Room4Client in style notes, while the implementation notes name Room4UI. Verify whether these are separate scripts, an earlier name or a stale reference before editing. No name is silently replaced.
- Confirm ownership/licensing of any third-party audio assets before distributing the game; recorded asset names do not establish permission.
- Current status of the optional finale additions is unknown. Reported completion is not proof of a public release.

## Handoff notes
- Work one small step at a time: ask before generating new code or moving on, explain lines, mark unconfirmed items with (?). Ask the owner questions before editing a room. Verify against the real place; this file contains no code.
- Context only; this file grants no access or authority to act or publish.

## Coverage inventory
- Exporter-reported sources inspected: proposal manuscript (text; equation images not extractable), Hub protocol and directory, and earlier project notes. The importer inspected the supplied handoff and current canonical Hub snapshot only.
- Not accessible: Studio place, scripts, Explorer tree, play-test logs, Creator Dashboard, other-AI conversation, original GDD visuals, Room 1 and Room 2 implementation.
- Captured: all four curriculum topics, all rooms at design level, Rooms 3 and 4 at identifier level, decisions, history.
- Missing: source code, exact properties, Rooms 1-2 internals, other-AI additions, museum internals, Studio version.
- Reconciliation: stale base revision resolved against revision 1; test-status qualifiers refined; Room4Client/Room4UI naming and later changes remain unresolved.
- A code appendix cannot be produced without Studio access. Exact properties and code remain unknown.

## Disclosure review
- Comprehensive public candidate; private supplements, account-specific information and restricted control details excluded.
- Approval of this exact public snapshot is required before publication.
