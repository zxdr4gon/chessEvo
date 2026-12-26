# Chess: Evolution

**Chess: Evolution** is a 3D dark-fantasy chess roguelike built on a recognizable chess foundation. Players build and evolve armies, discover unusual pieces and abilities, and progress through a branching campaign.

> **Project status:** Design and documentation phase. This repository currently contains the game design specifications; it is not yet a runnable game project.

## Design documents

The Master GDD provides the high-level vision. Each supporting document owns a specific system.

| Document | Focus |
|---|---|
| [00 — Master GDD](docs/Document_00.md) | Game vision, pillars, scope, and overall direction |
| [01 — Gameplay & Chess Rules](docs/Document_01.md) | Chess rules, turns, abilities, validation, and outcomes |
| [02 — Pieces & Evolution](docs/Document_02.md) | Piece roster, rarity, army composition, evolution, and relics |
| [03 — Campaign & Progression](docs/Document_03.md) | Regions, encounter maps, lives, rewards, currencies, and checkpoints |
| [04 — AI & Difficulty](docs/Document_04.md) | AI architecture, difficulty levels, personalities, and bosses |
| [05 — Art & Audio Bible](docs/Document_05.md) | 3D art direction, environments, animation, effects, and audio |
| [06 — UX & Game Modes](docs/Document_06.md) | Menus, gameplay interface, onboarding, accessibility, and modes |
| [07 — Technical Architecture](docs/Document_07.md) | Technology direction, systems architecture, persistence, and deployment |
| [08 — Development Roadmap & Testing](docs/Document_08.md) | Milestones, testing, implementation workflow, and release planning |

## Core direction

- **Genre:** Chess roguelike / strategy.
- **Presentation:** 3D dark fantasy.
- **Platform:** Browser-first web application.
- **Rules foundation:** Traditional chess, expanded through original pieces and carefully defined abilities.
- **Campaign:** Four themed regions, each structured as a separate regional run with branching encounters.
- **Army:** Standard campaign armies use an 8×8 board and a 16-piece maximum, including one mandatory King.
- **Progression:** Pieces can gain experience and evolve; permanent collection progress is distinct from temporary run resources.

## Technical direction

The current recommended direction is React, TypeScript, and Babylon.js, with Blender and GLB/glTF for 3D assets. Babylon.js, backend services, hosting, and other implementation choices remain subject to prototype validation. The project should begin with a polished playable prototype before expanding into the full campaign or multiplayer.

Do not purchase paid services or build future infrastructure before the prototype demonstrates that they are needed.

## How to use the specifications

1. Read the Master GDD first.
2. Read the relevant supporting document before implementing a system.
3. Treat each document's authority statement as the source of truth for that system.
4. Respect each item's status:
   - **FINAL:** approved design decision.
   - **PROVISIONAL:** current recommendation; validate before locking it in.
   - **NOT DESIGNED:** do not invent an implementation. Ask for a design decision.
5. When a change affects multiple systems, update every affected document so the specifications remain consistent.
6. Build in roadmap order and test each milestone before expanding scope.

## Implementation rule

Claude and other contributors must not silently invent major gameplay rules, balance values, lore, or technical commitments. If a requirement is missing or contradictory, identify the issue and request clarification before implementing consequential behavior.

See [Document 08 — Development Roadmap & Testing](docs/Document_08.md) for the intended development workflow.
