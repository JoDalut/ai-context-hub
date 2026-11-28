---
schema: 1
kind: project-context
project_id: physics-escape-room-roblox
title: "Physics Escape Room (Roblox Studio, Grade 10 Science)"
status: active
revision: 1
updated_at: "2026-11-28T14:01:43Z"
visibility: public
---

# Physics Escape Room (Roblox Studio, Grade 10 Science)

## Overview
- Educational puzzle/simulation game in Roblox Studio for Grade 10 science learners, organized around four sequential physics rooms and a museum-style lobby.
- The handoff describes alignment with Philippine DepEd MATATAG Grade 10 Science. Players solve puzzles to unlock rooms, with individual progress in multiplayer sessions. [Reported]
- Digital Journal check-in predictions and check-out reflections accompany each room; hints guide rather than reveal answers. [Reported]

## Requirements and constraints
- Explain projectile motion (angle, velocity, height and range), momentum and impulse (p = mv; J = F × Δt), elastic/inelastic collisions (momentum and kinetic energy), and electromagnetism (motors, generators, Lorentz force, Faraday's law and Fleming's hand rules). [Handoff summary]
- Use clear explanations for non-specialist builders. Check curriculum wording against authorized references before changing instructional content. [Reported]
- Shared UI: mobile-friendly right-side panels, dark gray backgrounds and orange buttons. [Reported]
- Simulated quantities are game values, not experimental measurements. [Reported]
- Room 5 (optics) is out of scope. [Reported]

## Architecture and environment
- Roblox Studio / Luau; server-side game logic, client-side UI, RemoteEvents in ReplicatedStorage, and player attributes for progress. Room-specific controllers and UI scripts; doors or portals connect rooms. [Reported; code not inspected]
- Builder coordinate convention when facing Room 1's east exit: front = +X, right = +Z, left = −Z. [Reported]
- Room 1 — Launch Bay: projectile angle/velocity challenge and horizontal-launch puzzle with targets at 2–6 m. [Reported design]
- Room 2 — Momentum Chamber: momentum challenge using a crate on frictionless ice and a pressure plate. [Reported design]
- Room 3 — Crash Test Zone: carts on a 1D track, seven bumper materials with restitution values spanning 0–0.9. Test A seeks separation with little kinetic energy lost; Test B seeks maximum kinetic energy loss. Both tests are required to unlock the exit. [Reported design]
- Room 4 — Generator Room: assemble motor/generator parts, complete motor and generator tests (bulb, crank and 1–3 coil turns), sort real-world applications, then reach the ending. [Reported design]

## Current state
- Verified by this import: handoff received and reviewed; no Studio place, source code, original proposal or runtime was inspected. The handoff reports that its author reviewed proposal content; that is not independent verification by this importer.
- User-reported, 2026-11-24: Room 3 was rebuilt with carts and declared done; exit unlocking, cart animation, explanatory pop-up and sounds were reported working or accepted. Concurrent two-player behavior remains untested.
- User-reported: Room 4's assembly, battery, bulb, crank, motor/generator tests, sorting, UI and sounds were built; some steps were playtested or accepted. Later changes have not all been reviewed.
- User-reported, 2026-11-27: the game is complete after further Room 4 additions. This is a completion report, not independently verified release or test status.
- User-reported: a completion badge and server-side award at the ending exist; published-game testing remains outstanding. Museum lobby signage, lighting and hints were reportedly polished but not yet reviewed by the owner.
- In progress: no work independently confirmed to be underway. Validation and documentation remain open.
- Planned: optional power-up crank and four-room recap are proposals only; owner approval and current implementation checks are needed before adding them.

## Decisions
| ID | Decision | Rationale | Status |
|---|---|---|---|
| D1 | Use carts on a track instead of a pendulum in Room 3 | Better fit for elastic and inelastic collision instruction | User-reported |
| D2 | Select material before predicting both outcomes; material changes reset predictions | Preserve prediction flow before launch | User-reported |
| D3 | Use two tests and one exit in Room 3, not Door A/ Door B | Single room progression | User-reported |
| D4 | Require a why question after a passed test without affecting its check mark | Support reflection without changing the test result | User-reported |
| D5 | Drop Room 5; make Room 4 the finale | Updated four-room scope | User-reported |
| D6 | Carry parts to the Room 4 bench (hold E on keyboard) rather than using per-slot prompts | Revised assembly interaction | User-reported |
| D7 | Shuffle Room 4 answer choices | Rationale not supplied | User-reported |
| D8 | Limit servers to five players via platform settings | Rationale not supplied | User-reported |

## Next tasks
| ID | Task | Status | Acceptance criteria |
|---|---|---|---|
| T1 | Inspect latest Room 4, finale and museum changes | Open | Document changes and obtain owner confirmation |
| T2 | Playtest lobby, Rooms 1–4 and ending | Open | Doors unlock only after room goals; ending appears |
| T3 | Test two-player behavior, especially Room 3 | Open | Each player sees only their own results |
| T4 | Verify completion badge in published game | Open | Eligible player receives badge once |
| T5 | Write a step-by-step build guide | Open | Guide covers lobby, Rooms 1–4, dependencies and ending; owner reviews it |

## Evidence and public references
- None supplied as independently verifiable project artifacts or public project URLs.
- Educational references identified by the handoff: DepEd MATATAG Curriculum Guide: Science (Grades 7–10), 2023; OpenStax College Physics (collisions). Exact editions/links and curriculum alignment were not verified during import.

## Open questions and risks
- Latest Room 4 and finale additions may differ from the recorded design.
- Full progression, concurrent players, mobile layouts and published-game badge behavior have not been independently verified.
- Public release status is unknown. Reported completion does not establish publication.
- Simulated values must not be described as measured data.

## Handoff notes
- When resuming, verify the current Studio implementation before proposing changes. Audit dependent doors, portals, spawn points and events first. Work in small, explained steps; distinguish unconfirmed claims from tested behavior. Confirm changes with the owner as appropriate. Studio script edits require Edit mode according to the handoff.
- This snapshot is context only; it contains no code and grants no access or action permissions.

## Disclosure review
- Public-safe content only; sensitive details omitted.
- Approval of this exact public snapshot is required before publication.
