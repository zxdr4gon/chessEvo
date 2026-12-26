# Chess: Evolution — Pieces & Evolution

02 — Pieces & Evolution

Document: 02 — Pieces & Evolution Version: 0.1 Status: Initial specification Priority: Critical — Core Gameplay Content

---

## 1. Purpose

This document defines the piece system used throughout Chess: Evolution.

It establishes:

- Traditional and original piece categories.
- Piece classifications and strategic roles.
- Rarity and availability.
- Piece definitions and attributes.
- Movement and ability integration.
- The permanent piece collection.
- Piece acquisition and replacement.
- Piece evolution and experience.
- Upgrades and modifications.
- Army composition limits.
- The initial original-piece roster.
- Visual and animation requirements.
- Balancing and testing standards.

The system must support the continuous introduction of new pieces without requiring fundamental changes to the chess engine.

## 2. Piece System Philosophy

Pieces are the central source of strategic variety in Chess: Evolution.

Every original piece should have a recognizable identity and a reason to exist.

The following principles apply:

1. Every piece must offer a distinct strategic purpose.

2. Rarity does not automatically determine usefulness.

3. Strong pieces must have weaknesses and counterplay.

4. Evolution should create meaningful choices.

5. Pieces should complement different army compositions.

6. No single piece should become mandatory for competitive play.

7. Original pieces must respect the central chess rules engine.

8. Visual identity should communicate a piece's strategic identity.

A Common piece can remain useful throughout the game, while a Legendary piece may be powerful only in particular situations.

## 3. Piece Categories

Pieces are divided into three broad categories.

3.1 Traditional Pieces

The six original chess pieces:

- King
- Queen
- Rook
- Bishop
- Knight
- Pawn

These provide the foundation for standard gameplay.

Traditional pieces may receive special campaign evolutions or upgrades, but their fundamental identities should remain recognizable.

3.2 Original Pieces

These are the custom fantasy pieces introduced by Chess: Evolution.

They may have:

- Unique movement patterns.
- Special abilities.
- Unusual capture conditions.
- Support effects.
- Defensive mechanics.
- Strategic control effects.

Original pieces are the primary source of collection variety.

3.3 Legendary Pieces

Legendary pieces are particularly distinctive pieces with unusual mechanics.

They may:

- Introduce unique movement systems.
- Have exclusive evolution paths.
- Modify interactions between other pieces.
- Provide unusual strategic opportunities.

Legendary pieces should be rare and composition-limited.

They must not simply outperform every other piece.

## 4. Strategic Classifications

Every piece receives one or more strategic classifications.

| Classification | Purpose |
|---|---|
| Attacker | Threatens and captures enemy pieces |
| Defender | Protects important positions or allied pieces |
| Mobility | Provides unusual movement and positioning |
| Support | Improves the effectiveness of allied pieces |
| Control | Restricts enemy movement or board access |
| Disruptor | Interferes with enemy plans and formations |
| Hybrid | Combines multiple strategic functions |

These classifications help players understand army composition.

They also allow the AI to evaluate different types of armies.

## 5. Rarity System

Five rarity levels are used.

| Rarity | Identity | Availability |
|---|---|---|
| Common | Straightforward and reliable | Frequent |
| Uncommon | Specialized mechanics | Moderate |
| Rare | Distinctive abilities | Limited |
| Epic | Complex and powerful combinations | Uncommon |
| Legendary | Unique strategic identity | Very limited |

5.1 Rarity Principles

Rarity determines availability and uniqueness, not absolute strength.

A Legendary piece should not automatically have higher movement range, more abilities, or better statistics than a Common piece.

Instead, rarity can reflect:

- Mechanical complexity.
- Uniqueness.
- Strategic specialization.
- Acquisition difficulty.
- Exclusive evolution possibilities.

5.2 Proposed Army Limits

The standard campaign army has a maximum of 16 pieces.

The initial composition rules are:

- One mandatory King.
- A maximum of 16 total pieces.
- Legendary pieces have restricted availability.
- Special encounters can modify army limits.
- The army must satisfy encounter-specific composition rules.

Exact rarity-based quantity limits will be finalized after playtesting.

## 6. Standard Piece Definition

Every piece must have a structured definition.

Required fields

| Field | Description |
|---|---|
| ID | Unique permanent identifier |
| Name | Piece name |
| Description | Player-facing explanation |
| Category | Traditional, Original, Legendary |
| Rarity | Common through Legendary |
| Classifications | Strategic roles |
| Movement | Movement definition |
| Capture | Capture behavior |

| Field | Description |
|---|---|
| Abilities | Associated abilities |
| Evolution paths | Available evolution branches |
| Army limits | Composition restrictions |
| Unlock method | Acquisition requirements |
| Visual reference | Model and visual identity |
| Animation profile | Movement and ability animations |
| Sound profile | Associated audio |
| Balance profile | Strengths, weaknesses, counters |

Every individual piece on the board must also have its own runtime identity.

This allows two identical pieces to have different evolutions, upgrades, and active effects.

## 7. Movement and Ability Architecture

Movement and abilities must remain separate systems.

For example:

A piece might move like a Bishop but possess an ability that temporarily protects an adjacent allied piece.

Its movement remains a Bishop-style movement pattern.

Its protection effect is handled by the ability system.

This separation is essential for maintainability.

7.1 Movement Types

The system should support:

- Sliding movement.
- Fixed-distance movement.
- Jumping movement.
- Directional movement.
- Conditional movement.
- Multi-stage movement.
- Modified capture patterns.
- Special movement through abilities.

7.2 Ability Types

The system supports:

- Passive.
- Triggered.
- Active.

An ability may also have tags describing its behavior, such as defensive, offensive, mobility, support, or control.

7.3 Reusable Mechanics

Common effects should be reusable.

For example:

- Protection.
- Movement enhancement.
- Movement restriction.
- Temporary displacement.
- Capture modification.
- Area effects.
- Ability suppression.

New pieces should combine reusable mechanics whenever possible instead of introducing entirely separate systems.

## 8. Piece Collection

Players maintain a permanent collection of unlocked pieces.

The collection interface should provide:

- Piece model preview.
- Name and rarity.
- Description.
- Movement information.
- Ability descriptions.
- Strategic classifications.
- Evolution tree.
- Unlock requirements.
- Available skins or visual variations, if applicable.

Players should be able to inspect pieces before choosing them for a run.

Locked pieces may appear in the collection with their unlock conditions visible.

## 9. Piece Acquisition

Pieces are acquired through three primary systems.

9.1 Discovery

Players discover pieces during encounters.

Discoveries can:

- Unlock a piece permanently.
- Offer a temporary piece for the current run.
- Introduce an evolution or modification.
- Reveal a special piece through a hidden encounter.

A temporary discovery must clearly indicate whether it is permanent or run-specific.

9.2 Currency

Essence can unlock selected pieces from the permanent collection.

The collection shop should provide predictable progression rather than relying entirely on random rewards.

9.3 Achievements

Certain pieces require special achievements.

Examples:

- Defeat a regional boss.
- Complete a campaign under a special restriction.
- Win using a particular strategic classification.
- Complete a difficult encounter without losing a piece.
- Discover a hidden campaign route.

Legendary pieces may use these exclusive unlock methods.

## 10. Army Composition

The standard campaign begins with a traditional 16-piece formation.

During a run, players may:

- Replace pieces.
- Discover new pieces.
- Upgrade existing pieces.
- Evolve pieces.
- Modify abilities.
- Expand their army through special encounters.

The army cannot exceed its applicable composition limit.

10.1 Replacement

When replacing a piece:

- The player must understand what is being replaced.
- The new piece must satisfy army composition rules.
- The replaced piece is removed from the current run's army.
- Permanent collection ownership is unaffected.

10.2 Expanded Armies

Certain encounters may allow armies larger than 16 pieces.

These encounters must explicitly define:

- Maximum size.
- Starting formation.
- Additional deployment rules.
- Special victory conditions.

Expanded armies are not automatically available in standard campaign battles.

## 11. Piece Experience and Evolution

Piece evolution is one of the game's major progression systems.

Pieces gain experience through gameplay and eventually unlock evolution opportunities.

11.1 Experience

Potential sources of experience include:

- Participating in successful encounters.
- Capturing opposing pieces.

- Completing special objectives.
- Contributing to boss victories.
- Completing evolution-specific challenges.

Experience should reward useful participation without encouraging repetitive or meaningless actions.

11.2 Levels

The initial proposal is a five-level progression system.

| Level | Progression |
|---|---|
| 1 | Base piece |
| 2 | Minor development or stat modifier |
| 3 | First evolution choice |
| 4 | Additional development |
| 5 | Advanced evolution choice |

This is a proposed framework, not a finalized numerical balance system.

11.3 Branching Evolution

At important progression milestones, the player chooses between different evolutionary paths.

For example, a mobility-focused piece could evolve into:

- An aggressive version with improved offensive positioning.
- A defensive version with protective capabilities.

Neither option should be universally superior.

11.4 Evolution Rules

- Evolution choices are generally permanent for the current run.
- Evolution may change movement or abilities.
- Evolution may introduce new weaknesses.
- Some pieces have multiple branches.
- Some pieces have no evolution path.
- Legendary pieces may have exclusive evolution mechanics.
- A special encounter may permit evolution reversal.

Evolution must preserve the piece's identity while creating a meaningful strategic difference.

## 12. Upgrades and Modifications

Evolution and upgrades are separate systems.

Evolution changes a piece's strategic identity.

Upgrades improve or modify an existing piece without necessarily changing its identity.

Possible upgrade categories:

Offensive

- Improved capture opportunities.
- Additional offensive conditions.
- Modified attack behavior.

Defensive

- Protection effects.
- Resistance to certain abilities.
- Defensive positioning benefits.

Mobility

- Expanded movement options.
- Conditional movement improvements.
- Better repositioning.

Support

- Improved allied-piece effects.
- Expanded aura range.
- Additional support conditions.

Utility

- Cooldown modifications.
- Additional ability charges.
- New situational effects.

Every upgrade must have limitations and a defined balance cost.

## 13. Relics and Army-Wide Effects

Relics are separate from individual pieces.

They provide effects that may influence:

- The entire army.
- Certain piece classifications.
- Specific movement types.
- Ability activation.
- Encounter rewards.
- Campaign economy.

Relics can introduce powerful combinations.

However:

- Their effects must be clearly described.
- Stacking rules must be explicit.
- Conflicting effects must use the central resolution system.
- Relics must not bypass fundamental game legality.

Relics will be specified in the campaign and progression document.

## 14. Initial Original Piece Roster

The first release should introduce 12 original pieces.

The following roster is the proposed initial direction.

Individual abilities and numerical values remain subject to balancing and implementation review.

14.1 Lancer

Rarity: Common Classifications: Attacker, Mobility

Base concept:

A fast-moving infantry fighter designed to pressure enemy positions.

Movement:

- Standard Knight movement.
- An additional forward movement option into an empty square.

Ability direction:

- No complicated active ability.
- Its additional movement is part of its movement definition.

Strengths:

- Flexible positioning.
- Early pressure.
- Multiple movement options.

Weaknesses:

- Limited defensive utility.
- Predictable movement.

Visual identity: An armored cavalry-inspired warrior with a long spear.

14.2 Sentinel

Rarity: Uncommon Classifications: Defender, Support

Base concept:

A defensive guardian that protects nearby allied pieces.

Movement:

- Rook-style sliding movement.

Ability direction:

- Passive defensive protection for a defined nearby allied piece or area.

Strengths:

- Defensive formations.
- Protecting important pieces.
- Holding strategic positions.

Weaknesses:

- Limited offensive specialization.

- Position-dependent ability.

Visual identity: A heavily armored knight with a shield and imposing silhouette.

14.3 Arcanist

Rarity: Rare Classifications: Support, Control

Base concept:

A magical specialist that enhances nearby allies.

Movement:

- Bishop-style diagonal movement.

Ability direction:

- A support effect that temporarily enhances an adjacent allied piece.

Strengths:

- Army synergy.
- Supporting powerful pieces.
- Tactical positioning.

Weaknesses:

- Depends on allied positioning.
- Vulnerable when isolated.

Visual identity: A robed spellcaster with a glowing arcane staff.

14.4 Phantom

Rarity: Rare Classifications: Mobility, Disruptor

Base concept:

A mysterious piece capable of unusual movement through occupied spaces.

Movement:

- Bishop-style diagonal movement.
- A special movement option involving passing over a single occupied square.

Ability direction:

- Special traversal rather than a conventional support or attack ability.

Strengths:

- Unexpected positioning.
- Access to restricted squares.
- Disrupting formations.

Weaknesses:

- Its special traversal must have strict restrictions.
- Vulnerable after committing to aggressive positions.

Visual identity: A spectral armored figure with translucent magical details.

14.5 Warden

Rarity: Uncommon Classifications: Defender, Control

Base concept:

A territorial guardian that controls nearby squares.

Movement:

- Limited orthogonal movement.

Ability direction:

- Passive area control that affects defined enemy movement options.

Strengths:

- Restricting enemy approaches.

- Protecting important squares.
- Defensive formations.

Weaknesses:

- Limited mobility.
- Less effective on open boards.

Visual identity: A towering stone guardian carrying a massive shield.

14.6 Reaver

Rarity: Uncommon Classifications: Attacker, Disruptor

Base concept:

An aggressive fighter specializing in offensive pressure.

Movement:

- A defined short-range diagonal movement pattern.

Ability direction:

- A capture-related triggered effect with a carefully balanced limitation.

Strengths:

- Tactical captures.
- Offensive pressure.
- Punishing exposed pieces.

Weaknesses:

- Limited long-range mobility.
- Vulnerable to defensive formations.

Visual identity: A dark armored executioner carrying a curved blade.

14.7 Oracle

Rarity: Epic Classifications: Support, Control

Base concept:

A strategic piece that influences the battlefield through predictive magic.

Movement:

- Queen-like movement with a restricted range.

Ability direction:

- A limited ability that reveals or modifies a defined tactical interaction.

Strengths:

- Strategic flexibility.
- Information and control.
- Supporting complex combinations.

Weaknesses:

- High strategic value makes positioning important.
- Ability usage is limited.

Visual identity: An ancient hooded seer surrounded by floating magical symbols.

14.8 Berserker

Rarity: Rare Classifications: Attacker, Hybrid

Base concept:

A dangerous offensive piece that becomes more effective under specific combat conditions.

Movement:

- Short-range movement in multiple directions.

Ability direction:

- A triggered offensive enhancement after satisfying a defined capture-related condition.

Strengths:

- Offensive momentum.
- Tactical combinations.
- Punishing mistakes.

Weaknesses:

- Aggressive positioning.
- Vulnerability to counterattacks.

Visual identity: A heavily armored warrior with an oversized weapon and crimson magical effects.

14.9 Chronomancer

Rarity: Epic Classifications: Support, Mobility

Base concept:

A time-manipulating specialist that modifies the timing of selected effects.

Movement:

- Defined limited-range diagonal movement.

Ability direction:

- A restricted active ability that modifies a specific piece interaction or effect duration.

Strengths:

- Unusual tactical opportunities.
- Ability-based support.
- Flexible planning.

Weaknesses:

- Limited movement.
- Strict ability usage restrictions.

Visual identity: An ancient mage with a magical clockwork apparatus.

14.10 Dread Knight

Rarity: Epic Classifications: Attacker, Defender

Base concept:

A heavily armored battlefield commander.

Movement:

- Combination of defined short-range orthogonal and diagonal movement.

Ability direction:

- A defensive aura that provides a limited benefit to nearby allied pieces.

Strengths:

- Flexible positioning.
- Durable strategic presence.
- Army support.

Weaknesses:

- Limited long-range movement.
- Relatively slow repositioning.

Visual identity: A gothic black-armored knight with a massive sword and dark metallic plating.

14.11 Dragon

Rarity: Legendary Classifications: Attacker, Mobility, Hybrid

Base concept:

A powerful mythical creature combining unusual movement and offensive potential.

Movement:

- Unique movement pattern to be finalized during detailed piece balancing.

Ability direction:

- Signature ability based on controlled battlefield pressure.

Strengths:

- Distinctive movement.
- High strategic flexibility.
- Powerful combinations.

Weaknesses:

- Strict army composition limits.
- Specialized counterplay.
- Significant opportunity cost.

Visual identity: A detailed miniature dragon with dark scales, glowing eyes, and magical accents.

14.12 Archon

Rarity: Legendary Classifications: Support, Control, Hybrid

Base concept:

An ancient magical commander that influences the surrounding army.

Movement:

- Unique limited-range movement.

Ability direction:

- Signature army-support ability that modifies selected allied interactions.

Strengths:

- Army-wide strategic potential.
- Powerful synergy.
- Unique composition opportunities.

Weaknesses:

- Requires deliberate positioning.
- Limited availability.
- Strict ability restrictions.

Visual identity: A regal ancient guardian with elaborate armor, a crown-like silhouette, and radiant magical details.

---

## 15. Visual and Animation Requirements

Every piece must have a recognizable 3D identity.

Model Requirements

- Consistent artistic direction.
- Readable silhouette.
- High-quality materials.
- Appropriate scale.
- Distinctive rarity presentation.
- Clear ownership identification.
- Visual distinction between base and evolved forms.

Animation Requirements

Every piece should support:

- Idle animation.
- Selection animation.
- Movement animation.
- Capture animation.
- Ability activation.
- Evolution transformation.
- Victory or special interaction where appropriate.

Animations should feel deliberate and polished rather than exaggerated.

Visual Communication

A player should be able to understand:

- Which piece is selected.
- Which squares are legal destinations.
- Which enemy pieces are threatened.
- Which abilities are available.
- Which status effects are active.
- Which piece is evolved or upgraded.

Visual effects must never obscure important board information.

## 16. Balance and Testing Requirements

The piece system must be balanced through repeated playtesting rather than rarity labels or theoretical power estimates alone.

Testing must cover:

- Movement legality and edge cases for every piece.
- Interactions between movement, captures, abilities, and king safety.
- Strengths and weaknesses across different board positions.
- Performance in different army compositions.
- Interactions with relics, status effects, and evolutions.
- Whether counterplay is understandable and realistically available.
- Whether a piece becomes mandatory or dominates a strategic role.
- Whether visual and animation cues communicate gameplay state clearly.

Balance principles:

- Evaluate pieces in the context of the full army, not only in isolated duels.
- Test both player-controlled and AI-controlled use.
- Include unusual positions and adversarial edge cases.
- Prefer adjusting structured values and rules over adding one-off exceptions.
- Record major balance changes and the reason for each change.

Exact numerical balance values remain PROVISIONAL until supported by prototype testing.

## 17. Implementation Requirements for Claude

Claude must:

1. Keep piece definitions data-driven and separate from rendering code.
2. Use the shared rules engine defined in Document 01.
3. Define movement, capture behavior, abilities, and restrictions explicitly.
4. Ensure every ability has a clear activation type: passive, triggered, or active.
5. Define action costs, targets, range, duration, cooldowns, and usage limits before implementation.
6. Validate every ability against king safety and the encounter's active rules.
7. Keep rarity, acquisition, army limits, and evolution rules configurable.
8. Avoid implementing placeholder movement or ability behavior as if it were final.
9. Add automated tests for every new piece, ability, and evolution.
10. Keep visual assets separate from gameplay definitions.
11. Never invent missing piece rules, rarity caps, prices, or evolution branches.
12. Report balance concerns and propose options when a design creates dominant strategies or unclear counterplay.

## 18. Open Design Items

| Item | Status |
|---|---|
| Five-rarity structure | FINAL |
| Standard campaign army limit of 16 pieces | FINAL |
| Mandatory King in standard campaign | FINAL |
| Initial roster of 12 original piece concepts | FINAL as concepts; not balance-final |
| Exact rarity-based army quantity limits | NOT DESIGNED |
| Final movement definitions for original pieces | NOT DESIGNED |
| Final ability definitions and values | NOT DESIGNED |
| Dragon and Archon signature mechanics | NOT DESIGNED |
| Exact piece experience and level thresholds | NOT DESIGNED |
| Evolution branches and prerequisites | NOT DESIGNED |
| Relic catalogue and stacking rules | NOT DESIGNED |
| Piece acquisition rates and permanent unlock costs | NOT DESIGNED |
| Special-encounter army-size exceptions | PROVISIONAL |
| Detailed visual models and animation specifications | PROVISIONAL |

Standard campaign army size is capped at 16 pieces. A special encounter may explicitly define a different limit, but no general expansion rule is implied. Such exceptions must be documented in the encounter data and must not silently change the standard campaign cap.

---

Document authority: This document governs piece definitions, rarity, acquisition, army composition, experience, evolution, upgrades, and relics. Chess legality and action resolution belong in Document 01; campaign carryover and rewards belong in Document 03; visual production requirements belong in Document 05.
