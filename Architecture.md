# Architecture

## Class Hierarchy

### Entity tree

```
Entity  (abstract)
│   x, y, maxHealth, currentHealth, alive, hitbox
│   hurt(damage), isAlive(), getHitbox()
│
├── Player
│       coyoteTimer, jumpBufferTimer, invincible
│       update(lvlData), render(g, xLvlOffset)
│       takeDamage(), checkAttackHit(enemies), respawn()
│
└── Enemy  (abstract)
        state, walkDir, spawnX, shouldRemove
        applyGravity(lvlData)
        abstract update(lvlData, player)
        abstract draw(g, xLvlOffset)
        │
        ├── Pig
        │       patrol(), tryHitPlayer(), ATTACK_COOLDOWN = 80 ticks
        │       HP = 2, attack hits at animation frame 2
        │
        └── Cannon
                immortal (Integer.MAX_VALUE HP)
                tracks player direction every tick
                shoots every 420 ticks (3.5 s)
                hurt() only triggers flash + shake (no HP loss)
```

### State tree

```
State  (abstract class)
│   8 abstract methods: update(), draw(Graphics),
│   keyPressed, keyReleased, mouseClicked,
│   mousePressed, mouseReleased, mouseMoved
│
├── Menu
├── Playing    — main game logic, camera, enemy management
├── Paused     — overlay on top of Playing's draw
└── GameOver   — win / loss screen

Gamestate  (enum)
    PLAYING | MENU | PAUSED | GAME_OVER | QUIT
    static field `state` used as global switch
```

> **Note:** `State` is an **abstract class**, not an interface. All subclasses must implement all 8 abstract methods; some states provide empty bodies for keyboard and mouse events they don't use (e.g. `keyReleased`, `mousePressed`, `mouseReleased` in Menu, Paused, and GameOver).

---

## Game Loop

`Game.startGameLoop()` runs a dedicated thread with a fixed-timestep accumulator:

```
timePerUpdate = 1_000_000_000 / 120   (120 UPS)
timePerFrame  = 1_000_000_000 / 60    (60  FPS)

loop:
  deltaU += elapsed / timePerUpdate
  deltaF += elapsed / timePerFrame

  while deltaU >= 1:
    update()          ← game logic, physics, AI
    deltaU--

  if deltaF >= 1:
    gamePanel.repaint()   ← render
    deltaF--
```

Physics constants (gravity, jump speed, fall multiplier) are tuned for 120 UPS, ensuring consistent behavior across machines regardless of rendering speed.

---

## Collision Detection

`HelpMethods` provides AABB tile collision used by both `Player` and `Enemy`:

- `canMoveHere(x, y, w, h, lvlData)` — checks all four corners of the proposed rectangle against the binary collision layer.
- `isEntityOnFloor(hitbox, lvlData)` — probes one pixel below the entity's bottom edge.
- `getEntityYPosAboveFloor` / `getEntityXPosNextToWall` — snap positions to tile boundaries when a move is blocked.

The collision layer (`int[][]`) stores only `0` (air) or `1` (solid), kept separate from the visual tile indices to avoid coupling rendering data with physics.

---

## Camera System

The scrolling camera in `Playing` tracks the player's center within a viewport band:

```java
private int xLvlOffset;                           // integer pixel offset
private int leftBorder  = (int)(0.35 * GAME_WIDTH);   // 224 px
private int rightBorder = (int)(0.65 * GAME_WIDTH);   // 416 px
```

When the player's center exits the band, `xLvlOffset` adjusts by the exact pixel difference, then clamps to `[0, maxLvlOffsetX]`. `xLvlOffset` is an **`int`**; smooth appearance comes from the 120 UPS update rate, not floating-point accumulation.

---

## Rendering Pipeline

`Playing.draw()` renders layers in this order to achieve correct visual depth:

| Order | Content | Method |
|---|---|---|
| 1 | Sky gradient + ground gradient + castle silhouette + background stars (all cached in one `BufferedImage`) | `drawBackground()` |
| 2 | Background tile layer | `levelManager.draw()` |
| 3 | Decoration tile layer | `levelManager.draw()` |
| 4 | Terrain tile layer | `levelManager.draw()` |
| 5 | Door | `door.draw()` |
| 6 | Projectiles | loop over `projectiles` |
| 7 | Enemies | loop over `enemies` |
| 8 | Player | `player.render()` |
| 9 | Lives (hearts) | `overlay.draw(g, player)` |
| 10 | Level counter — "Level X / Y" top-right | `Playing.drawLevelInfo()` |
| 11 | Level complete message (conditional) | `Playing.drawLevelCompleteMsg()` |

The background is painted into a `BufferedImage` cache on first draw and reused every frame, avoiding repeated gradient computation.

---

## Dependency Flow

```
MainClass
  └── Game
        ├── GamePanel / GameWindow  (AWT/Swing host)
        ├── Menu / Paused / GameOver  (simple states)
        └── Playing
              ├── Player
              ├── LevelManager ──► Level (TMX data)
              ├── Enemy subclasses (Pig, Cannon)
              ├── Projectile list
              ├── Door
              └── GameOverlay (HUD)

utilz/ ─── never imports from game packages
           (Constants, HelpMethods, LoadSave, AudioManager, TmxLoader)
```

---

## Class Descriptions

### `main/`

- **`MainClass`** — Entry point. Creates `new Game()` to boot the application; nothing else.
- **`Game`** — Central coordinator. Owns the fixed-timestep game loop thread (120 UPS / 60 FPS), instantiates all four game states, and delegates each tick to the currently active state via `Gamestate.state`.
- **`GamePanel`** — The AWT/Swing `JPanel` that serves as the render surface. Calls `game.render(g)` in `paintComponent()` and registers `KeyboardInputs` + `MouseInputs` as event listeners on construction.
- **`GameWindow`** — Thin wrapper around `JFrame`. Packs `GamePanel`, sets window title, and configures close-on-exit behavior.

---

### `gamestates/`

- **`Gamestate`** — Enum defining the five screens: `PLAYING`, `MENU`, `PAUSED`, `GAME_OVER`, `QUIT`. Holds a `public static Gamestate state = MENU` field used as a global switch by all classes in the project.
- **`State`** — Abstract base class for every screen. Declares 8 abstract methods (`update`, `draw`, plus 6 input handlers) that all subclasses must implement, even if some bodies are intentionally empty.
- **`Menu`** — Main screen. Renders a bouncing animated King sprite, twinkling star field, and Play/Quit buttons. Transitions to `PLAYING` on click or Enter key.
- **`Playing`** — The core game state and the most complex class in the project. Manages the player, enemy list, projectile list, door, scrolling camera, level progression, and the full death/respawn cycle.
- **`Paused`** — Translucent overlay drawn on top of `Playing`'s live frame. Shows Resume and Main Menu buttons. `update()` is intentionally empty — game time is frozen.
- **`GameOver`** — Win/loss screen. Adapts title, colors, and button labels based on `isVictory`. Handles Retry (resets to level 1) and Main Menu transitions.

---

### `entities/`

- **`Entity`** — Abstract root for all game actors. Stores position (`x`, `y`), health (`maxHealth`, `currentHealth`), `alive` flag, and `hitbox`. Provides shared `hurt()` and `isAlive()` logic. All fields are `protected` — subclasses access them directly.
- **`Player`** — The King character controlled by the user. Handles physics in `updatePhysics()` and implements three game-feel mechanics: coyote time (6-tick grace jump after leaving a ledge), jump buffering (8-tick early-jump queue), and invincibility frames (90-tick post-hit protection). Holds a back-reference to `Playing` to call `setPlayerDead()` when the death animation finishes.
- **`Enemy`** — Abstract base for all enemy types. Adds shared animation tick management (`updateAnimationTick` + `onAnimationEnd` hook), gravity application, and patrol helpers (`isWallAhead`, `isWalkableTileAhead`).
- **`Pig`** — Melee enemy. Patrols within 5 tiles of its spawn point, reverses at walls and ledges, and attacks the player on contact at animation frame 2. Has 2 HP; plays its full death animation before `shouldRemove` becomes `true`.
- **`Cannon`** — Stationary turret. Immortal (`Integer.MAX_VALUE` HP) — `hurt()` only triggers a visual flash and shake effect without reducing health. Tracks the player's direction every tick and fires a `Projectile` every 420 ticks (3.5 s).

---

### `objects/`

- **`Door`** — The level exit. Displays a closed idle sprite until `startOpening()` is called (triggered when the player presses E within 1.5 tiles). Plays a 5-frame opening animation, then signals `Playing` to advance to the next level.
- **`Projectile`** — Cannon ball. Moves horizontally at constant speed (`BALL_SPEED = 1.0f`). Deactivates when it hits a solid tile or exits the map boundary. Damages the player on intersection unless they are currently invincible.

---

### `levels/`

- **`LevelManager`** — Loads and owns the `Level[]` array. Draws the three tile layers (background → decoration → terrain) each frame using the terrain and decoration tile-sheet sprites. Currently initialises only one level from a TMX file; `hasNextLevel()` returns `false` after level 0.
- **`Level`** — Data container for one map. Holds four `int[][]` arrays (bg tiles, terrain tiles, decoration tiles, binary collision layer) plus the spawn position, door position, and pig placement tiles — all parsed from the TMX file by `TmxLoader`.

---

### `inputs/`

- **`KeyboardInputs`** — Implements `KeyListener`. Switches on `Gamestate.state` and forwards `keyPressed` / `keyReleased` events to the active state via `gamePanel.getGame()`.
- **`MouseInputs`** — Implements `MouseListener` and `MouseMotionListener`. Uses an internal `dispatch(Consumer<State>)` helper to route all mouse events to the active state with a single switch, avoiding code duplication across the six mouse methods.

---

### `ui/`

- **`GameOverlay`** — Draws the in-game lives HUD. Renders a row of filled or empty heart sprites reflecting `player.getLives()`. Does not render the level counter — that is handled by `Playing.drawLevelInfo()` separately.

---

### `utilz/`

- **`Constants`** — Central repository for every magic number in the project: tile size (32 px), physics values (gravity, jump speed, fall multiplier), game dimensions (640 × 448), player metrics, and all enemy constants. Never imports from game packages.
- **`HelpMethods`** — Static AABB collision utilities. `canMoveHere()` tests four slightly inset corners of a proposed rectangle. `isEntityOnFloor()` probes three X positions 1 px below the hitbox bottom. Snap methods (`getEntityYPosAboveFloor`, `getEntityXPosNextToWall`) align entities precisely to tile boundaries.
- **`LoadSave`** — Static sprite-sheet loader. `GetSpriteAtlas()` reads a `BufferedImage` from the file system via an `InputStream`; returns `null` on failure so callers can provide a fallback rather than crash.
- **`AudioManager`** — Fully static procedural sound system. `init()` generates all 8 SFX as PCM byte arrays using sine/square wave math and caches them in a `HashMap`. `play()` spawns a short-lived thread per sound so audio never blocks the game loop. No WAV files are used. Note: the class lacks a `private` constructor, so `new AudioManager()` is technically valid Java.
- **`TmxLoader`** — Parses `.tmx` XML files exported by the Tiled map editor. Extracts the background layer, terrain layer, decoration layer, binary collision layer (0 = air, 1 = solid), spawn tile coordinates, door tile coordinates, and pig placement tiles into a `TmxData` record.
