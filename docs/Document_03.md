# Chess: Evolution — Campaign & Progression

Document 03 — Campaign & Progression

Version: 0.1 Status: Core structure FINAL; individual rewards, values, and balance PROVISIONAL.

---

## 1. Purpose

This document defines the roguelike campaign, encounter structure, regional progression, lives, rewards, currencies, and permanent unlocks.

The campaign should create meaningful decisions between battles. Players build an army over time, adapt to changing opponents, and decide which risks are worth taking.

## 2. Campaign Structure

The main campaign consists of four regions played in a fixed order.

## 1. The Forsaken Kingdom

## 2. The Ashen Wilds

## 3. The Hollow Depths

## 4. The Obsidian Citadel

Each region is a separate regional run. A complete campaign consists of all four regional runs.

Each regional run contains approximately 8–10 encounters, including its regional boss.

Expected campaign length: Approximately 32–40 encounters.

Players should be able to save their campaign and resume later.

## 3. Regional Structure

Each region contains a branching encounter map.

Players choose which route to take rather than following one fixed sequence. Routes should present meaningful tradeoffs between safety, rewards, and difficulty.

Possible encounter types:

- Battle

- Treasure
- Challenge
- Recovery
- Elite
- Forge
- Regional Boss

The exact map layout and encounter placement are generated for each campaign.

Every region has its own:

- Visual environment and atmosphere.
- Enemy army compositions.
- Regional piece appearances and themes.
- Encounter variations.
- Music and sound identity.
- Boss encounter.
- Difficulty profile.

## 4. The Four Regions

Region I — The Forsaken Kingdom

Theme: Ruined castles, fallen knights, corrupted royalty.

- Introduces the core campaign experience.
- Focuses on recognizable chess strategies.
- Introduces basic special pieces and abilities.
- Establishes the campaign's difficulty baseline.

Regional boss: A corrupted royal opponent.

Region II — The Ashen Wilds

Theme: Dark forests, ancient creatures, nature magic.

- Introduces more unusual movement and battlefield-control mechanics.
- Features enemies built around mobility and coordinated attacks.
- Offers opportunities to acquire nature-themed pieces and relics.

Regional boss: A powerful guardian of the corrupted wilds.

Region III — The Hollow Depths

Theme: Underground temples, forgotten civilizations, shadow magic.

- Introduces more complex tactical encounters.
- Features enemies that manipulate positioning and battlefield conditions.
- Offers rare pieces and more specialized upgrades.

Regional boss: An ancient entity guarding the depths.

Region IV — The Obsidian Citadel

Theme: A fortified dark-fantasy stronghold.

- Contains the most difficult encounters.
- Features advanced enemy combinations and powerful abilities.
- Tests the player's army composition and strategic decisions.
- Culminates in the final campaign boss.

Regional boss: The ultimate opponent of the campaign.

Exact boss identities, abilities, and encounter mechanics remain PROVISIONAL.

## 5. Lives and Defeat System

Each regional run begins with 3 lives.

- Losing a normal battle costs 1 life.
- Winning does not consume a life.
- Recovery encounters may restore 1 life, up to the maximum of 3.
- A draw does not cost a life by default.
- Elite and boss encounters may have special consequences, but these must be clearly explained before the encounter begins.

When a player reaches zero lives, the current regional run ends.

Regional Failure

Failing a region does not erase the entire campaign.

Instead:

- The player restarts the current region.
- Previously completed regions remain completed.
- The player returns to the army and relic state they had when entering the failed region.
- Gold and temporary rewards acquired during the failed attempt are lost.

- Permanent unlocks, Essence, collection progress, and achievements remain.

This creates meaningful consequences without making a long campaign excessively punishing.

## 6. Regional Checkpoints

Defeating a regional boss permanently clears that region for the current campaign.

The player then:

- Unlocks the next region.
- Receives a new regional checkpoint.
- Starts the next regional run with 3 lives.
- Retains their evolved army and campaign relics.
- Begins with the new region's starting Gold allowance, to be balanced later.

If the player fails in the new region, they restart from that region's checkpoint.

The final boss victory completes the campaign.

## 7. Encounter Types

Battle

A standard encounter against an enemy army.

Rewards:

- Choose 1 of 3 presented rewards.
- Possible Gold or Essence rewards.
- Possible piece, relic, or upgrade rewards.

Treasure

A non-combat encounter focused on rewards.

Possible rewards:

- Gold
- Essence
- Pieces
- Relics
- Upgrades
- Other special discoveries

The reward is randomized, with its possible contents determined by the encounter's reward pool.

Challenge

A special objective-based encounter.

Examples of possible challenge formats:

- Win under a particular restriction.
- Defeat an opponent with a limited army.
- Complete a tactical objective.
- Survive a difficult encounter.

Challenges offer rewards appropriate to their difficulty.

Exact challenge formats remain PROVISIONAL.

Recovery

An opportunity to recover from previous encounters.

Possible services:

- Restore one life.
- Remove a negative effect.
- Repair or restore a damaged piece, if that mechanic is introduced.

Recovery encounters have limited availability and cannot exceed the three-life cap.

Elite

A difficult encounter with stronger opponents or more demanding rules.

Rewards:

- Guaranteed rare reward.
- An additional reward choice.
- Potentially greater Gold or Essence rewards.

Forge

A non-standard upgrade encounter.

Players select an available modification for a piece, army, or relic.

The forge should offer meaningful tradeoffs rather than universally beneficial upgrades.

Regional Boss

The final encounter of a region.

Bosses have:

- Distinct armies.
- Signature strategies.
- Unique abilities or encounter mechanics.
- Higher difficulty than standard encounters.
- Guaranteed major rewards upon victory.

Boss mechanics must still obey the shared game rules unless an explicitly documented encounter exception applies.

## 8. Reward System

The campaign uses a hybrid reward system.

| Encounter | Reward structure |
|---|---|
| Battle | Choose 1 of 3 |
| Treasure | Randomized reward |
| Challenge | Objective-based reward |
| Recovery | Restoration or repair |
| Elite | Guaranteed rare reward + choice |
| Forge | Select a modification |
| Boss | Guaranteed major reward |

Reward quality should generally improve as players progress through regions.

Rewards should create interesting decisions, not simply increase numerical strength.

## 9. Currency System

There are two currencies.

Gold — Temporary Currency

Gold is used during a regional run.

Possible uses:

- Purchase pieces.
- Purchase relics.
- Upgrade existing pieces.
- Pay for forge services.
- Access special encounter services.

Gold does not persist after a regional run ends.

The amount of starting Gold and prices are PROVISIONAL.

Essence — Permanent Currency

Essence persists between campaigns.

Possible uses:

- Unlock pieces.
- Expand the permanent collection.
- Unlock additional content.
- Purchase other permanent horizontal progression options.

Essence should primarily unlock choices and possibilities rather than create major permanent power advantages.

## 10. Permanent Progression

Permanent progression uses a primarily horizontal model.

Players can unlock:

- New pieces.
- Additional starting army options.
- New relics and content.
- Achievements and special rewards.
- Additional gameplay possibilities.

Permanent progression should expand strategic variety.

It should not make early campaign content trivial simply because a player has played for longer.

Reward Persistence

| Reward or progress | Persists after regional failure? |
|---|---|
| Essence | Yes |
| Permanent piece unlocks | Yes |
| Collection progress | Yes |
| Achievements | Yes |
| Completed regions | Yes |
| Gold earned during current region | No |
| Temporary upgrades from current region | No |
| Current-region relic changes | No |
| Army and relic state at region entry | Restored |

## 11. Piece Acquisition During Campaign

Players can acquire pieces through:

- Battle rewards.
- Treasure encounters.
- Elite encounters.
- Shops.
- Special discoveries.
- Boss rewards.

Players may replace existing pieces or expand their army when an encounter permits it.

The standard campaign army has a maximum of 16 pieces.

Special encounters may modify this limit.

One King is mandatory in standard campaign encounters.

The detailed piece rarity system, army restrictions, and evolution mechanics are defined in Document 02.

## 12. Army and Relic Carryover

The army is a central part of campaign progression.

During a successful regional run:

- Pieces can gain experience and evolve.
- Players can acquire new pieces.
- Players can obtain relics.
- Army composition can change.

When a region is completed, the resulting army and relic state carry into the next region.

At the start of each region, the game records a checkpoint snapshot.

If the player fails that region, the snapshot is restored. This means the player loses progress made during the failed regional attempt but does not lose the army they brought into it.

This is the central risk-and-reward structure of the campaign.

## 13. Difficulty Progression

Difficulty increases across the four regions.

Difficulty should increase through:

- More sophisticated AI.
- Better enemy army compositions.
- More complex ability combinations.
- More demanding encounter objectives.
- More challenging boss strategies.

Difficulty should not rely solely on giving enemies arbitrary numerical advantages.

Players should be able to understand why an encounter is difficult and what strategic options they have.

## 14. Campaign Randomization

Each campaign should offer variety through:

- Randomized encounter maps.
- Different available routes.
- Variable enemy army compositions.
- Different reward selections.
- Different treasure outcomes.
- Encounter variations.

Randomization must preserve strategic fairness.

It should create different decisions between campaigns without making victory depend primarily on luck.

The four-region order remains fixed at launch. Alternative region orders may be considered for future expansion.

## 15. Save System

The game should save campaign progress.

Saved information should include:

- Current region.
- Completed regions.
- Current encounter-map position.
- Remaining lives.
- Current army.
- Piece experience and evolutions.
- Relics.
- Gold.
- Relevant encounter state.

Permanent collection progress and Essence should be stored separately from temporary campaign state.

Players should be able to leave and resume a campaign without losing progress.

## 16. Anti-Farming and Reward Integrity

Permanent rewards should not encourage players to repeatedly lose encounters for unlimited progression.

Requirements:

- First-clear rewards may be larger than repeat rewards.
- Repeatable Essence rewards must be balanced.
- Failed regional attempts should not duplicate unique rewards.
- Permanent unlocks must not be granted repeatedly.
- Reward generation must be consistent with the encounter's reward pool.

Exact reward amounts and repeat-reward rules remain PROVISIONAL.

## 17. Implementation Requirements for Claude

Claude must:

1. Build campaign state separately from regional-run state.

2. Implement the four-region progression structure.

3. Implement branching encounter maps.

4. Support all seven encounter categories.

5. Implement the three-life regional system.

6. Save and restore regional checkpoint snapshots.

7. Separate permanent progression from temporary progression.

8. Implement Gold and Essence as distinct currencies.

9. Support army and relic carryover between successfully completed regions.

10. Ensure regional failure restores the correct checkpoint.

11. Support campaign saving and resuming.

12. Make encounter and reward content data-driven.

13. Prevent duplicate permanent rewards.

14. Write automated tests for campaign transitions, failure, rewards, and persistence.

Claude must not invent exact reward amounts, prices, boss abilities, or additional campaign mechanics. Those values must remain configurable until designed.

## 18. Open Design Items

| Item | Status |
|---|---|
| Four-region campaign structure | FINAL |
| 8–10 encounters per region | FINAL |
| Three lives per regional run | FINAL |
| Regional checkpoint system | FINAL |
| Army and relic carryover | FINAL |
| Seven encounter categories | FINAL |
| Two-currency system | FINAL |
| Exact encounter-map generation | PROVISIONAL |
| Exact Gold and Essence rewards | NOT DESIGNED |
| Shop inventory and prices | NOT DESIGNED |
| Exact boss identities and abilities | NOT DESIGNED |
| Challenge encounter catalogue | NOT DESIGNED |
| Recovery service catalogue | PROVISIONAL |
| Repeat-reward balancing | NOT DESIGNED |
| Region-specific enemy rosters | NOT DESIGNED |

---

Document authority: This document governs campaign structure and progression. Piece- specific rules belong in Document 02; chess mechanics and encounter resolution belong in Document 01.
