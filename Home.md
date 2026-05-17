# Kings and Pigs Platformer — Wiki Home

A 2D side-scrolling platformer built in Java (AWT/Swing) for the Object-Oriented Programming Lab Final — HK2 2025-2026, HCMIU. No external game engine is used; all physics, rendering, and audio are implemented from scratch.

---

## Table of Contents

- [Architecture](Architecture) — Package structure, class hierarchy, game loop, rendering pipeline
- [OOP Concepts](OOP-Concepts) — Abstraction, Encapsulation, Inheritance, Polymorphism
- [Design Patterns](Design-Patterns) — State, Template Method, Game Loop, AudioManager, Input handling
- [SOLID Principles](SOLID-Principles) — SRP, OCP, LSP, ISP, DIP analysis
- [UML Diagrams](UML-Diagrams) — Full class diagram with all 20+ classes, relationships, and clusters

---

## Package Overview

```
src/
├── main/        Game, GamePanel, GameWindow, MainClass  — entry point and game loop
├── gamestates/  Menu, Playing, Paused, GameOver, State, Gamestate  — state machine
├── entities/    Entity, Player, Enemy, Pig, Cannon  — all game actors
├── objects/     Door, Projectile  — interactive world objects
├── levels/      Level, LevelManager  — tile map loading and management
├── inputs/      KeyboardInputs, MouseInputs  — event delegation
├── ui/          GameOverlay  — HUD lives/hearts display only
├── utilz/       Constants, HelpMethods, LoadSave, AudioManager, TmxLoader
└── tools/       SpriteAnalyzer, DecoAnalyzer, QuickCheck  — dev utilities
```

---

## Key Technical Constants

| Constant | Value | Source |
|---|---|---|
| Game resolution | 640 × 448 px | `Constants.GAME_WIDTH/HEIGHT` |
| Tile size | 32 px | `Constants.TILE_SIZE` |
| Logic rate | 120 UPS | `Game.UPS_SET` |
| Render rate | 60 FPS | `Game.FPS_SET` |
| Gravity | 0.13f / tick | `Constants.GRAVITY` |
| Max fall speed | 6.0f px/tick | `Constants.MAX_FALL_SPEED` |
| Jump speed | −6.5f px/tick | `Constants.JUMP_SPEED` |
| Fall gravity multiplier | 1.5× | `Constants.FALL_GRAVITY_MULT` |
| Player walk speed | 1.3f px/tick | `PlayerConstants.WALK_SPEED` |
| Player max lives | 3 | `PlayerConstants.MAX_LIVES` |
| Coyote time | 6 ticks | `Player.COYOTE_TIME` |
| Jump buffer | 8 ticks | `Player.JUMP_BUFFER_TIME` |
| Invincibility duration | 90 ticks | `Player.INVINCIBLE_DURATION` |
| Pig patrol range | 5 tiles | `EnemyConstants.PIG_PATROL_RANGE` |
| Cannon shoot delay | 420 ticks (3.5 s) | `EnemyConstants.CANNON_SHOOT_DELAY` |

---

## Notable Techniques

| Technique | Where |
|---|---|
| Fixed-timestep game loop (120 UPS / 60 FPS) | `Game.startGameLoop()` |
| State Pattern for screen management | `gamestates/` package |
| Template Method for enemy AI skeleton | `Enemy` abstract class |
| Coyote time + jump buffering | `Player.updatePhysics()` |
| Procedural audio (no WAV files) | `AudioManager` |
| TMX map loading (Tiled) | `TmxLoader`, `LevelManager` |
| AABB collision detection | `HelpMethods` |
| Thread-safe enemy/projectile lists | `CopyOnWriteArrayList` in `Playing` |

---

## Controls

| Key | Action |
|---|---|
| `A` / `D` | Move left / right |
| `W` / `Space` | Jump |
| `J` | Attack |
| `E` | Interact with door (advance level) |
| `Esc` | Pause |
| Left Click | Attack |
