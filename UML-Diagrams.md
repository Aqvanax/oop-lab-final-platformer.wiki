# UML Class Diagrams

## Arrow Legend

| Symbol | Type | Meaning |
|---|---|---|
| solid + hollow triangle | **Inheritance** | Subclass extends parent |
| filled diamond | **Composition** | Owner creates and controls lifecycle |
| hollow diamond | **Aggregation** | Owner holds a collection |
| solid arrow | **Association** | Holds reference, calls methods |
| dashed arrow | **Dependency** | Temporary use — parameter or static call |

---

## Overview — One Representative per Package

Shows the main architectural relationships between packages.
Each box represents its entire package. Full class detail is in the diagrams below.

```mermaid
classDiagram
direction TB

    class Game {
        -int FPS_SET = 60
        -int UPS_SET = 120
        +update() void
        +render(Graphics g) void
    }

    class Gamestate {
        <<enumeration>>
        PLAYING
        MENU
        PAUSED
        GAME_OVER
        QUIT
    }

    class Playing {
        -int xLvlOffset
        +update() void
        +draw(Graphics g) void
        +resetAll() void
    }

    class Player {
        -boolean invincible
        +update(int[][] lvlData) void
        +takeDamage() void
    }

    class Enemy {
        <<abstract>>
        #boolean shouldRemove
        +update(int[][] d, Player p) void*
        +draw(Graphics g, int xOff) void*
    }

    class LevelManager {
        -Level[] levels
        +hasNextLevel() boolean
        +draw(Graphics g, int xOff) void
    }

    class GameOverlay {
        +draw(Graphics g, Player p) void
    }

    class Projectile {
        -boolean active
        +isActive() boolean
    }

    class AudioManager {
        <<utility>>
        +init()$ void
        +play(int sfxId)$ void
    }

    Game      --> Gamestate    : reads · writes
    Game      *-- Playing      : composes
    Playing   *-- Player       : owns
    Playing   *-- LevelManager : owns
    Playing   *-- GameOverlay  : owns
    Playing   o-- Enemy        : enemies[ ]
    Playing   o-- Projectile   : projectiles[ ]
    Playing   ..> AudioManager : uses utilz
```

> **Not shown in overview:** GamePanel, GameWindow, Door, Level, KeyboardInputs, MouseInputs, Pig, Cannon, Menu, Paused, GameOver — see detail diagrams below.

---

## Detail 1 — Entity Layer (`entities/`)

Internal relationships within the entity class hierarchy.
> Cross-package note: `Player` and `Enemy` are managed by `Playing` (see Overview). `Cannon` spawns `Projectile` from `objects/`.

```mermaid
classDiagram
direction TB

    class Entity {
        <<abstract>>
        #float x
        #float y
        #int maxHealth
        #int currentHealth
        #boolean alive
        #Rectangle2D hitbox
        +hurt(int damage) void
        +isAlive() boolean
        +getHitbox() Rectangle2D
    }

    class Player {
        -int coyoteTimer
        -int jumpBufferTimer
        -boolean invincible
        -int hitFlashTick
        +update(int[][] lvlData) void
        +render(Graphics g, int xOff) void
        +takeDamage() void
        +respawn(float x, float y) void
        +setLeft(boolean v) void
        +setRight(boolean v) void
        +setJump(boolean v) void
        +setAttacking(boolean v) void
    }

    class Enemy {
        <<abstract>>
        #int state
        #int walkDir
        #boolean shouldRemove
        #applyGravity(int[][] data) void
        #isWallAhead(int[][] data) boolean
        #isWalkableTileAhead(int[][] data) boolean
        +update(int[][] data, Player p) void*
        +draw(Graphics g, int xOff) void*
        +shouldRemove() boolean
    }

    class Pig {
        -int attackCooldown
        +update(int[][] data, Player p) void
        +draw(Graphics g, int xOff) void
        +hurt(int damage) void
    }

    class Cannon {
        -int shootTimer
        -int shootDir
        +update(int[][] data, Player p) void
        +draw(Graphics g, int xOff) void
        +hurt(int damage) void
    }

    Entity <|-- Player
    Entity <|-- Enemy
    Enemy  <|-- Pig
    Enemy  <|-- Cannon
```

---

## Detail 2 — Game Flow (`main/` + `gamestates/`)

How `Game` orchestrates all states, and how states inherit from `State`.
> Cross-package note: `Playing` manages entities and objects — see Overview for those relationships.

```mermaid
classDiagram
direction TB

    class Gamestate {
        <<enumeration>>
        PLAYING
        MENU
        PAUSED
        GAME_OVER
        QUIT
    }

    class Game {
        -int FPS_SET
        -int UPS_SET
        +update() void
        +render(Graphics g) void
        +windowFocusLost() void
    }

    class GamePanel {
        -Game game
        +paintComponent(Graphics g) void
        +getGame() Game
    }

    class GameWindow {
    }

    class State {
        <<abstract>>
        #Game game
        +update() void*
        +draw(Graphics g) void*
        +keyPressed(KeyEvent e) void*
        +keyReleased(KeyEvent e) void*
        +mouseClicked(MouseEvent e) void*
        +mousePressed(MouseEvent e) void*
        +mouseReleased(MouseEvent e) void*
        +mouseMoved(MouseEvent e) void*
    }

    class Menu {
        +update() void
        +draw(Graphics g) void
    }

    class Playing {
        -List~Enemy~ enemies
        -List~Projectile~ projectiles
        -int xLvlOffset
        +update() void
        +draw(Graphics g) void
        +resetAll() void
        +windowFocusLost() void
    }

    class Paused {
        +update() void
        +draw(Graphics g) void
    }

    class GameOver {
        -boolean isVictory
        +update() void
        +setVictory(boolean v) void
    }

    Game --> Gamestate : reads · writes
    Game *-- GamePanel
    Game *-- GameWindow
    Game *-- Menu
    Game *-- Playing
    Game *-- Paused
    Game *-- GameOver

    State <|-- Menu
    State <|-- Playing
    State <|-- Paused
    State <|-- GameOver
```

---

## Detail 3 — Game World (`objects/` + `levels/` + `ui/`)

Level data, interactive objects, and HUD overlay.
> Cross-package note: `Playing` owns `LevelManager`, `Door`, `Projectile`, and `GameOverlay` — see Overview.

```mermaid
classDiagram
direction TB

    class LevelManager {
        -Level[] levels
        -int currentLevelIndex
        +draw(Graphics g, int xOff) void
        +hasNextLevel() boolean
        +loadNextLevel() void
        +resetToFirstLevel() void
        +getCurrentLevel() Level
    }

    class Level {
        -int[][] bgData
        -int[][] lvlData
        -int[][] decoData
        -int[][] collisionLayer
        -int spawnCol
        -int spawnRow
        -int doorCol
        -int doorRow
        +getCollisionLayer() int[][]
        +getLevelData() int[][]
        +hasTmxData() boolean
    }

    class Door {
        -float x
        -float y
        -boolean opening
        -boolean finished
        +update() void
        +draw(Graphics g, int xOff) void
        +startOpening() void
    }

    class Projectile {
        -Rectangle2D hitbox
        -float speed
        -boolean active
        +update(int[][] data) void
        +draw(Graphics g, int xOff) void
        +isActive() boolean
        +setActive(boolean v) void
    }

    class GameOverlay {
        -BufferedImage heartFull
        -BufferedImage heartEmpty
        +draw(Graphics g, Player p) void
    }

    LevelManager *-- Level
```

---

## Detail 4 — Infrastructure (`inputs/` + `utilz/`)

Input event delegation and static utility classes.
> Cross-package note: `KeyboardInputs` and `MouseInputs` are registered by `GamePanel` (`main/`).

```mermaid
classDiagram
direction TB

    class KeyboardInputs {
        <<KeyListener>>
        -GamePanel gamePanel
        +keyPressed(KeyEvent e) void
        +keyReleased(KeyEvent e) void
    }

    class MouseInputs {
        <<MouseListener>>
        -GamePanel gamePanel
        +mouseClicked(MouseEvent e) void
        +mouseMoved(MouseEvent e) void
        #dispatch(Consumer~State~ action) void
    }

    class Constants {
        <<utility>>
        +TILE_SIZE$ int
        +GRAVITY$ float
        +GAME_WIDTH$ int
        +GAME_HEIGHT$ int
        +MAX_LIVES$ int
        +CANNON_SHOOT_DELAY$ int
    }

    class HelpMethods {
        <<utility>>
        +canMoveHere(float x, float y, float w, float h, int[][] d)$ boolean
        +isEntityOnFloor(Rectangle2D hb, int[][] d)$ boolean
        +isSolid(float x, float y, int[][] d)$ boolean
        +isTileSolid(int tX, int tY, int[][] d)$ boolean
    }

    class LoadSave {
        <<utility>>
        +GetSpriteAtlas(String path)$ BufferedImage
    }

    class AudioManager {
        <<utility>>
        +SFX_JUMP$ int
        +SFX_ATTACK$ int
        +SFX_HIT$ int
        +SFX_ENEMY_DIE$ int
        +SFX_CANNON$ int
        +SFX_LEVEL_DONE$ int
        +SFX_GAME_OVER$ int
        +init()$ void
        +play(int sfxId)$ void
    }

    class TmxLoader {
        <<utility>>
        +load(String path)$ TmxData
    }
```
