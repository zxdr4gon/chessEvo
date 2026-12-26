# Chess: Evolution — Development Roadmap & Testing

Development Roadmap & Testing

Document: 08 Version: 0.1 Status: Roadmap approved; timelines and implementation estimates provisional.

---

## 1. Purpose

This document defines the development process for Chess: Evolution.

It establishes:

- Development phases.
- Feature priorities.
- Milestones and acceptance criteria.
- Testing requirements.
- Claude's implementation workflow.
- User responsibilities.
- Project risks.
- Release preparation.

The goal is to build a high-quality, playable game incrementally.

The project must prioritize a functional and polished foundation before expanding into its full feature set.

## 2. Development Philosophy

Chess: Evolution is an ambitious project. Development must be structured to avoid scope creep and unnecessary rewrites.

Core principles:

1. Build working systems before expanding them.

2. Prioritize gameplay over content quantity.

3. Establish the rules engine before complex abilities.

4. Validate the 3D visual direction early.

5. Test every major system.

6. Keep all approved design documents synchronized.

7. Do not implement future features prematurely.

8. Prefer small, reviewable development milestones.

9. Never sacrifice core quality just to move faster.

A smaller polished game is preferable to a large unfinished one.

## 3. Development Phases

Phase 0 — Project Foundation

Goal: Establish the repository and technical foundation.

Tasks:

- Create GitHub repository.
- Set up React and TypeScript.
- Configure Babylon.js.
- Establish project structure.
- Configure linting and formatting.
- Set up automated testing.
- Create a basic application shell.
- Establish local development workflow.
- Validate browser deployment.

Acceptance criteria:

- Application runs locally.
- Application can be deployed to a preview environment.
- Babylon.js renders a basic 3D scene.
- Automated tests run successfully.
- Repository structure follows Document 07.

Do not build campaign systems or advanced pieces yet.

Phase 1 — Traditional Chess Prototype

<badge color="success">Highest priority</badge>

Goal: Create a complete, playable traditional chess experience in 3D.

Tasks:

- Build the 8×8 board.
- Implement standard chess pieces.
- Implement movement and captures.

- Implement check and checkmate.
- Implement castling.
- Implement en passant.
- Implement promotion.
- Implement draw conditions.
- Add player interaction.
- Add piece selection.
- Add legal move indicators.
- Add camera controls.
- Add basic animations.
- Add a basic AI opponent.
- Add victory and defeat screens.

Visual target:

The board should already look like a deliberate dark-fantasy game, not a temporary developer prototype.

Use a limited number of polished models rather than many low-quality placeholder assets.

Acceptance criteria:

- Complete standard chess games can be played.
- All standard rules work correctly.
- AI plays legal moves.
- The board and pieces render reliably.
- Players can comfortably select and move pieces.
- Check, checkmate, and draws are handled correctly.
- The game works in supported desktop browsers.
- The interface is understandable without developer tools.

Phase 2 — Custom Piece and Ability Engine

Goal: Introduce the systems that make Chess: Evolution different from ordinary chess.

Tasks:

- Implement data-driven piece definitions.
- Implement custom movement.
- Implement passive abilities.
- Implement triggered abilities.
- Implement active abilities.
- Implement ability targeting.
- Implement action-cost handling.

- Implement status effects.
- Implement effect resolution.
- Implement piece inspection.
- Implement ability descriptions.
- Add the first original pieces.
- Integrate custom piece behavior into AI.

Start with a small selection of original pieces.

Do not implement all twelve concepts simultaneously.

Acceptance criteria:

- Custom movement works through the shared rules engine.
- Abilities resolve according to defined rules.
- Invalid actions are rejected.
- Ability interactions are tested.
- AI understands the implemented pieces.
- Adding a new piece does not require rewriting unrelated systems.

Phase 3 — Core Campaign Systems

Goal: Transform the chess prototype into a roguelike experience.

Tasks:

- Implement campaign state.
- Implement regional progression.
- Implement branching encounter maps.
- Implement encounter types.
- Implement the three-life regional system.
- Implement Gold and Essence.
- Implement reward choices.
- Implement recovery encounters.
- Implement shops and forging.
- Implement army replacement.
- Implement piece experience.
- Implement evolution.
- Implement relics.
- Implement local saving and resuming.

Acceptance criteria:

- A player can start a campaign.

- A player can navigate encounter routes.
- Encounter outcomes affect campaign state correctly.
- Lives and regional failure behave as defined.
- Permanent and temporary progression are separated.
- Regional checkpoints work.
- Campaigns can be saved and resumed without losing progress.

Phase 4 — World and Content Production

Goal: Build the four campaign regions into a cohesive game world.

Tasks:

- Develop the Forsaken Kingdom.
- Develop the Ashen Wilds.
- Develop the Hollow Depths.
- Develop the Obsidian Citadel.
- Create regional board environments.
- Create regional opponents.
- Create boss encounters.
- Expand the original piece roster.
- Create piece models and animations.
- Add relics and rewards.
- Add regional audio.
- Add visual effects.

Quality matters more than quantity.

Every region should feel visually and strategically distinct.

Acceptance criteria:

- All four regions are playable.
- Each region has its own visual identity.
- Regional opponents have distinct strategies.
- Bosses have recognizable mechanics.
- Piece models are visually consistent.
- Environmental effects do not obstruct gameplay.
- Regional progression works from beginning to end.

Phase 5 — Progression and UX Polish

Goal: Make the overall experience feel complete.

Tasks:

- Complete the collection interface.
- Complete the Army Builder.
- Complete piece detail pages.
- Complete evolution interfaces.
- Complete the Codex.
- Refine campaign navigation.
- Refine reward screens.
- Improve onboarding.
- Add settings.
- Improve accessibility.
- Improve mobile and tablet layouts.
- Add match history and statistics.

Acceptance criteria:

- New players can understand the game.
- Progression information is clear.
- Players can inspect all relevant piece information.
- Important decisions are explained.
- The interface is consistent.
- Supported devices have usable layouts.

Phase 6 — Sandbox and Custom Chess

Goal: Allow players to experiment beyond the standard campaign.

Tasks:

- Build sandbox board setup.
- Support configurable armies.
- Support custom starting positions.
- Support custom board configurations.
- Support configurable rules.
- Support custom encounters where practical.
- Add configuration validation.

Acceptance criteria:

- Players can create and start valid custom positions.
- Invalid configurations are rejected clearly.
- Custom games use the shared rules engine.
- Sandbox experimentation does not corrupt campaign progression.

Phase 7 — Multiplayer

Goal: Introduce local and online multiplayer.

Tasks:

- Implement local pass-and-play.
- Design online match architecture.
- Implement authoritative match validation.
- Implement private friend matches.
- Implement player invitations.
- Implement reconnection handling.
- Implement match history.
- Add unranked matchmaking.
- Consider ranked matchmaking after stability.

Acceptance criteria:

- Multiplayer actions are validated authoritatively.
- Players remain synchronized.
- Reconnection works reliably.
- Invalid actions are rejected.
- Match results are recorded correctly.
- Multiplayer does not compromise single-player functionality.

Phase 8 — Optimization and Release

Goal: Prepare the game for public release.

Tasks:

- Performance optimization.
- Browser compatibility testing.
- Mobile testing.
- Security review.
- Save-data validation.
- Accessibility review.
- UI polish.
- Bug fixing.
- Audio balancing.
- Asset optimization.
- Deployment preparation.
- Final regression testing.

Acceptance criteria:

- No known critical gameplay bugs.
- No major save-data corruption issues.
- Performance is acceptable on supported devices.
- Core campaign is completable.
- All release-critical features pass testing.
- Production deployment is stable.

## 4. Milestone Strategy

Development should be divided into small milestones rather than asking Claude to build an entire phase in one prompt.

Each milestone must have:

1. A clear objective.

2. A limited scope.

3. Defined files and systems affected.

4. Acceptance criteria.

5. Automated tests.

6. A working preview.

7. A summary of changes.

8. Known issues and remaining work.

Do not move to the next major milestone until the current one is reviewed.

## 5. Testing Strategy

Testing is essential because Chess: Evolution introduces mechanics that interact with one another.

5.1 Unit Testing

Test individual systems independently.

Examples:

- Piece movement.
- Legal move generation.
- Ability activation.
- Status effects.
- Turn transitions.

- Reward calculations.
- Currency changes.
- Evolution rules.

5.2 Integration Testing

Test interactions between systems.

Examples:

- Movement combined with triggered abilities.
- Captures combined with status effects.
- Piece evolution changing movement.
- Ability effects interacting with check.
- Campaign defeat affecting lives.
- Regional completion carrying progression forward.
- Save and resume restoring the correct state.

5.3 End-to-End Testing

Test complete player journeys.

Examples:

- Launching the game.
- Starting a new campaign.
- Completing an encounter.
- Choosing rewards.
- Losing a life.
- Reaching zero lives.
- Restarting a region.
- Completing a region.
- Resuming a saved campaign.

5.4 Chess Rules Verification

The rules engine requires particularly rigorous testing.

Use:

- Known chess positions.
- Standard rule test cases.
- Perft-style move-generation tests.
- Check and checkmate scenarios.

- Draw-condition scenarios.
- Regression tests for previously fixed bugs.

Custom pieces and abilities must have their own test suites.

5.5 AI Testing

Follow Document 04.

Test:

- Legal actions.
- Tactical awareness.
- Difficulty consistency.
- Personality differences.
- Custom ability evaluation.
- Calculation time.
- Performance on lower-powered devices.

5.6 Visual Testing

Visual quality must be reviewed directly.

Check:

- Model quality.
- Material quality.
- Lighting.
- Shadows.
- Animation smoothness.
- Camera behavior.
- Board readability.
- Visual effects.
- UI consistency.
- Performance.

Automated tests cannot determine whether the game actually looks good.

Human visual review is required.

5.7 Browser and Device Testing

Test supported browsers and representative hardware.

Initial priorities:

- Chrome desktop.
- Edge desktop.
- Firefox desktop.
- Safari desktop where available.
- Android browser.
- iOS browser.
- Tablet layouts.

Exact compatibility targets should be finalized before public release.

## 6. Claude Development Workflow

Claude is expected to perform most implementation work.

However, Claude must follow a controlled workflow.

Step 1 — Read Documentation

Before beginning work, Claude must read:

- Master GDD.
- Gameplay and Chess Rules.
- Pieces and Evolution.
- Campaign and Progression.
- AI and Difficulty.
- Art and Audio Bible.
- UX and Game Modes.
- Technical Architecture.
- Development Roadmap and Testing.

These documents define the project.

Step 2 — Inspect Existing Work

Before modifying files, Claude must inspect the repository.

It must not assume the repository is empty or overwrite existing work unnecessarily.

Step 3 — Plan the Milestone

Claude should explain:

- What it intends to build.
- Which files it expects to modify.
- What functionality will be added.
- How it will test the work.

Step 4 — Implement

Claude should work in manageable units.

Avoid unrelated refactoring and unnecessary rewrites.

Step 5 — Test

Claude must run relevant tests and report failures.

It must not claim something works merely because the code was written.

Step 6 — Preview

Provide a working browser preview whenever practical.

For visual changes, provide screenshots or a video preview.

Step 7 — Report

Every milestone report must include:

- Completed work.
- Files changed.
- Tests performed.
- Test results.
- Known issues.
- Remaining work.
- Any decisions requiring approval.

Step 8 — Commit

Use meaningful Git commits.

Keep experimental changes separate from stable work.

## 7. User Responsibilities

The user acts as the product owner and creative director.

Responsibilities include:

- Approving major design decisions.
- Reviewing gameplay.
- Testing controls.
- Evaluating difficulty.
- Reviewing visual quality.
- Giving feedback on animations and models.
- Deciding whether features meet expectations.
- Approving major technical changes.

Claude is responsible for implementation, debugging, and technical execution.

The user should not need to manually write large amounts of code.

Expected User Involvement

A rough planning estimate is 3–6 hours per week during active development, depending on the milestone.

This includes:

- Testing builds.
- Reviewing visuals.
- Providing feedback.
- Making design decisions.

Some weeks may require less, while major testing and review periods may require more.

## 8. Risk Register

| Risk | Impact | Mitigation |
|---|---|---|
| Low-quality 3D assets | High | Establish art direction and review models early |
| Incorrect chess rules | Critical | Extensive automated rules testing |
| Complex ability interactions | High | Centralized resolution system and integration tests |
| Weak AI | High | Incremental AI testing and evaluation |
| Mobile performance | High | Test early and provide graphics settings |
| Scope creep | High | Follow milestones and defer future modes |
| Multiplayer complexity | High | Implement only after single-player stability |
| Backend costs | Medium | Start locally and use free tiers where practical |
| Save corruption | Critical | Versioned saves and recovery testing |
| Inconsistent visual design | High | Follow the Art & Audio Bible |

## 9. Scope Control

The project has a large long-term vision.

Not every feature should be developed simultaneously.

Priority order:

1. Functional traditional chess.

2. High-quality 3D presentation.

3. Custom piece and ability engine.

4. Core roguelike campaign.

5. Original content and regions.

6. Progression and polish.

7. Sandbox and custom chess.

8. Multiplayer.

Future features must not destabilize completed core systems.

If a feature becomes significantly more difficult than expected, Claude should report the issue and propose alternatives rather than silently reducing quality.

## 10. Definition of Done

A feature is not complete merely because it appears in the interface.

A feature is complete when:

- Its behavior matches the relevant design document.
- Its edge cases have been considered.
- Relevant automated tests pass.
- It works in the actual browser build.
- It does not break existing functionality.
- Its UI and visual presentation are acceptable.
- Known limitations are documented.

## 11. Release Strategy

The game should be released incrementally.

Internal Prototype

A functional 3D chess experience used for testing.

Playable Alpha

Custom pieces, abilities, and the first campaign systems.

Closed Beta

A complete campaign experience with broader testing and balancing.

Public Release

A polished, stable version with the approved launch features.

The exact launch feature set must be decided based on actual development progress, not arbitrary deadlines.

## 12. Final Development Principle

Chess: Evolution should be built as a real game, not a collection of AI-generated features.

The objective is not to make Claude produce the most code possible.

The objective is to create a cohesive, polished, strategically interesting game with reliable rules, strong visuals, and meaningful progression.

Every development decision should serve that objective.

---

Document authority: This document governs development sequencing, testing, milestone acceptance, and implementation workflow. The other design documents define what must be built.
