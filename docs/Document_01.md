# Chess: Evolution — Gameplay & Chess Rules

01 — Gameplay & Chess Rules

Document: 01 — Gameplay & Chess Rules Version: 0.1 Status: Initial specification Priority: Critical — Core Game Engine

---

## 1. Purpose

This document defines the fundamental rules governing gameplay in Chess: Evolution.

It establishes:

- The traditional chess foundation.
- Turn structure and action economy.
- Legal movement and captures.
- Check, checkmate, and king safety.
- Special movement rules.
- Custom piece movement.
- Ability activation and interactions.
- Status effects and temporary conditions.
- Match outcomes.
- Rules validation and conflict resolution.

The rules engine must support traditional chess and every planned game mode using a shared underlying system.

## 2. Core Rules Philosophy

Chess: Evolution retains traditional chess as its foundation.

New mechanics should expand strategic possibilities without making the game unpredictable or fundamentally disconnected from chess.

The following principles apply:

1. Every piece must have explicitly defined movement and capture behavior.

2. Every move must be validated before it changes the game state.

3. A player's King cannot be left in check after their turn.

4. Abilities cannot silently bypass fundamental king-safety rules.

5. Both players and AI opponents operate under the same rules.

6. Special encounter rules must be explicitly defined.

7. Every ability must have predictable timing and clearly defined interactions.

Default rule: Traditional chess rules apply unless a specific game mechanic explicitly modifies them.

## 3. Board and Game State

3.1 Standard Board

The standard campaign board uses:

- 8 × 8 squares.
- 64 total squares.
- Two opposing armies.
- Traditional starting formations by default.

Special encounters and custom modes may introduce different board dimensions or layouts.

3.2 Game State

The engine must track:

- Board dimensions.
- Piece positions.
- Piece ownership.
- Piece identities and types.
- Piece evolution and upgrades.
- Current player.
- Current turn.
- Available abilities.
- Ability cooldowns and usage limits.
- Active status effects.
- Castling rights.
- En passant availability.
- Promotion state.
- Check status.
- Match-ending conditions.
- Encounter-specific rules.

The game state must be independent of the 3D rendering system.

3.3 Piece Identity

Every piece must have a unique runtime identity.

This is important because two pieces of the same type may have different:

- Evolution paths.
- Abilities.
- Upgrades.
- Status effects.
- Cooldowns.
- Ownership.

The engine must distinguish between a piece's underlying type and its individual instance.

## 4. Turn Structure

4.1 Standard Turn

The default turn structure is:

1. Start-of-turn effects resolve.

2. The player receives their available action.

3. The player selects a legal move or permitted active ability.

4. The engine validates the action.

5. The action executes.

6. Movement and capture effects resolve.

7. Triggered abilities activate.

8. End-of-turn effects resolve.

9. The engine checks for checkmate, stalemate, and other ending conditions.

10. The turn passes to the opponent if the match continues.

4.2 Action Economy

The standard game uses one primary action per turn.

A normal piece move consumes that action.

An active ability must explicitly specify whether it:

- Replaces a normal move.
- Modifies a normal move.
- Uses a separate action under a special rule.

Separate actions are not permitted by default.

An ability cannot provide an additional free move unless its definition explicitly permits it.

4.3 Invalid Actions

An invalid action:

- Does not change the board.
- Does not consume the player's turn.
- Does not consume ability charges.
- Does not trigger movement-related effects.

The interface should communicate why the action was rejected.

## 5. Traditional Chess Rules

The standard campaign preserves traditional chess rules.

5.1 Piece Movement

The initial traditional pieces are:

| Piece | Movement |
|---|---|
| King | One square in any direction |
| Queen | Any number of unobstructed squares horizontally, vertically, or diagonally |
| Rook | Any number of unobstructed horizontal or vertical squares |
| Bishop | Any number of unobstructed diagonal squares |
| Knight | L-shaped movement; may jump over other pieces |
| Pawn | Forward movement, diagonal captures, initial two-square movement, promotion |

5.2 Captures

- A piece may capture an opposing piece when its movement and capture rules permit.
- A piece cannot capture another friendly piece.
- Captured pieces are removed from the board.
- Captures may activate abilities or encounter effects.
- Capturing a King is never permitted.

5.3 King Safety

The King is the most important piece in traditional chess.

The following rules are mandatory in standard encounters:

- A player cannot make a move that leaves their King in check.
- A player in check must resolve the check.
- A King cannot move onto an attacked square.
- A King cannot be captured.
- Checkmate ends the match.

Abilities and special movement must respect these rules unless a specific alternative game mode explicitly changes the rules.

5.4 Check

A King is in check when an opposing piece currently threatens its square according to the rules engine.

A player in check must resolve the threat.

Valid responses generally include:

- Moving the King.
- Capturing the attacking piece.
- Blocking the attack, where applicable.
- Using a legal ability that genuinely removes the threat.

5.5 Checkmate

Checkmate occurs when:

- A King is in check.
- No legal action can resolve the check.

The player delivering checkmate wins.

5.6 Stalemate

By default, stalemate results in a draw.

Special encounters may define alternative outcomes, but these must be clearly communicated before the encounter begins.

5.7 Castling

Traditional castling is supported.

The engine must verify:

- The King and relevant Rook have not moved.
- The squares between them are unoccupied.
- The King is not currently in check.
- The King does not pass through an attacked square.
- The King does not finish on an attacked square.

Any special ability that changes a King or Rook's movement must define how it interacts with castling.

5.8 En Passant

Traditional en passant is supported.

The engine must:

- Track the relevant opposing Pawn's initial two-square move.
- Allow the capture only on the immediately following opportunity.
- Remove the captured Pawn from its actual square.
- Revalidate King safety after the capture.

5.9 Promotion

A Pawn reaching the final rank must promote.

Traditional promotion options:

- Queen.
- Rook.
- Bishop.
- Knight.

Campaign encounters may introduce alternative promotion options through the player's configured piece pool.

Promotion must never produce an illegal position.

5.10 Draw Conditions

Traditional chess draw rules should be supported:

- Stalemate.
- Threefold repetition.
- Fifty-move rule.

- Insufficient material.

Campaign encounters may override selected draw conditions through explicitly defined rules.

## 6. Custom Piece Movement

Custom pieces must use a structured movement system.

A piece definition should distinguish between:

Movement

How the piece travels across the board.

Capture

Which enemy pieces it can capture and under what conditions.

Special Movement

Additional movement behavior, such as jumping, passing over pieces, or conditional movement.

Ability

A separate effect that may modify the board or game state.

Movement and abilities must not be treated as interchangeable concepts.

6.1 Movement Validation

Every custom movement must specify:

- Direction.
- Distance.
- Range.
- Whether movement can jump over pieces.
- Whether the destination must be empty.
- Whether an enemy can be captured.
- Whether friendly pieces block movement.
- Whether movement is conditional.
- Whether movement changes depending on the piece's orientation.

6.2 Movement and King Safety

All custom movement must be processed through the central rules engine.

The engine must verify that:

- The destination is legal.
- Friendly pieces are not illegally displaced.
- Captures follow the piece's capture definition.
- The moving player's King remains safe.

## 7. Ability System

Abilities are divided into three primary activation categories.

7.1 Passive Abilities

Passives operate automatically whenever their conditions are satisfied.

Examples:

- Increased defensive protection.
- Improved movement under a defined condition.
- A limited aura affecting nearby pieces.

7.2 Triggered Abilities

Triggered abilities activate following a specific event.

Examples:

- Activating after a successful capture.
- Activating when an allied piece is threatened.
- Activating when a piece enters a designated square.

Triggered abilities must specify whether they resolve immediately or enter a defined resolution queue.

7.3 Active Abilities

Active abilities require deliberate player input.

Every active ability must define:

- Activation window.
- Target.

- Range.
- Action cost.
- Cooldown or usage limit.
- Duration.
- Restrictions.
- Whether it modifies or replaces normal movement.

7.4 Ability Definition Requirements

Every ability must have:

| Field | Requirement |
|---|---|
| ID | Unique identifier |
| Name | Display name |
| Description | Player-facing explanation |
| Activation type | Passive, triggered, or active |
| Trigger | Exact activation condition |
| Target | Valid target types |
| Range | Valid distance or area |
| Duration | How long the effect lasts |
| Cooldown | Time or turns before reuse |
| Usage limit | Maximum activations |
| Action cost | What the ability consumes |
| Restrictions | Conditions preventing use |
| Resolution | Exact effect on game state |

7.5 Ability Restrictions

Abilities cannot:

- Secretly capture a King.
- Cause a player to make an illegal move.
- Ignore friendly-piece restrictions without an explicit rule.
- Create contradictory game states.
- Bypass check validation by default.

An ability that modifies movement, protection, attacks, or positioning must be validated after its effects are applied.

## 8. Status Effects

The engine must support temporary and persistent status effects.

Potential categories include:

- Protection.
- Immobilization.
- Movement modification.
- Attack modification.
- Ability suppression.
- Damage prevention, if a future mechanic introduces damage.
- Temporary vulnerability.
- Area effects.

Every status effect must define:

1. Its source.

2. Its target.

3. Its activation conditions.

4. Its duration.

5. Its stacking behavior.

6. Its expiration conditions.

7. Whether it can be removed or resisted.

8. Its interaction with other effects.

The initial status-effect catalogue will be defined separately.

## 9. Ability and Effect Conflict Resolution

This is a critical system.

Multiple abilities may interact simultaneously.

For example:

- One ability protects a piece from capture.
- Another ability guarantees a capture.
- A third ability modifies movement.

The engine needs a centralized resolution system.

Required resolution principles

1. Fundamental legality is checked.

2. Valid actions are selected.

3. Action effects are applied in a defined order.

4. Triggered effects resolve according to priority.

5. Resulting positions are validated.

6. Invalid results are rejected or handled by the explicitly defined ability rule.

Each ability must declare its priority or resolution category where conflicts are possible.

The engine must never depend on arbitrary execution order.

## 10. Piece Evolution and Upgrades

Evolution can modify:

- Movement.
- Capture rules.
- Abilities.
- Range.
- Cooldowns.
- Strategic roles.

An evolution must not silently overwrite unrelated piece properties.

Every evolution must specify:

- Starting piece.
- Available evolution choices.
- Resulting movement.
- Resulting abilities.
- Removed abilities.
- Tradeoffs.
- Compatibility with existing upgrades.

Evolution changes must be validated against the same rules engine as ordinary pieces.

## 11. Encounter-Specific Rules

Some encounters may introduce additional mechanics.

Examples:

- Modified board dimensions.
- Restricted piece selections.
- Special objectives.
- Temporary environmental effects.
- Modified promotion rules.
- Unique boss mechanics.

Every encounter must declare its rules before gameplay begins.

Encounter rules must not silently modify the underlying chess engine.

Instead, they should operate through explicit rule modifiers.

## 12. Match Outcomes

The standard match outcomes are:

- Player victory through checkmate.
- Opponent victory through checkmate.
- Draw through traditional draw conditions.
- Encounter-specific victory or defeat conditions.

The campaign system handles the consequences of a match outcome separately.

A match result must be recorded with:

- Winner.
- Final board state.
- Ending condition.
- Captured pieces.
- Abilities used.
- Encounter ID.
- Relevant match statistics.

## 13. Rules Engine Architecture

The game engine must be independent of the interface and 3D renderer.

The same rules engine should power:

- Player move validation.
- AI move validation.
- Campaign encounters.
- Sandbox.
- Custom chess.
- Multiplayer.
- Replay systems.

Required conceptual modules

1. Board State Manager.

2. Piece Definition Registry.

3. Movement Generator.

4. Capture Validator.

5. King Safety Validator.

6. Ability Manager.

7. Status Effect Manager.

8. Turn Manager.

9. Action Resolution System.

10. Match Outcome Evaluator.

11. Encounter Rule Modifier System.

12. Replay and Event History Manager.

These are logical responsibilities, not necessarily separate software packages.

## 14. Testing Requirements

The rules engine must have extensive automated tests.

Traditional Chess Tests

- Every traditional piece's movement.
- Blocked movement.
- Legal and illegal captures.
- Check detection.
- Checkmate.
- Stalemate.
- Castling.
- En passant.
- Promotion.
- Draw conditions.

Custom Piece Tests

- Custom movement.
- Jumping.
- Conditional movement.
- Special captures.
- Friendly-piece interactions.
- King safety.

Ability Tests

- Passive activation.
- Triggered activation.

- Active activation.
- Cooldowns.
- Usage limits.
- Invalid targets.
- Conflicting abilities.
- Duration and expiration.

Integration Tests

- Player versus AI.
- AI versus AI.
- Campaign encounters.
- Special encounter modifiers.
- Multiplayer move validation.
- Replays producing identical game states.

The engine should also be tested against known traditional chess positions and perft-style move-generation tests.

## 15. Implementation Requirements for Claude

Claude must follow these requirements:

1. Never mix rendering code with core chess rules.

2. Never allow the UI to independently determine legal moves.

3. Never allow the AI to bypass move validation.

4. Never hardcode custom piece behavior throughout the engine.

5. Use structured piece and ability definitions.

6. Make rule resolution deterministic.

7. Add automated tests alongside every major mechanic.

8. Document any necessary deviations from traditional chess.

9. Do not silently invent missing gameplay rules.

10. Preserve backward compatibility when expanding the piece system.

## 16. Open Design Items

The following details still require dedicated design and playtesting.

| Item | Status |
|---|---|
| Exact active ability action economy | PROVISIONAL |
| Ability resolution priority hierarchy | NOT DESIGNED |
| Full status-effect catalogue | NOT DESIGNED |
| Custom movement schema | PROVISIONAL |
| Alternative promotion pool | PROVISIONAL |

| Special boss rule exceptions | NOT DESIGNED |
| Custom board dimensions and topology | NOT DESIGNED |
| Full draw-condition configuration | PROVISIONAL |
| Exact multiplayer timing and synchronization | NOT DESIGNED |

Campaign source of truth

The campaign structure and lives system are resolved in Document 03 — Campaign & Progression. A full campaign contains four regions; each region is a separate regional run of 8–10 encounters, including its regional boss, and begins with three lives. Regional failure restarts the current region while previously completed regions remain complete. Document 03 governs campaign progression; this document governs chess rules and encounter-level rule resolution.

---

END OF DOCUMENT
