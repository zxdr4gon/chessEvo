# Chess: Evolution — AI & Difficulty

Document 04 — AI & Difficulty

Version: 0.1 Status: Core AI philosophy FINAL; algorithms, difficulty values, and individual personalities PROVISIONAL.

---

## 1. Purpose

This document defines the AI system for Chess: Evolution.

The AI must support:

- Standard chess opponents.
- Campaign encounters.
- Distinct opponent personalities.
- Increasing difficulty across regions.
- Unique regional bosses.
- Sandbox and custom matches.
- Future multiplayer-independent AI challenges.

The goal is to create opponents that feel intelligent, distinct, and fair.

## 2. Core AI Philosophy

The AI should follow five principles:

1. Fairness: AI opponents follow exactly the same game rules as players.

2. Competence: Higher difficulties make stronger strategic decisions.

3. Personality: Different opponents have recognizable strategic preferences.

4. Transparency: The player should be able to understand important AI decisions.

5. Consistency: AI decisions must be reproducible when given the same state and configuration.

The AI must never:

- Make illegal moves.
- Ignore check or King safety.
- Receive additional turns without an explicitly defined encounter rule.
- Access hidden information unavailable to the player.
- Change its difficulty secretly during a match.
- Modify the board directly to force an outcome.

## 3. Difficulty Levels

The game should initially support five difficulty levels.

Beginner

Designed for new players.

- Recognizes basic legal moves.
- Avoids obvious illegal or nonsensical decisions.
- Has limited tactical awareness.
- May overlook longer-term strategic opportunities.

Easy

Designed for casual players.

- Recognizes basic threats.
- Makes straightforward captures.
- Protects valuable pieces inconsistently.
- Has limited long-term planning.

Normal

The standard intended difficulty.

- Understands basic tactical combinations.
- Evaluates piece safety and material.
- Recognizes common threats.
- Plans several moves ahead where practical.

Hard

Designed for experienced players.

- Stronger tactical calculation.
- Better positional evaluation.
- More consistent defensive decisions.
- Better ability coordination.
- Recognizes and punishes strategic mistakes.

Expert

The highest general-purpose difficulty.

- Deep tactical analysis within available computation limits.
- Strong positional understanding.
- More accurate long-term planning.
- Better evaluation of unusual piece abilities.
- Consistent adaptation to changing board conditions.

Difficulty should be implemented through configurable AI parameters rather than five entirely separate AI systems.

Exact search depth, time budgets, and evaluation parameters remain PROVISIONAL.

## 4. AI Personalities

Difficulty and personality are separate systems.

Difficulty determines how well an opponent evaluates the position.

Personality determines what kinds of strategies it prefers.

A Hard opponent can be aggressive, defensive, or tactical. An Easy opponent can also have those personalities, but execute them less effectively.

4.1 Aggressor

Strategic identity: Pressure and attack.

- Prioritizes attacking opportunities.
- Seeks initiative.
- Is willing to exchange material for attacking positions.
- Attempts to pressure the opposing King.
- Prefers active piece placement.

Weakness: May overcommit to attacks.

4.2 Guardian

Strategic identity: Defense and survival.

- Prioritizes King safety.
- Protects important pieces.
- Prefers stable formations.
- Avoids unnecessary exchanges.

- Looks for opportunities to punish overextension.

Weakness: May surrender initiative or miss aggressive opportunities.

4.3 Strategist

Strategic identity: Long-term positional advantage.

- Prioritizes board control.
- Values strong piece positioning.
- Looks for favorable exchanges.
- Builds coordinated formations.
- Prefers plans that improve future opportunities.

Weakness: May prioritize long-term plans over immediate tactical chances.

4.4 Tactician

Strategic identity: Immediate combinations and tactical opportunities.

- Looks for forks, pins, discovered attacks, and similar tactics.
- Prioritizes immediate threats.
- Searches for combinations involving special abilities.
- Attempts to exploit exposed pieces.

Weakness: May sacrifice positional stability for tactical opportunities.

4.5 Adaptive

Strategic identity: Flexible response.

- Evaluates the player's visible strategy.
- Changes its priorities when the situation changes.
- Avoids repeating unsuccessful approaches.
- Looks for weaknesses in the player's current army composition.

Weakness: Its behavior may be less predictable.

Adaptive behavior must be based only on information legitimately available through gameplay.

## 5. Regional AI Progression

Each region introduces stronger and more specialized opponents.

| Region | AI direction |
|---|---|
| Forsaken Kingdom | Basic strategy and recognizable chess tactics |
| Ashen Wilds | Mobility, aggressive formations, and coordinated abilities |
| Hollow Depths | Tactical combinations, control, and complex interactions |
| Obsidian Citadel | Advanced planning, specialized armies, and strong defensive responses |

Difficulty should increase through a combination of:

- AI competence.
- Enemy army composition.
- Ability combinations.
- Encounter objectives.
- Opponent personality.
- Board and encounter conditions.

The game should not rely exclusively on stronger numerical values or unfair advantages.

## 6. Boss AI

Every regional boss should have a distinct identity.

Bosses should feel like major strategic encounters rather than ordinary opponents with larger armies.

Each boss definition must include:

- Name and identity.
- Strategic personality.
- Preferred formations.
- Signature pieces.
- Signature abilities.
- Tactical priorities.
- Defensive behavior.
- Weaknesses or counterplay.
- Difficulty configuration.
- Unique encounter rules, if applicable.

Boss Design Philosophy

Bosses may have distinctive mechanics, but those mechanics must be clearly communicated.

They must not secretly break the shared rules engine.

A boss should challenge the player to recognize patterns, adjust their strategy, and exploit weaknesses.

A powerful boss ability must have meaningful counterplay.

Specific boss identities and mechanics will be designed separately.

## 7. AI Decision-Making Architecture

The AI should use a layered decision-making system.

Layer 1 — Legal Action Generation

The AI requests legal actions from the shared chess rules engine.

It must never generate or execute an action independently of the engine's validation.

Layer 2 — Position Evaluation

The AI evaluates the current board.

Potential evaluation factors:

- Material value.
- King safety.
- Piece positioning.
- Board control.
- Mobility.
- Tactical threats.
- Piece coordination.
- Ability availability.
- Status effects.
- Encounter objectives.

These factors must be configurable.

Layer 3 — Tactical Search

The AI examines possible future positions to identify:

- Captures.
- Threats.
- Defensive responses.
- Tactical combinations.

- Checkmate opportunities.
- Dangerous exchanges.
- Ability interactions.

Layer 4 — Strategic Planning

The AI evaluates longer-term plans.

Examples:

- Improving piece placement.
- Controlling important squares.
- Protecting its King.
- Coordinating multiple pieces.
- Preparing an attack.
- Restricting the player's options.

Layer 5 — Personality Modifiers

The opponent's personality influences how it evaluates available actions.

Personality should influence preferences, not override fundamental legality or make decisions nonsensical.

Layer 6 — Action Selection

The AI selects an action from its evaluated legal options.

The selected action is sent through the normal rules engine for final validation.

## 8. Custom Piece and Ability Intelligence

The AI must understand original pieces and their abilities.

It cannot rely exclusively on traditional chess assumptions.

For every custom piece, the AI should account for:

- Movement patterns.
- Capture rules.
- Passive effects.
- Triggered effects.
- Active abilities.
- Cooldowns.

- Usage limits.
- Evolution changes.
- Status effects.
- Interactions with other pieces.

Piece and ability definitions should expose structured information that the AI can evaluate.

Adding a new piece should not require rewriting the entire AI system.

The AI must also understand that a legal move can still be strategically dangerous because of an ability interaction.

## 9. Adaptive AI

Adaptive AI may adjust its strategy based on the current match.

For example:

- If the player repeatedly attacks aggressively, prioritize defensive responses.
- If the player relies heavily on one powerful piece, look for ways to restrict it.
- If the player leaves important squares undefended, exploit those opportunities.
- If a particular strategy repeatedly fails, consider alternatives.

Adaptation must follow these restrictions:

1. Only visible match information may be used.

2. The AI cannot access the player's future actions.

3. The AI cannot inspect private player data.

4. Adaptation must not secretly change the configured difficulty.

5. Adaptation cannot override the rules engine.

The player should face an opponent that responds intelligently, not one that secretly receives advantages.

## 10. AI Performance

The AI must balance strategic strength with response time.

Requirements:

- Avoid freezing the interface during calculations.
- Use configurable computation limits.
- Prioritize tactical accuracy where appropriate.
- Support weaker devices and mobile browsers.

- Allow the AI to return a legal move within an acceptable time.
- Provide an optional thinking indicator when calculations take noticeable time.

The implementation should support background computation, such as Web Workers, where appropriate.

Exact time limits and optimization methods remain PROVISIONAL.

## 11. AI Explainability

The game should eventually support an explanation feature.

After a match, players may be able to review:

- Important mistakes.
- Missed tactical opportunities.
- Major threats.
- Decisive exchanges.
- Critical ability interactions.
- Alternative moves worth considering.

The purpose is to help players improve.

Explanations should be based on actual game-state analysis, not invented narratives about why the AI supposedly made a move.

This feature is a planned enhancement, not a requirement for the first playable prototype.

## 12. Replay and Analysis

The AI architecture should support reviewing completed matches.

Potential features:

- Replay the match move by move.
- Display captured pieces.
- Show ability activations.
- Highlight important tactical moments.
- Compare selected moves with alternative legal moves.
- Provide post-match analysis.

The game should store enough structured match history to support these features.

## 13. AI Testing

The AI requires testing beyond simply checking whether it makes legal moves.

Rules Tests

- Never makes an illegal move.
- Never leaves its King in check.
- Handles custom pieces correctly.
- Handles active abilities correctly.
- Respects encounter-specific rules.

Strategic Tests

- Recognizes immediate checkmate opportunities.
- Avoids obvious material losses.
- Responds to direct threats.
- Protects important pieces.
- Uses abilities appropriately.

Personality Tests

- Aggressor favors active play.
- Guardian prioritizes defensive stability.
- Strategist values positional improvement.
- Tactician recognizes tactical combinations.
- Adaptive changes priorities in response to visible match conditions.

Difficulty Tests

- Higher difficulty should generally outperform lower difficulty across representative test sets.
- Difficulty should not depend on illegal advantages.
- Results should be measured across many positions and matches, not a single game.

Performance Tests

- Measure decision time.
- Test large ability combinations.
- Test custom pieces.
- Test on lower-powered devices.
- Verify that AI calculations do not freeze rendering or input.

## 14. Implementation Requirements for Claude

Claude must:

1. Build the AI as a separate system from the rendering layer.

2. Use the shared rules engine for legal action generation and validation.

3. Support configurable difficulty levels.

4. Support independent personality configurations.

5. Support boss-specific AI profiles.

6. Evaluate custom pieces and abilities through structured definitions.

7. Implement adaptive behavior using only visible match information.

8. Avoid unfair hidden advantages.

9. Keep AI computation from blocking the main interface.

10. Make important AI parameters configurable.

11. Build automated tests for legality, strategy, personality, and performance.

12. Keep the architecture extensible for future AI improvements.

Claude must not invent boss abilities, hidden-information mechanics, or additional AI advantages.

## 15. Open Design Items

| Item | Status |
|---|---|
| Five difficulty levels | FINAL |
| Separate difficulty and personality | FINAL |
| Five initial personalities | FINAL |
| Four-region AI progression | FINAL |
| Boss-specific AI profiles | FINAL |
| Shared rules engine integration | FINAL |
| Adaptive AI fairness restrictions | FINAL |
| Exact search algorithm | PROVISIONAL |
| Search depth and time budgets | NOT DESIGNED |
| Evaluation weights | NOT DESIGNED |
| Exact boss AI profiles | NOT DESIGNED |
| AI explanation system | PROVISIONAL |
| Replay analysis features | PROVISIONAL |
| AI performance targets | NOT DESIGNED |

---

Document authority: This document governs opponent intelligence, difficulty, personalities, and AI behavior. Chess legality belongs in Document 01; piece definitions belong in Document 02; regional encounter progression belongs in Document 03.
