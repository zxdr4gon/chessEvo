# Chess: Evolution — Technical Architecture

Technical Architecture

Document: 07 Version: 0.1 Status: Architecture direction approved; implementation details subject to prototype validation.

---

## 1. Purpose

This document defines the technical architecture for Chess: Evolution.

It establishes:

- The technology stack.
- Application structure.
- 3D rendering architecture.
- Chess rules engine.
- AI integration.
- Data and save systems.
- Backend and hosting.
- Asset production pipeline.
- Security and performance requirements.
- Development and deployment practices.

The objective is to create a maintainable browser-based game that can grow from a small playable prototype into a complete 3D strategy game.

## 2. Architecture Principles

The project must follow these principles:

## 1. Modularity: Major systems should operate independently.

## 2. Single source of truth: Game rules and state must not be duplicated across systems.

## 3. Data-driven design: Pieces, abilities, encounters, and regions should be defined through
structured data wherever practical.

## 4. Performance: Rendering and AI calculations must not unnecessarily block one another.

## 5. Scalability: The architecture must support future features without requiring a complete rewrite.

## 6. Security: Clients must not be trusted with authoritative multiplayer decisions.

## 7. Simplicity: Do not introduce infrastructure before the game needs it.

## 8. Testability: Core systems must be testable independently of the 3D interface.

## 3. Recommended Technology Stack

The following is the recommended starting stack.

Component| Technology| Status Frontend| React + TypeScript| Recommended 3D engine| Babylon.js| PROVISIONAL Styling| CSS / modern component styling| Recommended Chess rules engine| Custom TypeScript| Required AI| Custom TypeScript AI| Required 3D modeling| Blender| Recommended 3D asset format| GLB / glTF| Recommended Database| Supabase / PostgreSQL| Planned Authentication| Supabase Auth| Planned Hosting| Vercel| Recommended Version control| GitHub| Required Background calculations| Web Workers| Recommended

3.1 Why Babylon.js?

Babylon.js is the recommended 3D engine because it is designed for browser-based 3D applications.

It provides:

- 3D scene management.
- Lighting and shadows.
- Materials and textures.
- Camera systems.
- Animation support.
- Particle effects.
- Asset loading.
- WebGL and WebGPU rendering support.

It should allow the game to achieve a detailed 3D presentation without requiring a downloadable game client.

Important: Babylon.js is the default choice, not an irreversible commitment. The first prototype must validate rendering quality, performance, and development complexity before the engine is locked in.

Three.js is the main alternative if the prototype reveals a better fit.

## 4. High-Level System Architecture

The application should be separated into distinct systems.

CHESS: EVOLUTION │ ├── Frontend Application │ ├── Main Menu │ ├── Campaign Interface │ ├── Collection │ ├── Army Builder │ ├── Settings │ └── Game HUD │ ├── 3D Presentation │ ├── Babylon.js Scene │ ├── Board Renderer │ ├── Piece Renderer │ ├── Camera │ ├── Lighting │ ├── Animations │ └── Visual Effects │ ├── Core Game Systems │ ├── Chess Rules Engine │ ├── Piece System │ ├── Ability System │ ├── Status Effects │ ├── Turn Manager │ └── Victory Conditions │ ├── Campaign Systems │ ├── Encounter Manager │ ├── Regional Map │ ├── Rewards │ ├── Economy │ ├── Progression │ └── Save Manager │ ├── AI System │ ├── Legal Action Generation │ ├── Position Evaluation │ ├── Tactical Search │ ├── Strategic Planning │ └── Personality System

│ └── Backend (when required) ├── Authentication ├── Cloud Saves ├── Player Data ├── Multiplayer └── Match Records

Each system should communicate through clearly defined interfaces rather than directly modifying unrelated systems.

## 5. Frontend Architecture

React and TypeScript will manage the application interface.

React responsibilities:

- Navigation.
- Menus and screens.
- Campaign interface.
- Collection and army management.
- Settings.
- Player-facing information.
- Interface state.

Babylon.js responsibilities:

- 3D board.
- 3D pieces.
- Camera and lighting.
- Animations.
- Visual effects.
- Board interactions.

React and Babylon.js should communicate through a controlled integration layer.

The 3D engine should not become responsible for campaign progression or chess legality.

5.1 State Separation

Maintain separate categories of state:

Game state

- Board positions.
- Active player.
- Piece conditions.
- Ability usage.
- Turn information.
- Encounter rules.

Campaign state

- Region.
- Lives.
- Gold and Essence.
- Encounter progress.
- Permanent unlocks.
- Relics and upgrades.

Interface state

- Selected piece.
- Open menu.
- Current screen.
- Camera preferences.
- Displayed tooltips.

This separation prevents visual interface changes from accidentally changing actual game rules.

## 6. Chess Rules Engine

<badge color="success">Critical system</badge>

The rules engine is the foundation of the entire game.

It must be independent of Babylon.js and React.

It is responsible for:

- Board representation.
- Piece positions.
- Legal movement.
- Captures.
- Check and checkmate.
- Castling.
- En passant.
- Promotion.

- Custom movement.
- Abilities.
- Status effects.
- Turn resolution.
- Draw conditions.
- Victory and defeat.

6.1 Central Authority

Every move or ability activation must pass through the rules engine.

The frontend may display possible moves, but it cannot decide whether a move is legal.

The AI may suggest actions, but it cannot execute them without validation.

The rendering engine may animate an action, but it cannot change the underlying game state.

6.2 Action-Based Architecture

Represent player actions as structured game actions.

Examples:

- Move a piece.
- Capture a piece.
- Activate an ability.
- Promote a piece.
- Trigger an encounter-specific action.

The rules engine validates and resolves these actions.

This architecture will make it easier to support:

- Custom pieces.
- Abilities.
- Replays.
- AI decisions.
- Multiplayer synchronization.
- Automated tests.

6.3 Event System

Important game events should be represented explicitly.

Examples:

- Piece moved.
- Piece captured.
- Turn started.
- Turn ended.
- Ability activated.
- Piece evolved.
- Status effect applied.
- King placed in check.
- Encounter completed.

Other systems can respond to these events without directly controlling the rules engine.

For example, a triggered ability can listen for a capture event and request resolution through the rules system.

6.4 Deterministic Resolution

Given the same initial state, action, and configuration, the engine should produce the same result.

Random events must use controlled random generation with recorded seeds where practical.

This is important for:

- Replays.
- Save recovery.
- Debugging.
- AI analysis.
- Multiplayer consistency.

## 7. Piece and Ability Data Architecture

Pieces should be data-driven.

A piece definition should describe:

- Unique identifier.
- Name.
- Rarity.
- Movement rules.
- Capture rules.
- Abilities.

- Evolution paths.
- Visual asset reference.
- Strategic metadata.

Ability definitions should include:

- Activation type.
- Activation conditions.
- Target restrictions.
- Range.
- Action cost.
- Duration.
- Cooldown or usage limit.
- Resolution behavior.

The rules engine interprets these definitions.

7.1 Adding New Pieces

Adding a new piece should generally involve:

## 1. Creating its structured definition.

## 2. Defining its movement and abilities.

## 3. Connecting its visual assets.

## 4. Adding automated tests.

## 5. Testing AI behavior.

## 6. Balancing it through configuration.

Adding ordinary new content should not require rewriting the frontend, renderer, or entire AI system.

7.2 Validation

All piece and ability definitions must be validated.

Invalid definitions should be detected during development rather than silently causing problems during gameplay.

## 8. 3D Rendering Architecture

Babylon.js will handle the game's 3D presentation.

8.1 Scene Structure

The main gameplay scene should contain:

- Board.
- Board tiles.
- Pieces.
- Environment.
- Lighting.
- Camera.
- Visual effects.
- Interaction surfaces.

The board and pieces should be reusable components.

8.2 Board Rendering

The board should support:

- Standard 8×8 layouts.
- Custom layouts in future modes.
- Selected-square highlighting.
- Legal move indicators.
- Capture indicators.
- Ability targeting.
- Check indicators.
- Special encounter effects.

Board visuals must remain readable even when environmental effects are active.

8.3 Piece Rendering

Each piece should have:

- A 3D model.
- Materials and textures.
- Animation definitions.
- Visual effects where appropriate.
- A consistent scale and orientation.

The renderer should load models independently from the rules engine.

8.4 Camera

Implement the hybrid camera direction from Document 05:

- Elevated three-quarter gameplay view.
- Controlled rotation.
- Zoom.
- Piece inspection.
- Cinematic transitions.
- Optional alternate viewing angles.

Camera movement must not interfere with selecting or moving pieces.

8.5 Asset Loading

Use GLB/glTF as the standard model format.

The application should support:

- Asset caching.
- Lazy loading where appropriate.
- Loading indicators.
- Reuse of shared materials.
- Efficient texture handling.
- Fallback behavior when an asset fails to load.

Do not load every regional asset at the start of the game.

## 9. AI Architecture

The AI should be independent of the rendering layer.

It receives a game-state representation and requests legal actions from the rules engine.

It evaluates those actions and returns a proposed action.

The rules engine validates the final action before execution.

The AI architecture must follow Document 04.

9.1 Background Processing

AI calculations should run in Web Workers where practical.

This prevents expensive calculations from freezing:

- Board animations.
- Camera controls.

- Interface interactions.
- Player input.

9.2 Shared Rules

The AI must use the same piece definitions, ability definitions, and game rules as the player.

There must not be a separate simplified rules implementation for AI.

## 10. Backend and Database

A backend is not required for the first local prototype.

However, the architecture should allow one to be added without rewriting the game.

10.1 Recommended Backend: Supabase

Supabase is the recommended backend service.

Potential uses:

- Player accounts.
- Cloud save data.
- Player collections.
- Permanent progression.
- Match records.
- Multiplayer-related data.
- Database storage.

PostgreSQL provides structured data storage.

Supabase Auth can handle authentication.

Supabase Storage can store appropriate user-generated or game-related files.

Realtime functionality may be useful for future multiplayer features.

10.2 Data Categories

The database should eventually distinguish:

Player data

- Account information.

- Settings.
- Statistics.

Permanent progression

- Unlocked pieces.
- Achievements.
- Essence balance.
- Collection data.

Campaign saves

- Current region.
- Encounter progress.
- Lives.
- Current army.
- Temporary upgrades.
- Campaign state.

Match data

- Match participants.
- Initial configuration.
- Action history.
- Match result.

The exact database schema remains PROVISIONAL until the relevant systems are implemented.

10.3 Local and Cloud Saves

The initial prototype should support local saving.

Cloud saves can be introduced when accounts and backend infrastructure become necessary.

Save data should:

- Include a version number.
- Be validated when loaded.
- Support migration between compatible versions.
- Handle corrupted or incomplete data safely.
- Avoid relying on the current visual scene as the source of truth.

## 11. Multiplayer Architecture

Online multiplayer is a future feature.

It must not compromise the single-player architecture.

11.1 Server Authority

For online matches, the server must validate:

- Player actions.
- Move legality.
- Ability usage.
- Turn order.
- Match results.

The client should send proposed actions, not authoritative board changes.

The server maintains or verifies the authoritative match state.

11.2 Synchronization

Multiplayer will require:

- Match creation.
- Player connections.
- Turn synchronization.
- Action validation.
- Reconnection handling.
- Timeout handling.
- Match completion records.

The exact networking protocol and service remain NOT DESIGNED.

11.3 Fairness

Players must not be able to:

- Submit illegal actions.
- Modify authoritative game state.
- Claim unauthorized rewards.
- Manipulate match results through client-side changes.

## 12. Hosting and Deployment

12.1 Hosting: Vercel

Vercel is the recommended starting platform for hosting the browser application.

It provides:

- Web application deployment.
- GitHub integration.
- Preview deployments.
- Production deployments.
- Environment configuration.

Backend services may be hosted separately through Supabase or another suitable provider.

12.2 Environments

Maintain separate environments:

- Local: Development on the developer's machine.
- Preview: Testing new changes.
- Production: Public game deployment.

Never use production player data for casual development testing.

12.3 Deployment Workflow

Recommended workflow:

## 1. Changes are committed to GitHub.

## 2. Automated checks run.

## 3. A preview build is generated.

## 4. The developer reviews the preview.

## 5. Approved changes are merged.

## 6. Production deployment occurs.

Production deployments should not happen automatically for unreviewed experimental work.

## 13. Security and Privacy

Security requirements:

- Never expose private API keys in frontend code.
- Use environment variables for secrets.
- Validate important operations on the server.

- Restrict database access through appropriate policies.
- Validate uploaded files.
- Protect authentication and save operations.
- Avoid collecting unnecessary personal information.
- Do not store sensitive information without a clear requirement.
- Keep dependencies updated.

Single-player game data should not require unnecessary account information.

## 14. Performance Requirements

The game must target smooth browser performance.

Priority areas:

- Rendering performance.
- 3D model complexity.
- Texture memory.
- Shadow and lighting costs.
- Animation efficiency.
- AI calculation time.
- Initial loading time.
- Memory management.

14.1 Quality Presets

The game should eventually offer graphics presets:

- Low.
- Medium.
- High.
- Ultra.

The presets should adjust rendering costs without changing gameplay.

14.2 Device Support

Desktop is the initial target.

Tablet and mobile browser support should be considered from the beginning.

Lower-powered devices should be able to reduce visual quality while retaining functional gameplay.

Exact frame-rate and memory budgets remain NOT DESIGNED and must be established through prototype testing.

## 15. Testing Architecture

Each major system must be testable independently.

Rules Engine

- Unit tests for movement.
- Capture tests.
- Check and checkmate tests.
- Special chess-rule tests.
- Ability interaction tests.
- Turn-resolution tests.

AI

- Legal action validation.
- Tactical scenarios.
- Difficulty comparisons.
- Personality behavior.
- Performance tests.

Rendering

- Model loading.
- Camera interaction.
- Animation playback.
- Board highlighting.
- Responsive rendering.

Campaign

- Save and resume.
- Lives and regional resets.
- Reward distribution.
- Permanent progression.
- Regional transitions.

Application

- Navigation.
- Input handling.

- Responsive layouts.
- Error handling.
- Browser compatibility.

## 16. Recommended Project Structure

Claude should begin with a clean, modular repository.

chess-evolution/ │ ├── public/ │ ├── assets/ │ │ ├── models/ │ │ ├── textures/ │ │ ├── audio/ │ │ └── environments/ │ │ │ └── icons/ │ ├── src/ │ ├── app/ │ │ ├── navigation/ │ │ └── screens/ │ │ │ ├── components/ │ │ ├── ui/ │ │ ├── board/ │ │ └── game-hud/ │ │ │ ├── engine/ │ │ ├── board/ │ │ ├── pieces/ │ │ ├── movement/ │ │ ├── abilities/ │ │ ├── effects/ │ │ ├── turns/ │ │ └── validation/ │ │ │ ├── rendering/ │ │ ├── scene/ │ │ ├── camera/ │ │ ├── models/ │ │ ├── animation/ │ │ └── effects/

│ │ │ ├── ai/ │ │ ├── evaluation/ │ │ ├── search/ │ │ ├── personalities/ │ │ └── workers/ │ │ │ ├── campaign/ │ │ ├── regions/ │ │ ├── encounters/ │ │ ├── rewards/ │ │ └── progression/ │ │ │ ├── data/ │ │ ├── pieces/ │ │ ├── abilities/ │ │ ├── encounters/ │ │ └── regions/ │ │ │ ├── services/ │ │ ├── saves/ │ │ └── backend/ │ │ │ └── workers/ │ ├── tests/ │ ├── unit/ │ ├── integration/ │ └── e2e/ │ ├── docs/ │ ├── package.json ├── tsconfig.json └── README.md

This is a proposed structure, not a requirement to create every directory immediately.

Claude should only add modules when they are needed.

## 17. Development Infrastructure and Services

Required from the beginning

- GitHub repository.
- Node.js development environment.
- TypeScript.
- React.
- Babylon.js.
- Automated testing framework.
- Local development and preview builds.

Needed as development progresses

- Blender for 3D asset production.
- Vercel for hosting.
- Supabase for accounts and cloud persistence.
- Asset storage and optimization workflow.

Needed for future multiplayer

- Server-authoritative match processing.
- Networking and synchronization.
- Matchmaking or private match services.
- Additional monitoring and abuse prevention.

Do not purchase or subscribe to every service at the beginning. Start with free or low-cost tiers where practical, and upgrade only when actual usage requires it.

## 18. Architecture Acceptance Criteria

The architecture is acceptable when:

## 1. The game can run in a browser.

## 2. The 3D scene is independent of the rules engine.

## 3. Chess legality is controlled by one shared rules engine.

## 4. AI actions pass through normal validation.

## 5. Piece and ability definitions are data-driven.

## 6. Game state is separated from interface state.

## 7. Local saving works reliably.

## 8. The application can be deployed through a repeatable workflow.

## 9. The architecture can accommodate a backend later.

## 10. Multiplayer can eventually use authoritative server validation.

## 11. Core systems can be tested independently.

## 12. The project remains understandable and maintainable.

## 19. Implementation Requirements for Claude

Claude must:

- Follow the approved architecture.
- Validate Babylon.js through an early 3D prototype.
- Keep the rules engine independent of rendering.
- Use TypeScript throughout the core game systems.
- Avoid unnecessary dependencies.
- Avoid premature backend and multiplayer implementation.
- Build automated tests alongside core functionality.
- Use structured data for pieces and abilities.
- Keep the repository modular.
- Document important architectural decisions.
- Avoid large destructive rewrites.
- Commit changes in manageable milestones.
- Report technical limitations before changing major architectural decisions.

If the recommended technology proves unsuitable, Claude must explain the problem and propose alternatives before replacing it.

---

## 20. Open Design Items

| Item | Status |
|---|---|
| React + TypeScript frontend | RECOMMENDED |
| Babylon.js rendering engine | PROVISIONAL |
| Custom TypeScript rules engine | FINAL |
| Shared rules engine for AI | FINAL |
| Data-driven piece and ability definitions | FINAL |
| Blender and GLB/glTF asset pipeline | RECOMMENDED |
| Supabase backend | PROVISIONAL |
| Vercel hosting | RECOMMENDED |
| GitHub version control | FINAL |
| Local save format | NOT DESIGNED |
| Database schema | NOT DESIGNED |
| Multiplayer networking | NOT DESIGNED |
| Exact performance budgets | NOT DESIGNED |
| Asset delivery and caching strategy | NOT DESIGNED |
| Automated deployment pipeline details | PROVISIONAL |
| Analytics and crash reporting | NOT DESIGNED |

---

Document authority: This document governs technical architecture, technology choices, infrastructure, application structure, rendering integration, data flow, persistence, security, and deployment. The core gameplay rules belong in Document 01; piece data belongs in Document 02; campaign state belongs in Document 03; visual production standards belong in Document 05.
