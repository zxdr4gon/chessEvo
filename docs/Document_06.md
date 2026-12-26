# Chess: Evolution — UX & Game Modes

UX & Game Modes

Document: 06 Version: 0.1 Status: Design specification Scope: Interface, navigation, player experience, accessibility, and game modes

---

## 1. Purpose

This document defines the player-facing experience of Chess: Evolution.

The interface should make a complex strategy game feel intuitive, polished, and immersive. Players should spend their time making strategic decisions, not navigating confusing menus.

The game should feel like a premium dark-fantasy strategy experience rather than a standard chess website with a fantasy skin.

## 2. UX Design Principles

## 1. Clarity first: Players must understand legal moves, abilities, effects, and consequences.

## 2. Atmosphere without clutter: The interface should reinforce the dark-fantasy setting without
obstructing gameplay.

## 3. Fast navigation: Common actions should require minimal clicks.

## 4. Player control: Players can inspect pieces, understand abilities, and review important
information.

## 5. Consistency: Similar actions should behave consistently across menus and encounters.

## 6. Responsive design: The game must work on desktop, tablet, and mobile.

## 7. Information on demand: Advanced details should be available without overwhelming new
players.

## 3. Main Navigation

The main menu should contain:

- Continue: Resume the latest active campaign.
- New Campaign: Start a new campaign.
- Play: Access available game modes.
- Collection: Browse unlocked pieces and their information.
- Army Builder: Configure eligible armies and loadouts.
- Codex: Read about pieces, abilities, regions, and discovered lore.

- Settings: Configure graphics, audio, controls, and accessibility.
- Profile: View progression, achievements, and statistics.

Unavailable features should be visibly marked as locked or coming later, rather than appearing broken.

## 4. Campaign Experience

4.1 Campaign Dashboard

The campaign dashboard displays:

- Current region and progression.
- Current lives.
- Current army.
- Gold and Essence.
- Active relics and temporary upgrades.
- Campaign progress.
- Continue campaign option.

Players should be able to quickly understand their current situation.

4.2 Regional Map

Each region has its own visual identity and branching encounter map.

The map displays:

- Available encounters.
- Completed encounters.
- Locked encounters.
- Encounter categories.
- Regional boss.
- Current position.

Players choose their next available route.

Encounter nodes should have distinct visual designs so players can identify their category without opening every node.

4.3 Encounter Preview

Before entering an encounter, display:

- Encounter type.
- Opponent or encounter description.
- Known special rules.
- Potential rewards, when known.
- Any unusual risks or conditions.

Important consequences must be disclosed before the player commits.

4.4 Post-Encounter Screen

After an encounter, display:

- Victory, defeat, or draw.
- Lives remaining.
- Rewards earned or penalties incurred.
- Pieces affected.
- Experience gained.
- Any new unlocks or evolution opportunities.
- Continue option.

The screen should explain important outcomes rather than simply displaying a victory or defeat message.

## 5. Gameplay Interface

The board is the central visual element.

The interface should prioritize the board while keeping essential information accessible.

5.1 Main Board HUD

Display:

- Current player turn.
- Opponent identity and difficulty information.
- Player King status.
- Opponent King status.
- Current encounter information.
- Lives and relevant run resources.
- Available ability information.
- Turn history.
- Pause and settings controls.

Avoid filling the screen with permanent panels.

5.2 Piece Selection and Inspection

Selecting a piece should display:

- Piece name and rarity.
- Current level and experience.
- Movement pattern.
- Passive abilities.
- Triggered abilities.
- Active abilities.
- Status effects.
- Evolution information, when relevant.

Players should be able to inspect both friendly and opposing pieces.

5.3 Board Feedback

The board must communicate important information visually.

Examples:

- Legal movement squares.
- Capture opportunities.
- Selected piece.
- Current check status.
- Ability targets.
- Area effects.
- Temporary hazards.
- Active status effects.
- Recent moves.

Different information types must have distinguishable visual indicators.

Do not rely on color alone. Use shapes, outlines, icons, animation, and other visual cues.

5.4 Ability Interaction

When an ability is available:

## 1. Display its availability and relevant restrictions.

## 2. Allow the player to inspect its description.

## 3. Show valid targets or affected squares when appropriate.

## 4. Explain the action cost before activation.

## 5. Clearly communicate the result.

The interface must not suggest an ability can be used when its conditions are not satisfied.

5.5 Turn History

Players should be able to inspect previous moves.

The history should identify:

- Piece moved.
- Starting and ending squares.
- Captures.
- Ability activations.
- Significant triggered effects.

A replay or move-by-move review system is desirable, but its full implementation can follow the initial prototype.

## 6. Rewards and Run Management

Different encounter types require appropriate interfaces.

Battle Rewards

Display three reward choices when the encounter uses the standard reward structure.

Treasure

Show the discovered reward and its effects.

Forge

Allow players to inspect eligible upgrades and their consequences before confirming.

Recovery

Clearly show available recovery options and their effects on lives or other run resources.

Shops

Display:

- Item or service description.

- Gold cost.
- Current Gold.
- Purchase restrictions.
- Result of purchasing.

Elite and Boss Rewards

Clearly distinguish guaranteed rewards from optional choices.

All reward screens should explain what changes immediately and what persists beyond the current regional run.

## 7. Collection and Army Management

7.1 Collection

The collection displays all discovered and unlocked pieces.

Players should be able to filter by:

- Rarity.
- Movement category.
- Strategic role.
- Region.
- Unlock status.
- Evolution availability.

Each piece has a detailed inspection page.

7.2 Piece Detail Page

Display:

- 3D model.
- Name and description.
- Rarity.
- Movement rules.
- Abilities.
- Strategic role.
- Evolution paths.
- Unlock requirements.
- Lore, when available.

Players should be able to rotate and inspect 3D models.

7.3 Army Builder

The Army Builder allows players to configure eligible armies for supported modes.

It should display:

- Selected pieces.
- Army size.
- Mandatory King requirement where applicable.
- Army restrictions.
- Piece descriptions.
- Formation and starting positions, where permitted.

Standard campaign rules remain authoritative: 8×8 board, maximum 16 pieces, mandatory King, and standard starting formation unless an encounter explicitly changes them.

7.4 Evolution Interface

When a piece can evolve:

- Display available evolution paths.
- Explain movement changes.
- Explain ability changes.
- Show strategic tradeoffs.
- Preview the resulting piece where possible.
- Require confirmation before applying the evolution.

Evolution choices must not be hidden behind vague descriptions.

## 8. Game Modes

The following modes define the intended long-term experience. They do not all need to be available in the first release.

8.1 Campaign

<badge color="success">Core mode</badge>

The primary game mode.

Players progress through four regions, encounter increasingly difficult opponents, collect and evolve pieces, and eventually challenge the final boss.

Campaign rules follow Document 03.

8.2 Sandbox

<badge>Planned</badge>

A free-play environment for experimenting with pieces, armies, abilities, and board configurations.

Potential features:

- Place pieces freely.
- Configure both armies.
- Select board layouts.
- Test abilities.
- Experiment with combinations.
- Reset or restart positions.

Sandbox should eventually support experimentation without campaign progression requirements.

8.3 Custom Chess

<badge>Planned</badge>

A mode for creating custom chess experiences.

Potential configuration options:

- Board dimensions.
- Piece selection.
- Army composition.
- Starting positions.
- Custom rules.
- Ability restrictions.
- Victory conditions.

The exact boundaries and validation rules for custom configurations remain PROVISIONAL.

8.4 Local Multiplayer

<badge>Future</badge>

Two players share one device and take turns.

The interface should support hiding the previous player's information during handoff when necessary.

8.5 Online Multiplayer

<badge>Future</badge>

Players can eventually challenge friends or other players online.

Planned features:

- Private friend matches.
- Custom matches.
- Standard matches.
- Match invitations.
- Player profiles.
- Match history.
- Ranked and unranked options.

Online multiplayer should be implemented after the core rules engine and single-player experience are stable.

8.6 Challenges

<badge>Future</badge>

Short, focused encounters with specific objectives or unusual conditions.

Examples include tactical puzzles, unusual army matchups, and special encounter scenarios.

Exact challenge formats remain NOT DESIGNED.

## 9. Onboarding and Tutorials

New players should learn the game progressively.

The tutorial should cover:

## 1. Basic chess movement and controls.

## 2. Captures, check, and checkmate.

## 3. Selecting and inspecting pieces.

## 4. Special pieces and their movement.

## 5. Passive, triggered, and active abilities.

## 6. Campaign encounters and rewards.

## 7. Piece experience and evolution.

## 8. Regional lives and progression.

Tutorials should be interactive where possible.

Players should be able to revisit explanations through the Codex.

Advanced mechanics should be introduced when they become relevant, not all at once.

## 10. Settings

Graphics

- Graphics quality presets.
- Resolution and rendering options where supported.
- Shadow quality.
- Effects intensity.
- Animation quality.
- Camera settings.

Audio

- Master volume.
- Music volume.
- Sound effect volume.
- Ambient audio volume.
- Mute options.

Controls

- Mouse and keyboard controls.
- Touch controls.
- Camera controls.
- Remappable controls where practical.

Accessibility

- Text scaling.
- Colorblind-friendly indicators.
- Reduced motion.
- Reduced visual effects.
- Clear visual distinction between gameplay states.
- Keyboard navigation.

- Tooltips and explanations.
- Audio controls.

Accessibility settings should not change the underlying rules or competitive fairness.

## 11. Desktop and Mobile Experience

Desktop is the primary development target.

The interface must also adapt to tablets and mobile devices.

Desktop

- Large board presentation.
- Mouse-based selection and movement.
- Keyboard shortcuts where useful.
- Optional side panels for piece information and turn history.

Tablet

- Touch-friendly board.
- Simplified side panels.
- Controls designed for touch interaction.

Mobile

- Board remains the main focus.
- Information panels should collapse into accessible overlays.
- Touch targets must be large enough.
- Avoid requiring precise hover interactions.
- Camera and board controls must work comfortably on a touchscreen.

The mobile experience must remain usable even if certain advanced visual features are reduced.

## 12. Visual and Interaction Standards

The interface should follow Document 05.

Additional requirements:

- Smooth transitions between screens.
- Clear feedback for selection and confirmation.
- Consistent button and panel styles.

- No excessive popups.
- No unnecessary confirmation screens.
- Important irreversible decisions require confirmation.
- Loading states should communicate progress.
- Errors should explain what happened and what the player can do.
- Preserve player context when navigating between related screens.

The interface should feel like one coherent game, not a collection of unrelated menus.

## 13. MVP and Release Priorities

Initial Prototype

Required:

- Main menu.
- Basic gameplay HUD.
- Piece selection and inspection.
- Legal move and capture indicators.
- Turn history.
- Basic victory and defeat screens.
- Basic settings.

First Playable Campaign

Required:

- Campaign dashboard.
- Regional encounter map.
- Encounter previews.
- Battle rewards.
- Basic treasure, recovery, and forge interfaces.
- Army and piece management.
- Evolution interface.
- Save and resume.

Full Initial Release

Target:

- Complete campaign experience.
- Collection and Codex.
- All intended encounter interfaces.
- Polished responsive interface.

- Full settings and accessibility options.
- At least one additional mode if the campaign is stable.

Later Expansion

- Full sandbox.
- Custom chess.
- Local multiplayer.
- Online multiplayer.
- Challenges.
- Ranked matchmaking.

These priorities are implementation guidance, not permission to remove previously approved core systems.

## 14. UX Acceptance Criteria

The interface is acceptable when:

## 1. A new player can begin a campaign without external instructions.

## 2. Players can identify legal moves and captures.

## 3. Every piece's movement and abilities can be inspected.

## 4. Ability costs and restrictions are clear.

## 5. Players understand their lives, currency, rewards, and progression.

## 6. Important decisions show their consequences before confirmation.

## 7. Players can navigate the campaign without losing context.

## 8. Desktop controls are reliable.

## 9. Touch controls are usable on supported mobile devices.

## 10. Accessibility settings work as described.

## 11. The UI does not obstruct important board information.

## 12. The overall presentation matches the Art & Audio Bible.

## 15. Implementation Requirements for Claude

- Build reusable UI components.
- Keep game state separate from presentation state.
- Use responsive layouts.
- Keep the 3D board integrated cleanly with the surrounding interface.
- Do not hardcode piece abilities or campaign rules into UI components.
- Read piece and ability descriptions from the shared game data.
- Keep navigation and screen transitions consistent.
- Support loading, error, and empty states.
- Test desktop, tablet, and mobile layouts.
- Do not implement future modes prematurely.

- Do not invent custom-mode rules or multiplayer mechanics.
- Follow the development roadmap and prioritize the playable campaign.

## 16. Open Design Items

Item| Status Final screen layouts and wireframes| PROVISIONAL Final menu artwork and animations| PROVISIONAL Detailed mobile interaction design| PROVISIONAL Custom Chess configuration limits| NOT DESIGNED Sandbox feature boundaries| PROVISIONAL Multiplayer interface details| NOT DESIGNED Ranked matchmaking rules| NOT DESIGNED Challenge mode structure| NOT DESIGNED Final control mappings| PROVISIONAL

---

Document 06 complete.

Design authority: This document defines the intended player experience. Gameplay rules remain governed by Document 01, campaign systems by Document 03, and visual direction by Document 05.
