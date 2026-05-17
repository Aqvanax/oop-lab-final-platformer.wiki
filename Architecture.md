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
