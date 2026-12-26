# Chess: Evolution — Master Game Design Document

Master Game Design Document

Document: 00 — Master GDD Version: 0.1 Status: Initial design foundation Project type: 3D browser-based strategy game

---

## 1. Game Overview

Concept

Chess: Evolution is a dark fantasy chess roguelike that combines traditional chess strategy with evolving pieces, unique abilities, custom armies, and procedural campaign progression.

Players begin with a traditional chess foundation and gradually discover new pieces, evolve their armies, acquire powerful abilities, and face increasingly challenging opponents.

Every run presents new strategic possibilities.

Core Hook

Chess meets roguelike progression.

Traditional chess becomes a foundation for a much larger strategic experience.

Genre

- Strategy
- Roguelike
- Chess
- Fantasy
- Turn-based tactics

Platform

Browser-first web application, designed to support desktop and mobile interfaces.

Visual Identity

Dark fantasy, gothic architecture, magical environments, detailed sculptural 3D chess pieces, atmospheric lighting, and premium interface design.

---

## 2. Core Design Philosophy

Chess: Evolution is built around five principles.

2.1 Strategy First

Player decisions should determine outcomes. Randomness should introduce interesting choices rather than arbitrarily decide victories.

2.2 Traditional Chess Foundation

The game should remain recognizable as chess. Traditional movement, check, checkmate, king safety, and strategic positioning remain foundational.

2.3 Meaningful Evolution

Pieces should develop new strategic roles through evolution. Upgrades should introduce interesting tradeoffs rather than simply increase strength.

2.4 Counterplay and Fairness

Every powerful ability must have potential counterplay. AI opponents must obey the same fundamental rules as players.

2.5 Expandability

The architecture must support new pieces, abilities, encounters, regions, game modes, and custom rules without requiring major rewrites.

---

## 3. Primary Gameplay Loop

The main campaign follows this progression:

1. Prepare an army.

2. Enter a branching encounter map.

3. Choose an encounter.

4. Play a chess match or complete a special challenge.

5. Receive rewards.

6. Acquire, replace, upgrade, or evolve pieces.

7. Prepare for increasingly difficult opponents.

8. Defeat regional bosses.

9. Progress through the campaign.

10. Complete the final region and defeat the ultimate boss.

The player also earns permanent progression that carries into future campaigns.

---

## 4. Core Game Systems

4.1 Chess System

The game uses a custom chess rules engine.

Foundational mechanics include:

- Traditional chess movement.
- Captures and legal moves.
- Check and checkmate.
- King safety.
- Castling and en passant where applicable.
- Promotion.
- Stalemate and draw conditions.

New pieces and abilities extend this foundation without compromising fundamental game legality.

4.2 Army System

- Standard campaign armies begin with traditional chess formations.
- Standard army size is 16 pieces.
- The King is mandatory in standard campaign encounters.
- Players can replace pieces through encounters and rewards.
- Certain encounters permit expanded or modified armies.
- Legendary pieces have strict composition limits.

4.3 Ability System

Abilities use three primary activation types:

- Passive: Automatically active when conditions are satisfied.

- Triggered: Automatically activates following a defined event.
- Active: Deliberately activated by the player.

Every ability must specify its activation conditions, timing, targets, range, duration, limitations, and action cost.

4.4 Piece Evolution

Pieces gain experience and unlock branching evolution choices.

Evolution can change:

- Movement.
- Abilities.
- Strategic roles.
- Strengths and weaknesses.

Evolution decisions generally remain permanent for the current run.

4.5 AI System

The AI combines difficulty levels with distinct opponent personalities.

Examples include:

- Aggressive.
- Defensive.
- Tactical.
- Adaptive.
- Strategic.

Bosses have unique strategies and signature mechanics.

---

## 5. Roguelike Campaign

5.1 Campaign Structure

The campaign contains four themed regions:

1. The Forsaken Kingdom.

2. The Ashen Wilds.

3. The Hollow Depths.

4. The Obsidian Citadel.

Each region has its own environments, encounters, enemies, rewards, and regional boss.

The campaign uses branching encounter maps with randomized paths and encounters.

5.2 Encounter Types

Seven encounter categories are planned:

- Battle.
- Treasure.
- Challenge.
- Recovery.
- Elite.
- Forge.
- Boss.

Each encounter type has its own reward structure.

5.3 Lives and Defeat

The proposed regional structure uses three lives.

- Ordinary battle losses cost one life.
- Elite and boss encounters can have special consequences.
- Recovery encounters can restore lives under limited conditions.
- Losing all lives restarts the current region.
- Previously completed regions remain cleared.

5.4 Rewards

Rewards include:

- New pieces.
- Piece upgrades.
- Evolution opportunities.
- Relics.
- Currency.
- Special abilities.
- Permanent unlocks.

---

## 6. Permanent Progression

Progression is primarily horizontal.

Players unlock additional strategic options rather than accumulating unlimited permanent power.

Piece Unlocking

Three acquisition methods:

1. Discoveries during runs.

2. Permanent currency purchases.

3. Achievements and special boss victories.

Currency

Essence

- Permanent currency.
- Used for collection and content unlocks.

Gold

- Temporary currency.
- Used during a campaign region for shops, upgrades, forging, and services.

---

## 7. Game Modes

The long-term game includes:

Campaign

The primary roguelike experience.

Sandbox

Experiment with armies, pieces, abilities, and rules.

Custom Chess

Create and play customized chess rulesets.

Multiplayer

Challenge other players with traditional or customized armies.

Collection

Inspect unlocked pieces, their abilities, rarity, lore, and evolution paths.

Challenges

Complete special scenarios and strategic objectives.

These modes should share the same underlying rules engine wherever possible.

---

## 8. World and Narrative Direction

The world follows a dark fantasy aesthetic.

The four regions should feel like distinct places with their own histories, environments, enemies, and visual identities.

The initial thematic direction:

- The Forsaken Kingdom: Ruined castles, fallen knights, corrupted royalty.
- The Ashen Wilds: Ancient forests, magical creatures, nature magic.
- The Hollow Depths: Underground temples, forgotten civilizations, shadow magic.
- The Obsidian Citadel: The final stronghold, powerful enemies, and endgame bosses.

A detailed lore bible, characters, factions, and overarching narrative will be developed separately.

---

## 9. Visual and Audio Direction

Visual Goals

- High-quality 3D chess pieces.
- Detailed sculptural models.
- Gothic and dark fantasy environments.
- Dramatic lighting and shadows.
- Atmospheric fog and magical particles.

- Distinctive board designs.
- Smooth and deliberate animations.
- Premium, readable UI.

Camera

Hybrid camera system:

- Comfortable default gameplay angle.
- Player-controlled zoom.
- Player-controlled rotation.
- Optional cinematic views.

Audio

- Atmospheric regional soundtracks.
- Distinctive piece movement and capture sounds.
- Ability-specific sound effects.
- Boss encounter audio.
- Responsive UI sounds.

Visual quality is a major project priority. Placeholder assets must not become the permanent visual standard.

---

## 10. Technical Direction

The initial technical recommendations are:

| Area | Technology |
|---|---|
| Frontend | React |
| Language | TypeScript |
| 3D engine | Babylon.js |
| Modeling | Blender |
| Asset format | GLB / glTF |
| Chess engine | Custom TypeScript |
| Backend | Supabase |
| Database | PostgreSQL |
| Hosting | Vercel |
| Version control | GitHub |
| Unit testing | Vitest |
| Browser testing | Playwright |

These selections will be validated during technical prototyping.

Architectural Requirements

- Separate game rules from visual rendering.
- Separate piece movement from ability behavior.
- Use a centralized move-validation system.
- Ensure the AI uses the same legal rules as the player.
- Keep multiplayer move validation server-authoritative.
- Design systems to support additional content.
- Keep game data structured and maintainable.

---

## 11. Development Philosophy

Claude will handle the majority of implementation.

The development workflow:

1. Establish requirements.

2. Design architecture.

3. Implement one system at a time.

4. Write automated tests.

5. Test the game visually and mechanically.

6. Review and refine.

7. Integrate completed systems.

8. Deploy working milestones.

Development must prioritize quality and stability over rushing to add features.

The first prototype should establish the visual and technical foundation before expanding into the complete game.

---

## 12. Scope and Future Expansion

The initial project should establish a polished playable campaign foundation.

Future expansions can include:

- Additional regions.
- More original pieces.

- More evolution paths.
- Additional bosses.
- Advanced multiplayer.
- Ranked modes.
- Community-created pieces and rules.
- Custom campaigns.
- Expanded lore and worldbuilding.

The architecture should anticipate these possibilities without attempting to implement everything immediately.

---

## 13. Design Status and Authority

Every mechanic must have one of three statuses:

- FINAL: Explicitly established and approved.
- PROVISIONAL: Current recommended design, subject to refinement.
- NOT DESIGNED: Requires further specification.

This document establishes the high-level vision. Detailed mechanics belong in their corresponding documents.

Development Rule

Claude must not independently invent major gameplay rules or silently resolve important ambiguities.

When requirements conflict or are incomplete, Claude must identify the issue and request clarification before implementing consequential behavior.

All documents must remain consistent with this Master GDD.

---

END OF DOCUMENT
